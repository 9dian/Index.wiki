# 介绍

## producer

## consumer

|  文件大小 |  常规文件传输（ms） |  ZeroCopy（ms） |
|-----------|---------------------|-----------------|
| 10 MB     | 205                 | 61              |
| 20 MB     | 330                 | 120             |
| 50 MB     | 750                 | 310             |
| 100 MB    | 1300                | 600             |
| 200 MB    | 330                 | 120             |
| 500 MB    | 5055                | 2708            |


# 配置
## producer

按照重要性分类, 基于版本0.11.0.0

高
bootstrap.servers
一组host和port用于初始化连接. 不管这里配置了多少台server, 都只是用作发现整个集群全部server信息. 这个配置不需要包含集群所有的机器信息. 但是最好多于一个, 以防服务器挂掉.

key.serializer
用来序列化key的Serializer接口的实现类.

value.serializer
用来序列化value的Serializer接口的实现类

acks
producer希望leader返回的用于确认请求完成的确认数量. 可选值 all, -1, 0 1. 默认值为1

acks=0 不需要等待服务器的确认. 这是retries设置无效. 响应里来自服务端的offset总是-1. producer只管发不管发送成功与否。延迟低，容易丢失数据。
acks=1 表示leader写入成功（但是并没有刷新到磁盘）后即向producer响应。延迟中等，一旦leader副本挂了，就会丢失数据。
acks=all等待数据完成副本的复制, 等同于-1. 假如需要保证消息不丢失, 需要使用该设置. 同时需要设置unclean.leader.election.enable为true, 保证当ISR列表为空时, 选择其他存活的副本作为新的leader.
buffer.memory
producer可以使用的最大内存来缓存等待发送到server端的消息. 如果消息速度大于producer交付到server端的阻塞时间max.block.ms, 将会抛出异常. 默认值33554432 byte (32m). 这个设置不是一个严格的边界, 因为producer除了用来缓存消息, 还要用来进行压缩.

compression.type
producer压缩数据的类型, 默认为none, 就是不压缩. 可选none, gzip, snappy 和lz4. 压缩整个batch的数据, 因此batch的效果对压缩率也有影响. 更多的批处理意味着更好的压缩

retries
设置大于零的值将导致客户端重新发送其发送失败并发生潜在的瞬时错误的记录. 相当于client在发送失败的时候会重新发行. 如果设置了retries而没有将max.in.flight.request.per.connection设置为1, 在两个batch发送到同一个partition时有可能打乱消息的发送顺序(第一个发送失败, 而第二个发送成功)

中
batch.size
producer会尝试批量发送属于同一个partition的消息以减少请求的数量. 这样可以提升客户端和服务端的性能. 默认大小是16348 byte (16k).

发送到broker的请求可以包含多个batch, 每个batch的数据属于同一个partition.

太小的batch会降低吞吐. 太大会浪费内存.

client.id
发送请求时传递给服务端的id字符. 用来追溯请求源, 除了使用ip/port. 服务端的请求日志中会包含一个合理的应用名. 默认为空

linger.ms
在正常负载的情况下, 要想减少请求的数量. 加上一个认为的延迟: 不是立即发送消息, 而是延迟等待更多的消息一起批量发送. 类似TCP中的Nagle算法. 当获得了batch.size的同一partition的消息会立即发送, 不管linger.ms的设置. 假如要发送的消息比较少, 会等待指定的时间以获取更多的消息.

默认设置为0 ms(没有延迟).

max.block.ms
控制KafkaProducer.send()和KafkaProducer.partitionsFor()的阻塞时间. 这些方法会因为buffer满了或者metadata不可用而阻塞. 用户设置在serializers或者partitioner中的阻塞不会计算在内.

max.request.size
请求的最大大小（以字节为单位）。 此设置将限制生产者在单个请求中发送的记录批次数，以避免发送巨大的请求。 这也是最大记录批量大小的上限。 请注意，服务器拥有自己的记录批量大小，可能与此不同。

partitioner.class
Partitioner接口的实现类, 默认是org.apache.kafka.clients.producer.internals.DefaultPartitioner. 需要处理数据倾斜等原因调整分区逻辑的时候使用.

request.timeout.ms
配置控制客户端等待请求响应的最长时间。 如果在超时之前未收到响应，客户端将在必要时重新发送请求，如果重试耗尽，则该请求将失败。 这应该大于replica.lag.time.max.ms(broker配置)，以减少由于不必要的生产者重试引起的消息重复的可能性。

低
enable.idempotence
设置为’true’, 将开启exactly-once模式. 设置为’false’(默认值), producer会因为borker失败等原因重试发送, 可能会导致消息重复.

设置为’true’时需要结合max.in.flight.requests.per.connection设为’1’和retires不能为’0’, 同时acks需要设置为’all’或者’’-1’.

interceptor.classes
一组ProducerInterceptor接口的实现类, 默认为null. 可以通过该接口的实现类去拦截(可能需要修改)producer要发送的消息在发送到服务端之前.

max.in.flight.requests.per.connection
没有被确认unacknowledge的batch数, 如果设置大于1在retries设置了的情况下会出现消息发送顺序错误.

retry.backoff.ms
失败请求重试的间隔时间. 默认是100毫秒

transaction.timeout.ms
事务协调器等待producer更新事务状态的最大毫秒数, 超过的话事务协调器会终止进行中的事务. 如果设置的时间大于broker的max.transaction.timeout.ms会收到InvalidTransactionTimeout错误.

transactional.id
用于事务传递的TransactionalId。 这使得可以跨越多个生产者会话的可靠性语义，因为它允许客户端保证在开始任何新事务之前使用相同的TransactionalId的事务已经完成。 如果没有提供TransactionalId，则生产者被限制为幂等传递。 请注意，如果配置了TransactionalId，则必须启用enable.idempotence。 默认值为空，这意味着无法使用事务。

# dev sandbox list
## 2018-10

excluding zookeeper
```
ubuntu@dev01:/usr/local/confluent-4.0.0/etc$ find . -type f -exec grep '172\.' {} \; -print
zookeeper.connect=172.18.98.75:2181,172.18.98.76:2181,172.18.98.77:2181
bootstrap.servers=PLAINTEXT://172.18.98.75:9092,PLAINTEXT://172.18.98.76:9092,PLAINTEXT://172.18.98.77:9092
./kafka-rest/kafka-rest.properties
listeners = PLAINTEXT://172.18.98.75:9092
zookeeper.connect=172.18.98.75:2181,172.18.98.76:2181,172.18.98.77:2181
./kafka/server.properties
bootstrap.servers=172.18.98.75:9092,172.18.98.76:9092,172.18.98.77:9092
./schema-registry/connect-avro-distributed.properties
kafkastore.connection.url=172.18.98.75:2181,172.18.98.76:2181,172.18.98.77:2181
./schema-registry/schema-registry.properties
bootstrap.servers=172.18.98.75:9092,172.18.98.76:9092,172.18.98.77:9092
./schema-registry/connect-avro-standalone.properties
ubuntu@dev01:/usr/local/confluent-4.0.0/etc$ vim ./kafka-rest/kafka-rest.properties
```


### 20181023

允许	自定义 TCP
	
80/80	地址段访问
	
122.226.185.212

允许	自定义 TCP
	
5001/5001	地址段访问
	
122.226.185.212

[zk: 172.18.98.75,172.18.98.76,172.18.98.77(CONNECTED) 2] get /controller
{"version":1,"brokerid":1,"timestamp":"1535473474613"}

kafka-configs --bootstrap-server localhost:9092 --entity-type brokers --entity-name 0 --alter --add-config log.cleaner.threads=2
kafka-configs --zookeeper 172.18.98.75,172.18.98.76,172.18.98.77 --entity-type brokers --entity-name 0 --describe

kafka-topics --zookeeper 172.18.98.75,172.18.98.76,172.18.98.77 --topic 'cWhkY2NnY2Nn.2018.10.24' --describe

Segment logs are where messages are stored
Each message is its value, offset, timestamp, key, message size, compression codec, checksum, and version of the message format.
The data format on disk is exactly the same as what the broker receives from the producer over the network and sends to its consumers. This allows Kafka to efficiently transfer data with zero copy.


kafka-topics --zookeeper dev01,dev02,dev03 --list

kafka-topics --zookeeper mvxl58434:2181,mvxl65161:2181,mvxl74089:2181 --list
```
[root@ics-kafka-prod3 cWhkY2NnY2Nn.2018.10.24-0]# kafka-run-class kafka.tools.DumpLogSegments --deep-iteration --print-data-log --files /data/kafka/kafka-logs/cWhkY2NnY2Nn.2018.10.24-0/00000000000000000000.log | more
Dumping /data/kafka/kafka-logs/cWhkY2NnY2Nn.2018.10.24-0/00000000000000000000.log
Starting offset: 0
offset: 0 position: 0 CreateTime: 1540310456711 isvalid: true keysize: 54 valuesize: 129 magic: 2 compresscodec: NONE producerId: -1 producerEpoch: -1 sequence: -1 isTransactional:
 false headerKeys: [] key:
offset: 1 position: 253 CreateTime: 1540310531470 isvalid: true keysize: 54 valuesize: 121 magic: 2 compresscodec: NONE producerId: -1 producerEpoch: -1 sequence: -1 isTransactiona
l: false headerKeys: [] key:
offset: 2 position: 498 CreateTime: 1540310742615 isvalid: true keysize: 54 valuesize: 104 magic: 2 compresscodec: NONE producerId: -1 producerEpoch: -1 sequence: -1 isTransactiona
l: false headerKeys: [] key:
```
kafka-consumer-groups --bootstrap-server dev01:9092,dev02:9092,dev03:9092 --group test-consumer-group --describe


第六：这个问题如何解决？
 
    官方给出的默认示例并不可靠，并没有考虑到网络繁忙的情况，并不适合生产。

    故kafka一定要配置上消息重试的机制，并且重试的时间间隔一定要长一些，默认1秒钟并不符合生产环境（网络中断时间有可能超过1秒）。

    延云认为，增加如下参数会较大幅度的减少kafka写入数据照成的数据丢失，在公司实测，目前还没遇到数据丢失的情况。
```
         props.put("compression.type", "gzip");
         props.put("linger.ms", "50");
         props.put("acks", "all");
         props.put("retries ", 30);
         props.put("reconnect.backoff.ms ", 20000);
         props.put("retry.backoff.ms", 20000);
```


## 2020=07 

in kafka-run-classh.sh - kafka uses the following variables:

```
$KAFKA_HEAP_OPTS
$KAFKA_JVM_PERFORMANCE_OPTS
$KAFKA_GC_LOG_OPTS
$KAFKA_JMX_OPTS
$KAFKA_LOG4J_OPTS  
export KAFKA_HEAP_OPTS="-Xmx1G -Xms1G" 
export KAFKA_JMX_OPTS="-Dcom.sun.management.jmxremote -Dcom.sun.management.jmxremote.port=12346 -Dcom.sun.management.jmxremote.rmi.port=12346 -Dcom.sun.management.jmxremote.local.only=false -Dcom.sun.management.jmxremote.authenticate=false -Dcom.sun.management.jmxremote.ssl=false" 
bin/kafka-server-start.sh -daemon config/server.properties
```



官方的说明来看，未来offset的zookeeper存储将会被弃用。因此现有的基于kafka的项目如果今后计划保持更新的话，可以考虑在合适的时候将offset迁移到kafka broker上。

以下是迁移步骤：
1. consumer.properties: 在consume config中，修改offsets.storage=kafka并且dual.commit.enabled=true。
offsets.storage=kafka
# 同时提交offset到zookeeper和offset manager上，这是为了保证在迁移过程中offset不会丢失
dual.commit.enabled=true
2. rolling restart consumers(参考下面)并且确认运行正常。这时已经完成offset的迁移工作。
3. 修改consumer config，dual.commit.enabled=false。双重提交offset会带来额外的开销，在完成迁移工作之后最好把这项配置关闭。
4. rolling restart consumers


kafka rolling restart
This is a production cluster and you don't want any data loss.
You have partition replicas spanned across the brokers
For each partition you have at least one replica on each broker
all zks are accessible by each broker
This is how I would do it

Take down individual broker.
When one of the broker is down, then describe the topics to check if only replicas that are not shown, belong to broker which was taken down.
Restart the broker and again verify that all partitions are in sync before going for next broker.
Then stop-start each zk individually, each time tracking if all replicas and partitions are in sync. That way at least one zk is available for 2 brokers to maintain their meta data

broker3 stop & start
[apps@mvxl58434 kafka-logs]$ kafka-topics --bootstrap-server mvxl58434:9092,mvxl65161:9092,mvxl74089:9092 --describe --topic "myTopic"
Topic: myTopic  PartitionCount: 2       ReplicationFactor: 3    Configs: min.insync.replicas=2,segment.bytes=1073741824
        Topic: myTopic  Partition: 0    Leader: 1       Replicas: 1,2,3 Isr: 1,2,3
        Topic: myTopic  Partition: 1    Leader: 2       Replicas: 2,3,1 Isr: 2,3,1

kafka-server-stop && tail -50f /opt/confluent/logs/kafkaServer.out
		
[apps@mvxl58434 kafka-logs]$ kafka-topics --bootstrap-server mvxl58434:9092,mvxl65161:9092,mvxl74089:9092 --describe --topic "myTopic"
[2020-07-20 20:57:44,072] WARN [AdminClient clientId=adminclient-1] Connection to node -3 (mvxl74089/10.18.62.71:9092) could not be established. Broker may not be available. (org.apache.kafka.clients.NetworkClient)
Topic: myTopic  PartitionCount: 2       ReplicationFactor: 3    Configs: min.insync.replicas=2,segment.bytes=1073741824
        Topic: myTopic  Partition: 0    Leader: 1       Replicas: 1,2,3 Isr: 1,2
        Topic: myTopic  Partition: 1    Leader: 2       Replicas: 2,3,1 Isr: 2,1


kafka-server-start -daemon /opt/confluent/etc/kafka/server.properties && tail -50f /opt/confluent/logs/kafkaServer.out	
	
		[apps@mvxl58434 kafka-logs]$ kafka-topics --bootstrap-server mvxl58434:9092,mvxl65161:9092,mvxl74089:9092 --describe --topic "myTopic"
Topic: myTopic  PartitionCount: 2       ReplicationFactor: 3    Configs: min.insync.replicas=2,segment.bytes=1073741824
        Topic: myTopic  Partition: 0    Leader: 1       Replicas: 1,2,3 Isr: 1,2
        Topic: myTopic  Partition: 1    Leader: 2       Replicas: 2,3,1 Isr: 2,1

broker 2 stop & start
[apps@mvxl58434 kafka-logs]$ kafka-topics --bootstrap-server mvxl58434:9092,mvxl65161:9092,mvxl74089:9092 --describe --topic "myTopic"
Topic: myTopic  PartitionCount: 2       ReplicationFactor: 3    Configs: min.insync.replicas=2,segment.bytes=1073741824
        Topic: myTopic  Partition: 0    Leader: 1       Replicas: 1,2,3 Isr: 1,2,3
        Topic: myTopic  Partition: 1    Leader: 2       Replicas: 2,3,1 Isr: 2,1,3
kafka-server-stop && tail -50f /opt/confluent/logs/kafkaServer.out
[apps@mvxl58434 kafka-logs]$ kafka-topics --bootstrap-server mvxl58434:9092,mvxl65161:9092,mvxl74089:9092 --describe --topic "myTopic"
[2020-07-20 21:06:30,461] WARN [AdminClient clientId=adminclient-1] Connection to node -2 (mvxl65161/10.18.62.70:9092) could not be established. Broker may not be available. (org.apache.kafka.clients.NetworkClient)
Topic: myTopic  PartitionCount: 2       ReplicationFactor: 3    Configs: min.insync.replicas=2,segment.bytes=1073741824
        Topic: myTopic  Partition: 0    Leader: 1       Replicas: 1,2,3 Isr: 1,3
        Topic: myTopic  Partition: 1    Leader: 3       Replicas: 2,3,1 Isr: 1,3

kafka-server-start -daemon /opt/confluent/etc/kafka/server.properties && tail -50f /opt/confluent/logs/kafkaServer.out			
[apps@mvxl58434 kafka-logs]$ kafka-topics --bootstrap-server mvxl58434:9092,mvxl65161:9092,mvxl74089:9092 --describe --topic "myTopic"
Topic: myTopic  PartitionCount: 2       ReplicationFactor: 3    Configs: min.insync.replicas=2,segment.bytes=1073741824
        Topic: myTopic  Partition: 0    Leader: 1       Replicas: 1,2,3 Isr: 1,3,2
        Topic: myTopic  Partition: 1    Leader: 3       Replicas: 2,3,1 Isr: 1,3,2


broker 1 stop & start
[apps@mvxl58434 kafka-logs]$ kafka-topics --bootstrap-server mvxl58434:9092,mvxl65161:9092,mvxl74089:9092 --describe --topic "myTopic"
Topic: myTopic  PartitionCount: 2       ReplicationFactor: 3    Configs: min.insync.replicas=2,segment.bytes=1073741824
        Topic: myTopic  Partition: 0    Leader: 1       Replicas: 1,2,3 Isr: 1,3,2
        Topic: myTopic  Partition: 1    Leader: 2       Replicas: 2,3,1 Isr: 1,3,2
kafka-server-stop && tail -50f /opt/confluent/logs/kafkaServer.out

zookeeper : controller 	{"version":1,"brokerid":2,"timestamp":"1595250693050"} 

[apps@mvxl58434 kafka-logs]$ kafka-topics --bootstrap-server mvxl58434:9092,mvxl65161:9092,mvxl74089:9092 --describe --topic "myTopic"
[2020-07-20 21:11:55,111] WARN [AdminClient clientId=adminclient-1] Connection to node -1 (mvxl58434/10.18.62.69:9092) could not be established. Broker may not be available. (org.apache.kafka.clients.NetworkClient)
Topic: myTopic  PartitionCount: 2       ReplicationFactor: 3    Configs: min.insync.replicas=2,segment.bytes=1073741824
        Topic: myTopic  Partition: 0    Leader: 2       Replicas: 1,2,3 Isr: 3,2
        Topic: myTopic  Partition: 1    Leader: 2       Replicas: 2,3,1 Isr: 3,2
kafka-server-start -daemon /opt/confluent/etc/kafka/server.properties && tail -50f /opt/confluent/logs/kafkaServer.out 
zookeeper-server-start -daemon /opt/confluent/etc/kafka/zookeeper.properties && tail -20f /opt/confluent/logs/zookeeper.out
 
--bootstrap-server mvxl58434:9092,mvxl65161:9092,mvxl74089:9092 

kafka-console-consumer  --bootstrap-server mvxl58434:9092,mvxl65161:9092,mvxl74089:9092 --topic "00sftest" --from-beginning

kafka-console-producer --bootstrap-server mvxl58434:9092,mvxl65161:9092,mvxl74089:9092 --topic "00sftest"
 
datarev_0x1c_state_prod_iot
dual.commit.enabled=true
offsets.storage=kafka


-Xms6g -Xmx6g -XX:MetaspaceSize=96m -XX:+UseG1GC -XX:MaxGCPauseMillis=20
       -XX:InitiatingHeapOccupancyPercent=35 -XX:G1HeapRegionSize=16M
       -XX:MinMetaspaceFreeRatio=50 -XX:MaxMetaspaceFreeRatio=80

Looking at kafka-run-classh.sh - kafka uses the following variables:
$KAFKA_HEAP_OPTS
$KAFKA_JVM_PERFORMANCE_OPTS
$KAFKA_GC_LOG_OPTS
$KAFKA_JMX_OPTS
$KAFKA_LOG4J_OPTS
You can run it via:	   
export KAFKA_HEAP_OPTS="-Xmx1G -Xms1G" 
export KAFKA_JMX_OPTS="-Dcom.sun.management.jmxremote -Dcom.sun.management.jmxremote.port=12346 -Dcom.sun.management.jmxremote.rmi.port=12346 -Dcom.sun.management.jmxremote.local.only=false -Dcom.sun.management.jmxremote.authenticate=false -Dcom.sun.management.jmxremote.ssl=false" 
bin/kafka-server-start.sh -daemon config/server.properties


in /bin/kafka-server-start.sh:
export KAFKA_HEAP_OPTS="-Xmx8G -Xms4G"
or in /bin/kafka-run-class.sh:
KAFKA_JVM_PERFORMANCE_OPTS="-server -XX:+UseCompressedOops -XX:+UseParNewGC -XX:+UseConcMarkSweepGC -XX:+CMSClassUnloadingEnabled -XX:+CMSScavengeBeforeRemark -XX:+DisableExplicitGC -Djava.awt.headless=true"



 Error processing append operation on partition __consumer_offsets-17 (kafka.server.ReplicaManager)
org.apache.kafka.common.errors.NotEnoughReplicasException: The size of the current ISR Set(3) is insufficient to satisfy the min.isr requirement of 2 for partition __consumer_offsets-17

Error processing append operation on partition __consumer_offsets-17 (kafka.server.ReplicaManager)
org.apache.kafka.common.errors.NotEnoughReplicasException: The size of the current ISR Set(3) is insufficient to satisfy the min.isr requirement of 2 for partition __consumer_offsets-17


Error processing append operation on partition __consumer_offsets-17 (kafka.server.ReplicaManager)
org.apache.kafka.common.errors.NotEnoughReplicasException: The size of the current ISR Set(3) is insufficient to satisfy the min.isr requirement of 2 for partition __consumer_offsets-17

/opt/confluent/logs/server.log.2020-07-21-12:org.apache.kafka.common.errors.NotEnoughReplicasException: The size of the current ISR Set(2) is insufficient to satisfy the min.isr requirement of 2 for partition __consum
er_offsets-16

Soft deletion:- (rentention.ms=1000) (using kafka-configs.sh).
bin/kafka-configs.sh --zookeeper 192.168.1.10:2181 --alter --entity-name kafka_topic3p3r --entity-type topics  --add-config retention.ms=1000
Completed Updating config for entity: topic 'kafka_topic3p3r'.
Setting to default:- 7 days 
bin/kafka-configs.sh --zookeeper 192.168.1.10:2181 --alter --entity-name kafka_topic3p3r --entity-type topics  --add-config retention.ms=604800000


获取 topic 当前消息数
--time -1表示最大位移 --time -2表示最早位移
kafka-run-class kafka.tools.GetOffsetShell --broker-list mvxl58434:9092,mvxl65161:9092,mvxl74089:9092  --topic 1sftest --time -1

kafka-run-class kafka.tools.GetOffsetShell --broker-list mvxl58434:9092,mvxl65161:9092,mvxl74089:9092  --topic  datarev_0x1c_state_prod_iot --time 2

kafka-run-class kafka.tools.DumpLogSegments --files /data/kafka-logs/datarev_0x1c_state_prod_iot-0/00000000000074859490.log --print-data-log --deep-iteration > /tmp/secLog.log

kafka-consumer-groups  --bootstrap-server mvxl58434:9092,mvxl65161:9092,mvxl74089:9092 --group iot00 --describe
kafka-consumer-groups  --bootstrap-server mvxl58434:9092,mvxl65161:9092,mvxl74089:9092 --reset-offsets --group "iot01" --topic "datarev_0x1c_state_prod_iot" --partition 0 --to-latest

kafka-run-class kafka.tools.ConsumerOffsetChecker --bootstrap-server mvxl58434:9092,mvxl65161:9092,mvxl74089:9092 --group "iot01"

kafka-console-consumer --consumer.config /tmp/consumer.config --formatter "kafka.coordinator.group.GroupMetadataManager\$OffsetsMessageFormatter"  $bs --topic __consumer_offsets --from-beginning

