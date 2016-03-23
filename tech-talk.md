这周的techtalk，我们大概聊一下负载均衡。Tutormeet id： 570-981-627
 
HB  OSI 1-3  4-7  F5(transport via hardware), net scalar(software)
Round robin, ratio, priority, least connection, fastest, observe 2-7 failure, predictive, 
dynamic ratio-apm, dynamic server act(turn on bak serv), Qos, Tos, Rule
 
LB   OSI 4-7
a.	round robin DNS based on zone    4
b.	client-side LB, random.     4
c.	weighted round robin,     
d.	server load(last resp time, I/O, load resport)    7
e.	flash DNS(client check fast dns server resp) 7 
f.	green LB
g.	server side lb:　single point of failure, HA
h.	Persistence – session aware (db, cookie, cache server)        5
i.	consistent hashing
j.	SSL offload, TCP offload
k.	DDOS – syn cookies, delay binding.
 
讨论：
1.	DB failure, concurrent cache insert, async.  Begintrans->savedb->savecache->commit trans    LRU cache removal
2.	维度化
3.	lazy load,message sub进行同步  回源
4.	分布+本地
 
一致性Hash
1、平衡性(Balance)：平衡性是指哈希的结果能够尽可能分布到所有的缓冲中去，这样可以使得所有的缓冲空间都得到利用。很多哈希算法都能够满足这一条件。
2、单调性(Monotonicity)：单调性是指如果已经有一些内容通过哈希分派到了相应的缓冲中，又有新的缓冲加入到系统中。哈希的结果应能够保证原有已分配的内容可以被映射到原有的或者新的缓冲中去，而不会被映射到旧的缓冲集合中的其他缓冲区。 
3、分散性(Spread)：在分布式环境中，终端有可能看不到所有的缓冲，而是只能看到其中的一部分。当终端希望通过哈希过程将内容映射到缓冲上时，由于不同终端所见的缓冲范围有可能不同，从而导致哈希的结果不一致，最终的结果是相同的内容被不同的终端映射到不同的缓冲区中。这种情况显然是应该避免的，因为它导致相同内容被存储到不同缓冲中去，降低了系统存储的效率。分散性的定义就是上述情况发生的严重程度。好的哈希算法应能够尽量避免不一致的情况发生，也就是尽量降低分散性。 
4、负载(Load)：负载问题实际上是从另一个角度看待分散性问题。既然不同的终端可能将相同的内容映射到不同的缓冲区中，那么对于一个特定的缓冲区而言，也可能被不同的用户映射为不同 的内容。与分散性一样，这种情况也是应当避免的，因此好的哈希算法应能够尽量降低缓冲的负荷。
 
 
 
“虚拟节点”的hash计算可以采用对应节点的IP地址加数字后缀的方式。例如假设NODE1的IP地址为192.168.1.100。引入“虚拟节点”前，计算 cache A 的 hash 值：
Hash(“192.168.1.100”);
引入“虚拟节点”后，计算“虚拟节”点NODE1-1和NODE1-2的hash值：
Hash(“192.168.1.100#1”); // NODE1-1
Hash(“192.168.1.100#2”); // NODE1-2
 
