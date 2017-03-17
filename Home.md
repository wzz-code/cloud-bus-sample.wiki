欢迎来到 cloud-bus-sample wiki!

本示例是通过阅读Spring官网上的 [Spring Cloud Bus](http://cloud.spring.io/spring-cloud-bus/) 版本为 [1.3.0 M1](http://cloud.spring.io/spring-cloud-static/spring-cloud-bus/1.3.0.M1/) 的指南而创建的示例

## Spring Cloud Bus

Spring Cloud Bus使用轻量级消息代理连接分布式系统的节点。这可以用于广播状态改变（例如配置改变）或其他管理指令。一个关键的想法是，总线就像Spring Boot应用程序的分布式执行器，但它也可以用作应用程序之间的通信通道。目前唯一的实现是使用AMQP代理作为传输，但是相同的基本功能集（以及一些更多取决于传输在其他传输的路线图上）。

> 注意，Spring Cloud是根据非限制性Apache2.0许可证发布的。如果你想贡献文档的这一部分，或者如果你发现错误，请在github的项目中找到源代码和问题跟踪器。
