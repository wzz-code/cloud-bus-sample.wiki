## Application Context ID必须是唯一的

Bus尝试消除处理两次事件，一次从原始 ApplicationEvent，一次从队列。为此，它检查发送应用程序ID，到当前的应用程序ID。如果一个服务的多个实例具有相同的 应用程序ID，则不会处理事件。在本地机器上运行，每个服务的应用程序ID将在包括不同的端口。Cloud Foundry提供了一个索引来区分。要确保应用程序ID是唯一的，请将 `spring.application.index` 设置为对于一个服务的每个实例都是唯一的。例如，在lattice中，在 `application.properties` （或bootstrap.properties，如果使用configserver）中设置 `spring.application.index=${INSTANCE_INDEX}` 。