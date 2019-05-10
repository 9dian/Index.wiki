--hiveconf hive.root.logger=debug,console
<pre>
set io.sort.mb=400;
set hive.exec.compress.intermediate=true;
set mapreduce.map.memory.mb=2048;
set mapreduce.reduce.memory.mb=10240;
set mapreduce.map.java.opts=-Xmx1524m;
set mapreduce.reduce.java.opts=-Xmx8192m;
</pre>
spark2_on_yarn

spark-submit --class org.apache.spark.examples.SparkPi --master yarn /opt/cloudera/parcels/CDH-5.12.1-1.cdh5.12.1.p0.3/jars/spark-examples-1.6.0-cdh5.12.1-hadoop2.6.0-cdh5.12.1.jar

<pre>
set yarn.nodemanager.resource.memory-mb=102400;
set yarn.nodemanager.resource.cpu-vcores=28;
set yarn.scheduler.maximum-allocation-mb=;
set spark.executor.cores=4;

set spark.executor.memory=12g;
set spark.executor.memoryOverhead=2g;
set spark.driver.memory=10.5gb;
set spark.yarn.driver.memoryOverhead=1.5gb;

set hive.execution.engine=spark;

set spark.executor.instances=160;
</pre>
