# Hbase Snapshot

## ExportSnapshot 

[root@retail2 ~]# hbase hbase org.apache.hadoop.hbase.snapshot.ExportSnapshot -snapshot TestTable-snapshot1 -copy-to hdfs://retail4:8020/tmp/bak/
Java HotSpot(TM) 64-Bit Server VM warning: Using incremental CMS is deprecated and will likely be removed in a future release
Error: Could not find or load main class hbase
[root@retail2 ~]# hbase org.apache.hadoop.hbase.snapshot.ExportSnapshot -snapshot TestTable-snapshot1 -copy-to hdfs://retail4:8020/tmp/bak/
Java HotSpot(TM) 64-Bit Server VM warning: Using incremental CMS is deprecated and will likely be removed in a future release
21/02/05 14:22:40 INFO snapshot.ExportSnapshot: Copy Snapshot Manifest
21/02/05 14:22:40 INFO hdfs.DFSClient: Created token for hdfs: HDFS_DELEGATION_TOKEN owner=hdfs/retail2@DOMAIN.COM, renewer=yarn, realUser=, issueDate=1612506160711, maxDate=1613110960711, sequenceNumber=285, masterKeyId=112 on 10.18.60.113:8020
21/02/05 14:22:40 INFO security.TokenCache: Got dt for hdfs://retail4:8020; Kind: HDFS_DELEGATION_TOKEN, Service: 10.18.60.113:8020, Ident: (token for hdfs: HDFS_DELEGATION_TOKEN owner=hdfs/retail2@DOMAIN.COM, renewer=yarn, realUser=, issueDate=1612506160711, maxDate=1613110960711, sequenceNumber=285, masterKeyId=112)
21/02/05 14:22:40 INFO client.RMProxy: Connecting to ResourceManager at retail4/10.18.60.113:8032
21/02/05 14:22:41 INFO snapshot.ExportSnapshot: Loading Snapshot 'TestTable-snapshot1' hfile list
21/02/05 14:22:41 INFO Configuration.deprecation: hadoop.native.lib is deprecated. Instead, use io.native.lib.available
21/02/05 14:22:41 INFO mapreduce.JobSubmitter: number of splits:1
21/02/05 14:22:41 INFO mapreduce.JobSubmitter: Submitting tokens for job: job_1612494344882_0001
21/02/05 14:22:41 INFO mapreduce.JobSubmitter: Kind: HDFS_DELEGATION_TOKEN, Service: 10.18.60.113:8020, Ident: (token for hdfs: HDFS_DELEGATION_TOKEN owner=hdfs/retail2@DOMAIN.COM, renewer=yarn, realUser=, issueDate=1612506160711, maxDate=1613110960711, sequenceNumber=285, masterKeyId=112)
21/02/05 14:22:42 INFO impl.YarnClientImpl: Submitted application application_1612494344882_0001
21/02/05 14:22:42 INFO mapreduce.Job: The url to track the job: http://retail4:8088/proxy/application_1612494344882_0001/
21/02/05 14:22:42 INFO mapreduce.Job: Running job: job_1612494344882_0001
21/02/05 14:22:45 INFO mapreduce.Job: Job job_1612494344882_0001 running in uber mode : false
21/02/05 14:22:45 INFO mapreduce.Job:  map 0% reduce 0%
21/02/05 14:22:46 INFO mapreduce.Job: Job job_1612494344882_0001 failed with state FAILED due to: Application application_1612494344882_0001 failed 2 times due to AM Container for appattempt_1612494344882_0001_000002 exited with  exitCode: -1000
For more detailed output, check application tracking page:http://retail4:8088/proxy/application_1612494344882_0001/Then, click on links to logs of each attempt.
Diagnostics: Application application_1612494344882_0001 initialization failed (exitCode=255) with output: main : command provided 0
main : run as user is hdfs
main : requested yarn user is hdfs
Requested user hdfs is banned

Failing this attempt. Failing the application.
21/02/05 14:22:46 INFO mapreduce.Job: Counters: 0
21/02/05 14:22:46 ERROR snapshot.ExportSnapshot: Snapshot export failed
org.apache.hadoop.hbase.snapshot.ExportSnapshotException: Copy Files Map-Reduce Job failed
        at org.apache.hadoop.hbase.snapshot.ExportSnapshot.runCopyJob(ExportSnapshot.java:825)
        at org.apache.hadoop.hbase.snapshot.ExportSnapshot.run(ExportSnapshot.java:1020)
        at org.apache.hadoop.util.ToolRunner.run(ToolRunner.java:70)
        at org.apache.hadoop.hbase.snapshot.ExportSnapshot.innerMain(ExportSnapshot.java:1094)
        at org.apache.hadoop.hbase.snapshot.ExportSnapshot.main(ExportSnapshot.java:1098)
[root@retail2 ~]#
[root@retail2 ~]#
[root@retail2 ~]#
[root@retail2 ~]#  hdfs dfs -ls hdfs://retail4:8020/tmp/
Found 6 items
drwxrwxrwx   - hdfs   supergroup          0 2021-02-05 14:26 hdfs://retail4:8020/tmp/.cloudera_health_monitoring_canary_files
drwxrwxr-x   - hbase  supergroup          0 2021-02-04 14:45 hdfs://retail4:8020/tmp/bak
drwxr-xr-x   - yarn   supergroup          0 2020-07-09 22:47 hdfs://retail4:8020/tmp/hadoop-yarn
drwx--x--x   - hbase  supergroup          0 2020-11-11 16:50 hdfs://retail4:8020/tmp/hbase-staging
drwx-wx-wx   - hive   supergroup          0 2020-10-30 15:15 hdfs://retail4:8020/tmp/hive
drwxrwxrwt   - mapred hadoop              0 2020-09-16 17:14 hdfs://retail4:8020/tmp/logs
[root@retail2 ~]#
[root@retail2 ~]#
[root@retail2 ~]#  hdfs dfs -ls hdfs://retail4:8020/tmp/bak/
Found 1 items
drwxr-xr-x   - hbase supergroup          0 2021-02-04 14:45 hdfs://retail4:8020/tmp/bak/.hbase-snapshot
[root@retail2 ~]#
[root@retail2 ~]#  hdfs dfs -chmod -R g+w  hdfs://retail4:8020/tmp/bak/
[root@retail2 ~]#
[root@retail2 ~]#
[root@retail2 ~]#  hdfs dfs -ls hdfs://retail4:8020/tmp/bak/
Found 1 items
drwxrwxr-x   - hbase supergroup          0 2021-02-04 14:45 hdfs://retail4:8020/tmp/bak/.hbase-snapshot
[root@retail2 ~]#  hdfs dfs -ls hdfs://retail4:8020/tmp/bak/.hbase-snapshot
Found 1 items
drwxrwxr-x   - hbase supergroup          0 2021-02-05 14:22 hdfs://retail4:8020/tmp/bak/.hbase-snapshot/.tmp


[root@retail1 ~]# pssh -h /cdhdata/bak/list_krb_clients -P -l root groupadd supergroup
[1] 15:05:29 [FAILURE] retail2 Exited with error code 9
[2] 15:05:29 [SUCCESS] retail4
[3] 15:05:29 [SUCCESS] retail3
[root@retail1 ~]# vim /cdhdata/bak/list_krb_clients
[root@retail1 ~]#
[root@retail1 ~]#
[root@retail1 ~]#
[root@retail1 ~]# pssh -h /cdhdata/bak/list_krb_clients -P -l root usermod -a -G supergroup hive
[1] 15:06:31 [SUCCESS] retail1
[2] 15:06:31 [SUCCESS] retail3
[3] 15:06:31 [SUCCESS] retail2
[4] 15:06:31 [SUCCESS] retail4
[root@retail1 ~]# pssh -h /cdhdata/bak/list_krb_clients -P -l root usermod -a -G supergroup hbase
[1] 15:06:38 [SUCCESS] retail1
[2] 15:06:38 [SUCCESS] retail3
[3] 15:06:38 [SUCCESS] retail2
[4] 15:06:38 [SUCCESS] retail4
[root@retail1 ~]# pssh -h /cdhdata/bak/list_krb_clients -P -l root tail -2 /etc/group
retail2: yy:x:1006:
supergroup:x:1101:hive,hbase
[1] 15:06:49 [SUCCESS] retail2
retail1: yy:x:1007:
supergroup:x:1101:hbase,hive
[2] 15:06:49 [SUCCESS] retail1
retail4: yy:x:1009:
supergroup:x:1103:hive,hbase
[3] 15:06:49 [SUCCESS] retail4
retail3: yy:x:1009:
supergroup:x:1103:hive,hbase
[4] 15:06:49 [SUCCESS] retail3
[root@retail1 ~]# su - hive
[hive@retail1 ~]$ hdfs dfs -rm -f -skipTrash hdfs://retail4:8020/tmp/bak/info.txt
Deleted hdfs://retail4:8020/tmp/bak/info.txt
[hive@retail1 ~]$
[hive@retail1 ~]$
[hive@retail1 ~]$
[hive@retail1 ~]$ hdfs dfs -copyFromLocal /cdhdata/bak/list_krb_clients hdfs://retail4:8020/tmp/bak/
[hive@retail1 ~]$ hdfs dfs -ls hdfs://retail4:8020/tmp/bak
Found 1 items
-rw-r--r--   3 hive supergroup         32 2021-02-05 15:11 hdfs://retail4:8020/tmp/bak/list_krb_clients
[hive@retail1 ~]$

[root@retail1 ~]# sudo -u hbase hdfs dfs -cp hdfs://retail4:8020/tmp/bak/.hbase-snapshot/TestTable-snapshot1 hdfs://retail4:8020/hbase/.hbase-snapshot/
21/02/05 16:27:02 WARN security.UserGroupInformation: PriviledgedActionException as:hbase (auth:KERBEROS) cause:javax.security.sasl.SaslException: GSS initiate failed [Caused by GSSException: No valid credentials provided (Mechanism level: Failed to find any Kerberos tgt)]
21/02/05 16:27:02 WARN ipc.Client: Exception encountered while connecting to the server : javax.security.sasl.SaslException: GSS initiate failed [Caused by GSSException: No valid credentials provided (Mechanism level: Failed to find any Kerberos tgt)]
21/02/05 16:27:02 WARN security.UserGroupInformation: PriviledgedActionException as:hbase (auth:KERBEROS) cause:java.io.IOException: javax.security.sasl.SaslException: GSS initiate failed [Caused by GSSException: No valid credentials provided (Mechanism level: Failed to find any Kerberos tgt)]
cp: Failed on local exception: java.io.IOException: javax.security.sasl.SaslException: GSS initiate failed [Caused by GSSException: No valid credentials provided (Mechanism level: Failed to find any Kerberos tgt)]; Host Details : local host is: "retail1/10.18.60.114"; destination host is: "retail4":8020;
[root@retail1 ~]# klist
Ticket cache: FILE:/tmp/krb5cc_0
Default principal: hbase/retail1@DOMAIN.COM

Valid starting       Expires              Service principal
02/05/2021 14:36:36  02/06/2021 14:36:36  krbtgt/DOMAIN.COM@DOMAIN.COM
        renew until 02/09/2021 18:16:03
[root@retail1 ~]#
[root@retail1 ~]


