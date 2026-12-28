# Redis 是什么？

**日期**: 2026-12-28 | **类型**: Theory | **原始分类**: 中间件 | **路线图模块**: 14-编程基础 | **难度**: 初级 | **来源**: GitHub

## 解答

Redis（Remote Dictionary Server）是一个开源的、基于内存的键值数据库，同时支持数据持久化。

核心要点：
1. 内存存储：数据主要放在内存中，读写性能极高，单机 QPS 可达 10 万级别。
2. 丰富的数据结构：支持 String、Hash、List、Set、ZSet（有序集合），以及 Bitmap、HyperLogLog、Geo、Stream 等高级类型。
3. 单线程模型：命令执行采用单线程（6.0 后网络 IO 多线程），避免了锁竞争，保证命令原子性。
4. 持久化机制：RDB（定时快照）和 AOF（追加日志）两种方式，可组合使用。
5. 高可用与扩展：支持主从复制、哨兵自动故障转移、Cluster 集群分片（16384 个槽）。

典型应用场景：缓存（加速热点数据访问）、分布式锁（SETNX/Redisson）、计数器与限流、排行榜、消息队列、会话共享。

常见追问：
1. 缓存穿透、击穿、雪崩的区别与解决方案。
2. RDB 与 AOF 的优缺点及选择。
3. 如何用 Redis 实现分布式锁，以及 RedLock 的争议。
4. 为什么 Redis 快（内存 + IO 多路复用 epoll + 高效数据结构）。

## 核心考点

- 内存键值数据库
- 数据结构
- 持久化RDB/AOF
- 主从与集群
- 缓存应用场景

## 常见追问

> Redis 的 RDB 和 AOF 两种持久化方式各有什么优缺点，生产环境如何选择？

**参考链接**: [https://github.com/taizilongxu/interview_python](https://github.com/taizilongxu/interview_python)
