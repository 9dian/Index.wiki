env: http://10.133.229.35:8080 

zeppelin-0.8.1-bin-all war, ref: http://kshitish-bigdata.blogspot.com/2016/02/hive-jdbc-connection-and-jar-file-errors.html 

点击右上角账号名，如：“anonymous”，选择下拉菜单中的interpreter，创建基于JDBC的MySQL、hive、Postgresql等interpreter。

## 安装目录
/opt/zeppelin-0.8.1-bin-all
<pre>
/opt/zeppelin-0.8.1-bin-all/bin/zeppelin-daemon.sh start|stop
</pre>

## 支持MySQL
-- mysql -- 
<pre>
ls -lh /opt/zeppelin-0.8.1-bin-all/lib  | grep mysql
-rw-r--r-- 1 ubuntu ubuntu  982K 4月  22 15:55 mysql-connector-java-5.1.46.jar
</pre>

## 支持Hive
使用JDBC interpreter

zeppelin-0.8.1-bin-all 删除自带的guava-20.0.jar，从https://github.com/google/guava/releases/tag/v23.0下载guava-23.0.jar，
从Hadoop集群（如：CDH）copy如下jar到zeppelin的lib目录。
<pre>
ls -lh /opt/zeppelin-0.8.1-bin-all/lib  | grep XXX
-- hive --
-rw-r--r-- 1 ubuntu ubuntu   61K 6月   6 10:29 commons-logging-1.2.jar (zeppelin有commons-logging-1.1.1.jar)
-rw-r--r-- 1 ubuntu ubuntu  276K 6月   6 10:29 httpcore-4.3.jar (zeppelin有httpcore-4.4.1.jar)
-rw-r--r-- 1 ubuntu ubuntu  572K 6月   6 10:29 httpclient-4.3.jar (zeppelin有httpclient-4.5.1.jar)
-rw-r--r-- 1 ubuntu ubuntu  325K 6月   6 10:29 hive-common-1.1.0-cdh5.12.1.jar
-rw-r--r-- 1 ubuntu ubuntu  110K 6月   6 10:29 hive-jdbc-1.1.0-cdh5.12.1.jar
-rw-r--r-- 1 ubuntu ubuntu   19M 6月   6 10:29 hive-exec-1.1.0-cdh5.12.1.jar
-rwxr-xr-x 1 ubuntu ubuntu  229K 6月   6 10:29 libthrift-0.9.3.jar
-rw-r--r-- 1 ubuntu ubuntu  2.0M 6月   6 10:29 hive-service-1.1.0-cdh5.12.1.jar
-rw-r--r-- 1 ubuntu ubuntu  5.5M 6月   6 10:29 hive-metastore-1.1.0-cdh5.12.1.jar
-rw-r--r-- 1 ubuntu ubuntu  110K 6月   6 10:34 commons-el-1.0.jar
-rw-rw-r-- 1 ubuntu ubuntu  2.5M 6月   6 11:00 guava-23.0.jar
</pre>
