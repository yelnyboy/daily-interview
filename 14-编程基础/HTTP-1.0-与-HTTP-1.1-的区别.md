# HTTP 1.0 与 HTTP 1.1 的区别

**日期**: 2026-12-04 | **类型**: Theory | **原始分类**: 计算机网络 | **路线图模块**: 14-编程基础 | **难度**: 中级 | **来源**: GitHub

## 解答

HTTP 1.0 与 1.1 的主要区别如下：
1. 连接方式：HTTP 1.0 默认短连接，每次请求都要新建TCP连接；HTTP 1.1 默认长连接（持久连接），可在同一连接上传输多个请求，减少握手开销。
2. 管道化：HTTP 1.1 支持管道化（pipelining），客户端可同时发送多个请求，但服务器仍需按序响应，实际应用较少。
3. 缓存控制：HTTP 1.1 引入了更多缓存控制头，如 Cache-Control、ETag、If-None-Match 等，缓存机制更完善。
4. Host 头：HTTP 1.1 强制要求 Host 请求头，支持虚拟主机（一台服务器多个域名），这是1.0没有的。
5. 带宽优化：HTTP 1.1 支持断点续传（Range 请求）和 100 Continue 状态码，可只请求资源的一部分。
6. 状态码扩展：HTTP 1.1 新增了 206、409、410 等状态码，语义更丰富。
7. 请求方法：HTTP 1.1 新增 OPTIONS、PUT、DELETE、TRACE、CONNECT 方法。
常见追问点：HTTP 1.1 的队头阻塞（HOL blocking）问题；与 HTTP/2 多路复用的对比；长连接下 Connection: keep-alive 的作用。

## 核心考点

- 长连接与短连接
- Host请求头与虚拟主机
- 缓存控制机制
- 断点续传Range请求
- 队头阻塞问题

## 常见追问

> HTTP/2 是如何通过多路复用解决 HTTP 1.1 的队头阻塞问题的？

**参考链接**: [https://github.com/taizilongxu/interview_python](https://github.com/taizilongxu/interview_python)
