## 跟踪总线事件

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