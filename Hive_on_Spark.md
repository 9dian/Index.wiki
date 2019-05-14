--hiveconf hive.root.logger=debug,console
<pre>
set io.sort.mb=512;
set hive.exec.compress.intermediate=true;
set mapreduce.map.memory.mb=2048;
set mapreduce.reduce.memory.mb=10240;
set mapreduce.map.java.opts=-Xmx1524m;
set mapreduce.reduce.java.opts=-Xmx8192m;
</pre>
spark2_on_yarn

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
