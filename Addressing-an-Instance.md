## 地址寻址

在HTTP端点接受 “destination” 参数，例如， “/bus/refresh?destination=customers:9000”，其中目标是 `ApplicationContext ID` 。 如果ID由总线上的实例拥有，那么它将处理消息，所有其他实例将忽略它。Spring Boot 在默认情况下将 `ContextIdApplicationContextInitializer` 中的ID设置为 `spring.application.name`，active profiles 和 `server.port` 。