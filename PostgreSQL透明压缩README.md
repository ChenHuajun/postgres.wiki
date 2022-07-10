src/backend/storage/smgr/README.compression

Page Compression
================
Page compression是一种以Page为单位，使用通用的压缩算法（比如zstd和lz4）对表和索引进行压缩以节省存储空间的方法。
其基本原理为：
1. 当写入Page(或block)到磁盘时，对Page中的数据进行压缩。压缩后的数据存储在压缩数据文件中，每个Page在压缩数据文件中的存储位置记录在压缩地址文件中。
2. 读取Page时，先从压缩地址文件中找到该Page对应的存储位置，再从压缩数据文件中读取需要的数据，并解压还原为原始的Page。

Page compression的设计目标是满足高并发频繁数据更新场景下的数据压缩需求，因此在性能损耗和空间节省(压缩率)的权衡上，会优先考虑降低性能损耗。


Data storage
------------
相对于普通的关系（表或索引），压缩关系的每个段额外增加了下面2个文件。

1. 压缩数据文件(_pcd后缀)

压缩数据文件存储压缩后的Page。
为了方便提取Page的信息，Page的Header部分并不压缩，只压缩其余部分。因此一个压缩后的Page,由以下部分构成。

    page header
    size of compressed data
    compressed data

压缩数据文件中基本的存储单元为chunk，压缩后的Page被存储到一个或多个chunk中，超出压缩后的Page大小的空间用零填充。
每个chunk的大小可以在关系级别配置，但是当前chunk的大小只能是BLCKSZ的1/16,1/8,1/4或1/2。
越小的chunk的大小，越能获得更高压缩率，但是也更容易产生存储碎片。


每个chunk有header和data两部分组成，header部分记录本chunk所存储的Page的blockno，以及checksum等信息。data部分存放压缩后的Page。

压缩数据文件的存储布局如下：

    chunk 1: header | data
    chunk 2: header | data
    chunk 3: header | data
    chunk 4: header | data
    ...

为了在压缩地址文件中方便区分尚未分配的存储空间，chunk的编号（chunkno）从1开始。

2. 压缩地址文件(_pca后缀)

压缩地址文件用于管理压缩数据文件的空间分配。其内容包含一个header以及若干地址。header记录总Page数(nblocks)和在压缩数据文件中已分配的总的chunk数(allocated_chunks)等信息;
而每个地址对应一个Page，记录这个page实际使用的chunk数(nchunks),在压缩数据文件中分配的chunk数(allocated_chunks)以及这些chunk的编号（chunknos）。


具体如下：

    header : nblocks | allocated_chunks | chunk_size | algorithm | ...
    addr 0 : nchunks | allocated_chunks | chunknos[BLCKSZ/chunk_size + 1]
    addr 1 : nchunks | allocated_chunks | chunknos[BLCKSZ/chunk_size + 1]
    addr 2 : nchunks | allocated_chunks | chunknos[BLCKSZ/chunk_size + 1]
    ...

地址中记录每个page使用的chunk数(nchunks)而不是压缩后Page的size，可以减少对压缩地址文件的更新。
chunknos数组的大小为BLCKSZ/chunk_size + 1，即最大允许一个压缩后的Page占用BLCKSZ + chunk_size的空间。


Data access
-----------
压缩数据文件通过常规的文件读写进行访问；对压缩地址文件，为了减少IO次数，以及在不同后端间同步数据，采用mmap将压缩地址文件映射到共享内存里。
为了适配mmap，压缩地址文件会被按最大需要的空间进行预分配，具体需要大小和chunk_size有关，当chunk_size为BLCKSZ/8时，大约是5MB。
考虑到压缩地址文件占用的存储空间，Page compression不适合非常小的关系。


Space allocation & Storage fragment
-----------------------------------
一个Page被多次修改，其压缩后的大小会发生变化。如果变化足够大，存储Page所需要的chunk数也会变化,可能发生两种情况。
  * 第一种，存储被压缩的Page需要的chunk小于已分配的chunk。
    此时会多出一些零碎的空闲chunk，如果把这些零碎的空闲空间分配给新的Page，会产生存储碎片。
  * 第二种，存储被压缩的Page需要的chunk大于已分配的chunk。
    此时需要额外申请新的chunk，而新申请的chunk很可能和已有的chunk不连续，同样会造成存储碎片。

存储碎片会导致读取一个Page需要多次IO，会带来性能上的负面影响。
为了减少性能损失，采用以下策略来尽可能的减少存储碎片

1. chunk一旦分配给某个Page，就永远属于这个page，暂时用不到chunk预留给这个page以后使用。
2. 允许设置一个预分配的chunk数，在第一次给某个Page分配空间时，如果其需要的chunk数少于预分配的chunk数，
则按预分配的chunk数分配空间，尽可能确保给每个Page第一次分配空间时就分配了足够的连续的chunk。

以上策略的代价是影响压缩关系的压缩率，特别对于空闲空间占比很高的关系，比如在从表中删除大量数据后容易出现这种情况。
对于存在大量空闲空间又无法释放的表，可以通过执行VACUUM FULL收缩空间。


Crash safe
----------
如果postgres发生crash，已有的WAL记录提供了修复Page所需的Page内容变更信息。
但是，为了实现方便，修改压缩地址文件时，不会记录WAL日志。
因为如果那样做，将不得不把页面压缩以及压缩空间分配的细节暴露到storage layer的外面。

作为WAL的替代，采取以下手段保障压缩地址文件中地址分配信息的一致性。

1. 把压缩地址文件按照对绝大部分存储设备都适用的原子写的大小（比如512字节）分割成若干存储单元，一个page的地址数据不允许跨2个存储单元，防止出现部分写。
2. chunk空间只分配不回收，除非整个段都被truncate掉。
3. 在分配一定数量的chunk后，比如32MB，自动对压缩地址文件做一次同步刷盘。
4. 如果发生crash，在之后的恢复阶段，第一次访问压缩地址文件时，参考压缩数据文件的内容进行自动修复。

    * header数据的修复

          header  : nblocks | allocated_chunks | chunk_size | algorithm | ...

      chunk_size和algorithm不会发生变化，不需要修复。
      nblocks可以根据所有地址数据的汇总进行修复，而且WAL回放时也会把nblocks恢复到正确值，不需要太多关注。
      实际需要修复的只有allocated_chunks。可以根据压缩数据文件的实际大小修复allocated_chunks。

    * 各Page的地址数据的修复

          addr 0 : nchunks | allocated_chunks | chunknos[BLCKSZ/chunk_size + 1]
          addr 1 : nchunks | allocated_chunks | chunknos[BLCKSZ/chunk_size + 1]
          addr 2 : nchunks | allocated_chunks | chunknos[BLCKSZ/chunk_size + 1]
          ...

      由于在crash恢复阶段，对每个Page的初次访问总是用FPW的image对Page内容进行覆盖，不会读取Page的内容，所以上面nchunks的值是否正确无关紧要，只需要修复allocated_chunks和chunknos。
      对于单个Page的地址，如果allocated_chunks和chunknos不一致，可以根据chunknos去修复allocated_chunks。
      但从整体上看，可能会有一些被分配出去的chunk没有在压缩地址文件中被记录，这些chunk的数量不会超过上次同步压缩地址文件以来分配的chunk数。
      对于这些chunk，可以读取压缩数据文件，根据各个chunk的header中记录的blockno修复压缩地址文件对应的Page的地址数据。


Limitations
-----------
  * full_page_writes必须为on
    服务器crash或在线备份等场景，压缩表的page非常容易处于不一致的状态，需要通过FULL PAGE WRITE进行修复。
  * 只支持整个段的truncate，不支持truncate段尾部空闲的page
    因为段尾部空闲的page并不是存储在压缩数据文件尾部的连续的chunk中，truncate这些page不一定能释放很多空间，但是，却可能导致压缩数据文件和压缩地址文件内容的不一致。
  * 不适用于太小的表
    压缩地址文件需要预占固定大小的空间(chunk_size越小占用空间越大，chunk_size为512时大约10MB)，而不是随着数据增加而逐渐增长。因此对太小的表，压缩后总体占用的空间可能比不压缩更大。