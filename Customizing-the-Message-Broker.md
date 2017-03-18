## 自定义消息代理

Spring Cloud Bus 使用 (Spring Cloud Steam)[https://cloud.spring.io/spring-cloud-stream/] 来广播消息， 以便获得消息流，您只需要在classpath中包含您选择的binder实现。方便快速启用 Bus 的 AMQP（RabbitMQ）和Kafka（spring-cloud-starter-bus-[amqp,kafaka]）。一般来说，Spring Cloud Steam依赖于Spring Boot自动配置约定来配置中间件，所以例如可以使用 `spring.rabbitmq.*` 配置属性更改AMQP代理地址。Spring Cloud Bus在 `spring.cloud.bus.*` 中有一些本地配置属性（例如， `spring.cloud.bus.destination` 是使用外部中间件的主题名称）。通常默认值就足够了。

要详细了解如何自定义消息代理设置，请参阅Spring Cloud Stream文档。