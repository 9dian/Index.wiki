面向列的存储：比较适合数据仓库工作负载即在少量列上计算聚合的数据，或者只需要定期更新单个列而不修改其他列数据。
混合工作负载或通常情况下面向行储提供了灵活性和性能的最佳结合，但是，也有一些用例中面向列的存储模型提供了更高效的I/O和存储。按照以下需求考虑表的存储模型：
* 表数据更新。如果频繁地加载和更新表数据，请选择一个面向行的堆表。面向列的表存储只能在append-optimized表上可用。
* 频繁的插入。如果经常将行插入表中，请考虑面向行的模型。面向列的表对写入操作没有进行优化，因为列的列值必须写到磁盘上的不同位置。 

* 压缩.列数据具有相同的数据类型，因此在面向列的数据中可用存储大小优化，这些数据在面向行的数据中不可用。例如，许多压缩方案使用相邻数据的相似性来压缩。然而，越大的相邻压缩实现，就越难获得随机访问，因为数据必须被压缩为被读取。


创建Filespace
GP有个默认的Filespace是pg_system
postgres=# select * from pg_filespace;
  fsname   | fsowner
-----------+---------
 pg_system |      10
(1 rows)
如果需要创建新的Filespace，那么需要通过gpfilespace工具创建，步骤如下：
创建config文件
文件每行内容格式为：<hostname>:<dbid>:/<filesystem_dir>/<seg_datadir_name>，每一个节点都需要配置，包括Master、Slave以及Segment
gpfilespace_config文件(文件名任意)内容如下：
filespace:test
localhost:1:/data1/test/demoDataDir-1
localhost:2:/data1/test/demoDataDir0
localhost:3:/data1/test/demoDataDir1
localhost:4:/data1/test/demoDataDir2
执行gpfilespace命令
gpfilespace -c gpfilespace_config
一旦集群中创建了新的Filespace，那么再创建备库、创建Mirror等都需要指定Filespace
使用gpfilespace创建filespace过程中会重启整个集群，而关闭集群的命令是gpstop -M fast，这样如果存在备库连接，那么会一直等待，所以我们需要手动杀掉备库连接，这样才能快速完成整个过程。
创建备库时创建Filespace
参数格式为：filespace1_name:fs1_location,filespace2_name:fs2_location
gpinitstandby -s localhost -P 15433 -F test:/data1/test/demoDataDir0-stand,pg_system:/data1/tmp_datadir_for_gpdb_bld/qddir_stand -a
创建Mirror时创建Filespace
文件格式为：
   filespaceOrder=[<filespace1_fsname>[:<filespace2_fsname>:...]
   mirror<content>=<content>:<address>:<port>:<mir_replication_port>:<pri_replication_port>:<fselocation>[:<fselocation>:...]
内如如下：
filespaceOrder=test
mirror0=0:localhost:21000:22000:23000:/data1/test/mirror/demoDataDir0:/data1/test/mirror_file/demoDataDir0
mirror1=1:localhost:21001:22001:23001:/data1/test/mirror/demoDataDir1:/data1/test/mirror_file/demoDataDir1
mirror2=2:localhost:21002:22002:23002:/data1/test/mirror/demoDataDir2:/data1/test/mirror_file/demoDataDir2
创建Tablespace
语法：CREATE TABLESPACE tablespace_name [OWNER username] FILESPACE filespace_name
这点和PG不同，PG可以在创建tablespace的时候直接指定文件系统位置，PG语法如下：
CREATE TABLESPACE tablespace_name
    [ OWNER user_name ]
    LOCATION 'directory'
    [ WITH ( tablespace_option = value [, ... ] ) ]
GP有两个默认的tablepace，pg_default和pg_global
postgres=# select spcname,spcfsoid from pg_tablespace ;
  spcname   | spcfsoid
------------+----------
 pg_default |     3052
 pg_global  |     3052
(2 rows)
临时文件空间
Greenplum在执行SQL的过程中可能产生大量的workfile和temporary file，为了单独隔离这些文件(避免数据磁盘满或者放到SSD盘提高性能等)，可以将这些临时文件空间可以单独放到一个文件系统中
查看当前的临时文件filespace
gpfilespace --showtempfilespace
将临时文件目录移到指定的filespace
gpfilespace --movetempfilespace test
执行成功之后将会在每个节点的数据目录(包括Master、Slave、Segment)下生产一个gp_temporary_files_filespace文件，内容如下:
17511
5 /data1/test/demoDataDir0-stand
1 /data1/test/demoDataDir-1
总结
Filespace和Tablespace不仅能够方便我们管理数据存储位置，而且合理搭配SSD和SATA盘能够显著提升IO性能。当然，我们需要熟悉gpfilespace命令，filespace创建之后是不能够删除的，同时在创建备库、创建Mirror需要指定filespace。