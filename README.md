![sihaqcil-cp · Web 安全与后端开发](https://raw.githubusercontent.com/sihaqcil-cp/sihaqcil-cp/main/profile-banner.svg)

我是一名关注 **Web 安全与后端开发** 的本科生。做学习资源平台时，我遇到了一个具体问题：同一个校园网出口后面可能有很多人，怎么判断一次限流拦下的是谁？这也是我开始用 JMeter 观察接口响应的原因。

## 项目手记

### 知识放映机 · 学习资源平台

`FastAPI`　`SQLite`　`Nginx`　`JMeter`

我用 FastAPI 和 SQLite 实现了登录，为需要登录的页面和 API 加上会话检查，再通过 Nginx 部署服务。压测时，我关注请求何时开始返回 `429`，以及正常访问和集中请求在响应上有什么差异。

### OceanBase seekdb · 向量检索实验

`Docker`　`SQL`　`L2 距离`

我在 Docker 中启动 seekdb，导入向量、建立 L2 距离索引，再用一个查询向量找出最接近的记录。这个实验把课本里的“距离”变成了可以用 SQL 查看的一组检索结果。

[查看 seekdb 学习用 fork ↗](https://github.com/sihaqcil-cp/seekdb111)

## 学习工作台

| 我想弄清楚的问题 | 从这里开始 |
| --- | --- |
| 退出登录后，怎样验证受保护接口的行为？ | [会话管理与 FastAPI 接口测试练习](https://github.com/sihaqcil-cp/sihaqcil-cp/blob/main/RESOURCES.md) |
| 循环队列绕回数组开头时，队首和队尾各指向哪里？ | [手算练习](https://github.com/sihaqcil-cp/sihaqcil-cp/blob/main/RESOURCES.md) · [《Hello 算法》学习用 fork](https://github.com/sihaqcil-cp/hello-algo) |
