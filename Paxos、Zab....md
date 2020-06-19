
Leslie Lamport： [Time, Clocks and the Ordering of Events in a Distributed System](https://www.microsoft.com/en-us/research/publication/time-clocks-ordering-events-distributed-system/?from=http%3A%2F%2Fresearch.microsoft.com%2Fen-us%2Fum%2Fpeople%2Flamport%2Fpubs%2Ftime-clocks.pdf)



### 活锁
有三种解决方案：

1. 在被打回第一阶段再次发起PrepareRequest请求前加入随机等待时间。
1. 设置一个超时时间，到达超时时间后，不再接收PrepareRequest请求。
1. 在proposer中选举出一个leader，通过leader统一发出PrepareRequest和AcceptRequest。