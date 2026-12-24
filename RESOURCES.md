# 三个可以动手的小练习

## 1 · 用户点击退出后，会话发生了什么？

画出自己项目从登录、访问受保护接口到退出的三个请求。记录每一步由浏览器保存的信息、由服务端检查的状态，以及退出后的预期结果。用本地测试账户核对结果，笔记里只记录状态变化。

参考：[OWASP 会话管理指南](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) · [源仓库](https://github.com/OWASP/CheatSheetSeries)

## 2 · 给一个 FastAPI 接口写回归测试

用 TestClient 访问本地项目的一个受保护接口。准备匿名请求和已登录请求各一条，在测试中分别断言项目约定的状态码与响应内容。如果未登录会跳转到登录页，把自动跟随跳转关掉，单独断言跳转目标。

参考：[FastAPI 接口测试教程](https://fastapi.tiangolo.com/tutorial/testing/) · [源仓库](https://github.com/fastapi/fastapi)

## 3 · 循环队列的下标什么时候回到零？

准备长度为 5 的数组，约定 front 指向队首、rear 指向下一次写入的位置，并空出一个槽位。依次入队 A、B、C、D，出队两次，再入队 E、F。先手算每一步的下标，再用 C 或 Java 验证。

自查：初始两个下标都为 0。最后 front 为 2，rear 为 1，依次出队应得到 C、D、E、F。

参考：[《Hello 算法》队列](https://www.hello-algo.com/chapter_stack_and_queue/queue/) · [源仓库](https://github.com/krahets/hello-algo)
