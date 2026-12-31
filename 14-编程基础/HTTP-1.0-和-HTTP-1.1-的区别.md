# HTTP 1.0 和 HTTP 1.1 的区别

**日期**: 2026-12-31 | **类型**: Theory | **原始分类**: 计算机网络 | **路线图模块**: 14-编程基础 | **难度**: 中级 | **来源**: GitHub

## 解答

HTTP 1.0 和 HTTP 1.1 的主要区别如下：

1. 长连接（持久连接）：HTTP 1.0 默认每次请求都建立新 TCP 连接，可通过 Connection: keep-alive 非标准头部开启长连接；HTTP 1.1 默认开启持久连接，多个请求可复用同一 TCP 连接，减少握手开销。
2. 管道化（Pipelining）：HTTP 1.1 支持管道化，客户端可同时发送多个请求而无需等待响应，但服务器必须按序响应，存在队头阻塞问题，实际应用较少。
3. Host 头部：HTTP 1.1 强制要求 Host 头，支持虚拟主机（一台服务器多个域名），HTTP 1.0 无此要求。
4. 缓存机制：HTTP 1.1 引入了更丰富的缓存控制策略，如 ETag、If-None-Match、Cache-Control 等头部，替代 1.0 的 Expires、If-Modified-Since。
5. 带宽优化：HTTP 1.1 支持断点续传（Range 请求）和 206 Partial Content 状态码，可只传输资源的部分内容，节省带宽。
6. 状态码扩展：HTTP 1.1 新增了 100 Continue、409 Conflict、410 Gone 等状态码，语义更完善。
7. 请求方法：HTTP 1.1 新增 OPTIONS、PUT、DELETE、TRACE、CONNECT 方法，为 RESTful 设计奠定基础。

常见追问点：HTTP 1.1 的队头阻塞如何解决（HTTP/2 多路复用）；HTTP/2 相比 1.1 的改进（二进制分帧、头部压缩、服务器推送）；keep-alive 的连接复用与超时管理。

## 核心考点

- 持久连接
- Host头与虚拟主机
- 缓存控制
- 断点续传Range
- 队头阻塞

## 常见追问

> HTTP/2 是如何通过多路复用解决 HTTP 1.1 的队头阻塞问题的？

**参考链接**: [https://github.com/taizilongxu/interview_python](https://github.com/taizilongxu/interview_python)
