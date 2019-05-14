--hiveconf hive.root.logger=debug,console
<pre>
set io.sort.mb=512;
set hive.exec.compress.intermediate=true;
set mapreduce.map.memory.mb=2048;
set mapreduce.reduce.memory.mb=10240;
set mapreduce.map.java.opts=-Xmx1524m;
set mapreduce.reduce.java.opts=-Xmx8192m;
</pre>

## spark2_on_yarn

关于Yarn内存分配与管理，主要涉及到了ResourceManage、ApplicationMatser、NodeManager这几个概念，相关的优化也要紧紧围绕着这几方面来开展。这里还有一个Container的概念，现在可以先把它理解为运行map/reduce task的容器，后面有详细介绍。

### ResourceManager的内存资源配置, 配置的是资源调度相关
RM1: yarn.scheduler.minimum-allocation-mb 分配给AM单个容器可申请的最小内存

RM2: yarn.scheduler.maximum-allocation-mb 分配给AM单个容器可申请的最大内存

注： 最小值可以计算一个节点最大Container数量, 一旦设置，不可动态改变

### NodeManager的内存资源配置，配置的是硬件资源相关
NM1: yarn.nodemanager.resource.memory-mb 节点最大可用内存

NM2: yarn.nodemanager.vmem-pmem-ratio 虚拟内存率，默认2.1

注：RM1、RM2的值均不能大于NM1的值, NM1可以计算节点最大最大Container数量，max(Container)=NM1/RM2, 一旦设置，不可动态改变

### ApplicationMatser内存配置相关参数，配置的是任务相关

AM1：mapreduce.map.memory.mb 分配给map Container的内存大小

AM2：mapreduce.reduce.memory.mb 分配给reduce Container的内存大小

注：这两个值应该在RM1和RM2这两个值之间, AM2的值最好为AM1的两倍, 这两个值可以在启动时改变

AM3：mapreduce.map.java.opts 运行map任务的jvm参数，如-Xmx，-Xms等选项

AM4：mapreduce.reduce.java.opts 运行reduce任务的jvm参数，如-Xmx，-Xms等选项

注：这两个值应该在AM1和AM2之间

spark-submit --class org.apache.spark.examples.SparkPi --master yarn /opt/cloudera/parcels/CDH-5.12.1-1.cdh5.12.1.p0.3/jars/spark-examples-1.6.0-cdh5.12.1-hadoop2.6.0-cdh5.12.1.jar


<pre>
set hive.execution.engine=spark;
set hive.prewarm.enabled=true;
set spark.dynamicAllocation.enabled=true;
# set spark.executor.instances=???;
# set spark.dynamicAllocation.initialExecutors=?; # if spark.executor.instances > initialExecutors then use initialExecutors
set yarn.nodemanager.resource.cpu-vcores=28;
set yarn.nodemanager.resource.memory-mb=102400;
# set yarn.scheduler.maximum-allocation-mb=20480;
# set yarn.scheduler.minimum-allocation-mb=2048;
# set spark.executor.cores=4;
set spark.executor.memory=12g;
set spark.executor.memoryOverhead=2g;
# set hive.spark.client.server.connect.timeout=900000ms;

</pre>

<pre>
default:
hive> set yarn.nodemanager.resource.cpu-vcores;
yarn.nodemanager.resource.cpu-vcores=8
hive> set yarn.nodemanager.resource.memory-mb;
yarn.nodemanager.resource.memory-mb=8192
hive> set yarn.scheduler.maximum-allocation-mb;
yarn.scheduler.maximum-allocation-mb=85579
hive> set yarn.scheduler.minimum-allocation-mb;
yarn.scheduler.minimum-allocation-mb=1024

hive> set spark.driver.memory;
spark.driver.memory=11596411699
hive> set spark.yarn.driver.memoryOverhead;
spark.yarn.driver.memoryOverhead=1228
</pre>
