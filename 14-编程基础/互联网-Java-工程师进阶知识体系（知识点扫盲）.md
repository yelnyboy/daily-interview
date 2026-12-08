# 互联网 Java 工程师进阶知识体系（知识点扫盲）

**日期**: 2026-12-08 | **类型**: Theory | **原始分类**: Java并发 | **路线图模块**: 14-编程基础 | **难度**: 高级 | **来源**: GitHub

## 解答

该主题对应互联网 Java 工程师进阶知识体系，核心模块包括：
1. Java 并发编程：线程池（ThreadPoolExecutor 七大参数、拒绝策略）、AQS 原理、synchronized 与 Lock 区别、volatile 与 JMM 内存模型、CAS 与原子类、ThreadLocal 原理与内存泄漏、ConcurrentHashMap 演进（JDK7 分段锁到 JDK8 CAS+synchronized）。
2. JVM：内存结构（堆、栈、方法区、元空间）、类加载机制（双亲委派）、垃圾回收算法与收集器（CMS、G1、ZGC）、调优参数与 OOM 排查。
3. 数据库：MySQL 索引原理（B+树）、事务隔离级别与 MVCC、锁机制、SQL 优化、分库分表。
4. 分布式：CAP 理论、分布式事务（2PC、TCC、消息最终一致性）、分布式锁（Redis/ZooKeeper）、一致性算法（Raft、Paxos）、限流熔断降级。
5. 中间件：Redis 数据结构与缓存问题（穿透、击穿、雪崩）、消息队列（Kafka/RocketMQ 的顺序、重复消费、事务消息）、注册中心与 RPC 原理。
6. 计算网络与操作系统：TCP 三次握手、HTTP/HTTPS、IO 多路复用（select/poll/epoll）、零拷贝。
面试建议：每个模块掌握原理 + 场景题，如高并发下单如何设计（缓存 + MQ 削峰 + 分布式锁 + 幂等）。
常见追问：线程池参数如何设置；G1 与 CMS 区别；Redis 分布式锁的续期问题。

## 核心考点

- 线程池与AQS
- JVM垃圾回收
- MySQL索引与MVCC
- 分布式事务与锁
- Redis缓存三兄弟问题

## 常见追问

> 请结合一个高并发秒杀场景，说明你会用到上述哪些知识点并如何组合使用？

**参考链接**: [https://github.com/doocs/advanced-java](https://github.com/doocs/advanced-java)
