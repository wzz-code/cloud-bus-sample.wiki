### 地址寻址

在HTTP端点接受 “destination” 参数，例如， “/bus/refresh?destination=customers:9000”，其中目标是 `ApplicationContext ID` 。 如果ID由总线上的实例拥有，那么它将处理消息，所有其他实例将忽略它。Spring Boot 在默认情况下将 `ContextIdApplicationContextInitializer` 中的ID设置为 `spring.application.name`，active profiles 和 `server.port` 。

#

### 寻址服务的所有实例

“destination” 参数在Spring PathMatcher中使用（路径分隔符作为冒号：），以确定实例是否将处理消息。使用上面的示例，“/bus/refresh?destination=customers:**” 将定向 “customers” 服务的所有实例，而不管 profiles 和 ports 设置为 ApplicatoinContext ID。

#

### Application Context ID必须是唯一的

Bus尝试消除处理两次事件，一次从原始 ApplicationEvent，一次从队列。为此，它检查发送应用程序ID，到当前的应用程序ID。如果一个服务的多个实例具有相同的 应用程序ID，则不会处理事件。在本地机器上运行，每个服务的应用程序ID将在包括不同的端口。Cloud Foundry提供了一个索引来区分。要确保应用程序ID是唯一的，请将 `spring.application.index` 设置为对于一个服务的每个实例都是唯一的。例如，在lattice中，在 `application.properties` （或bootstrap.properties，如果使用configserver）中设置 `spring.application.index=${INSTANCE_INDEX}` 。

#

### 自定义消息代理

Spring Cloud Bus 使用 [Spring Cloud Steam](https://cloud.spring.io/spring-cloud-stream/) 来广播消息， 以便获得消息流，您只需要在classpath中包含您选择的绑定实现。方便快速启用 Bus 的 AMQP（RabbitMQ）和Kafka（spring-cloud-starter-bus-[amqp,kafaka]）。一般来说，Spring Cloud Steam依赖于Spring Boot自动配置约定来配置中间件，所以例如可以使用 `spring.rabbitmq.*` 配置属性更改AMQP代理地址。Spring Cloud Bus在 `spring.cloud.bus.*` 中有一些本地配置属性（例如， `spring.cloud.bus.destination` 是使用外部中间件的主题名称）。通常默认值就足够了。

要详细了解如何自定义消息代理设置，请参阅Spring Cloud Stream文档。

#

### 跟踪总线事件

总线事件（RemoteApplicationEvent的子类）可以通过设置 `spring.cloud.bus.trace.enabled=true` 来跟踪。如果你这样做，那么Spring Boot `TraceRepository` 如果存在 将显示每个服务实例发送的每个事件和所有的ack。示例（来自 /trace 结点）。 

```json
{
  "timestamp": "2015-11-26T10:24:44.411+0000",
  "info": {
    "signal": "spring.cloud.bus.ack",
    "type": "RefreshRemoteApplicationEvent",
    "id": "c4d374b7-58ea-4928-a312-31984def293b",
    "origin": "stores:8081",
    "destination": "*:**"
  }
  },
  {
  "timestamp": "2015-11-26T10:24:41.864+0000",
  "info": {
    "signal": "spring.cloud.bus.sent",
    "type": "RefreshRemoteApplicationEvent",
    "id": "c4d374b7-58ea-4928-a312-31984def293b",
    "origin": "customers:9000",
    "destination": "*:**"
  }
  },
  {
  "timestamp": "2015-11-26T10:24:41.862+0000",
  "info": {
    "signal": "spring.cloud.bus.ack",
    "type": "RefreshRemoteApplicationEvent",
    "id": "c4d374b7-58ea-4928-a312-31984def293b",
    "origin": "customers:9000",
    "destination": "*:**"
  }
}
```

此跟踪显示 `RefreshRemoteApplicationEvent` 发送来自 `customers:9000` ， 广播到所有服务，并且它被 `customers:9000` 和 `stores:8081` 接收(回答)。

要自己处理ack信号，您可以为 `AckRemoteApplicationEvent` 和 `SentApplicationEvent` 类型添加一个 `@EventListener` 到您的应用程序（并启用跟踪）。或者你可以进入 `TraceRepository` 并从那里挖掘数据。

> 注意，任何总线应用可以跟踪ack，但有时在中央服务中执行此操作可能会对数据执行更复杂的查询，这将非常有用。或将其转发到专门的跟踪服务。

#

### 广播您自己的事件

总线可以携带任何类型的 `RemoteApplicationEvent` 事件，但默认传输是JSON，解析器使用前需要知道哪些类型。要注册一个新类型，它需要在 `org.springframework.cloud.bus.event的子包中。

要自定义事件名称，您可以在自定义类上使用 `@JsonTypeName` 或 依赖于使用类的简单名称的默认策略。注意，生产者和消费者都需要访问类定义。

#### 自定义事件

如果你不能或不想为你的自定义事件使用 `org.springframework.cloud.bus.event` 的子包。您必须使用 `@RemoteApplicationEventScan` 指定要扫描 `RemoteApplicationEvent` 类型的事件的包。使用 `@RemoteApplicationEventScan` 指定的包含子包

例如，如果您有一个名为 `FooEvent` 的自定义事件：

```java
package com.acme;

public class FooEvent extends RemoteApplicationEvent {
    ...
}
```

您可以通过以下方式向解析器注册此事件：

```java
package com.acme;

@Configuration
@RemoteApplicationEventScan
public class BusConfiguration {
    ...
}
```

不指定值，将注册使用 `@RemoteApplicationEventScan` 的类包。 在本例中， `com.acme` 将使用 `BusConfiguration` 的包进行注册。

您还可以使用 `@RemoteApplicationEventScan` 上的值， `basePackages` 或 `basePackageClasses` 属性显式指定要扫描的包。例如：

```java
package com.acme;

@Configuration
//@RemoteApplicationEventScan({"com.acme", "foo.bar"})
//@RemoteApplicationEventScan(basePackages = {"com.acme", "foo.bar", "fizz.buzz"})
@RemoteApplicationEventScan(basePackageClasses = BusConfiguration.class)
public class BusConfiguration {
    ...
}
```

上面的 `@RemoteApplicationEventScan` 的所有示例都是等效的，因为 `com.acme` 包将通过在 `@RemoteApplicationEventScan` 上显式指定包来注册。注意，您可以指定要扫描的多个基本软件包。