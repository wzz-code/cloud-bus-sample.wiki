在项目中开始使用spring-cloud-bus的推荐方法是使用依赖关系管理系统 - 下面的代码段可以复制并粘贴到您的构建中。需要帮忙？请参阅我们使用 [Maven](https://spring.io/guides/gs/maven/) 和 [Gradle](https://spring.io/guides/gs/gradle/) 构建的入门指南。

### Maven
```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-bus-parent</artifactId>
            <version>1.3.0.M1</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
<dependencies>
    <dependency>
        <groupId>org.springframework.cloud</groupId>
        <artifactId>spring-cloud-starter-bus-amqp</artifactId>
    </dependency>
</dependencies><repositories>
    <repository>
        <id>spring-milestones</id>
        <name>Spring Milestones</name>
        <url>https://repo.spring.io/libs-milestone</url>
        <snapshots>
            <enabled>false</enabled>
        </snapshots>
    </repository>
</repositories>
```

### Gradle

```groovy
buildscript {
    dependencies {
        classpath "io.spring.gradle:dependency-management-plugin:0.5.2.RELEASE"
    }
}

apply plugin: "io.spring.dependency-management"

dependencyManagement {
     imports {
          mavenBom 'org.springframework.cloud:spring-cloud-bus:1.3.0.M1'
     }
}

dependencies {
    compile 'org.springframework.cloud:spring-cloud-starter-bus-amqp'
}repositories {
    maven {
        url 'https://repo.spring.io/libs-milestone'
    }
}
```
只要Spring Cloud Bus AMQP和RabbitMQ在classpath上，任何Spring Boot应用程序将尝试连接  `localhost：5672` （ `spring.rabbitmq.addresses` 的默认值）上的RabbitMQ服务器：

```java
@Configuration
@EnableAutoConfiguration
@RestController
public class Application {

  @RequestMapping("/")
  public String home() {
    return "Hello World";
  }

  public static void main(String[] args) {
    SpringApplication.run(Application.class, args);
  }

}
```


---

Spring Cloud Bus 通过添加Spring Boot自动配置进行工作，如果它在classpath上检测到自己。所有你需要做的启用总线是添加 `spring-cloud-start-bus-amqp` 或 `spring-cloud-starter-bus-kafka` 到你的依赖管理，Spring Cloud负责其余部分。确保代理（RabbitMQ或kafka）可用和配置：在localhost上运行，你可以不用任何配置，但是如果你正在远程运行，使用Spring Cloud连接器或Spring Boot约定来定义代理凭据。

#### application.yml
```yml
spring:
  rabbitmq:
    host: mybroker.com
    port: 5672
    username: user
    password: secret
```

bug 当前支持向特定服务的所有节点侦听或所有节点发送消息（由Eureka定义）。将来可以添加更多的选择器准则（即，仅数据中心Y中的服务X节点等等。）。在 `/bus/*` actuator 命名空间下还有一些http节点。 目前有两个实现。第一个， `/bus/env`，发送键/值对来更新每个节点的Spring环境。第二个，`/bus/refresh`，将重新加载每个应用程序的配置，就好像他们都在他们的 `/refresh` 端点上 ping。

> Bus starters包括Rabbit和kafka，因为这两个是最常见的实现，但是Spring Cloud Stream非常灵活，并且binder将与 `spring-cloud-bus` 结合使用。

### 使用docker运行RabbitMQ

```
docker run -d -e RABBITMQ_NODENAME=rabbit --name rabbit -p 15672:15672 -p 5672:5672 rabbitmq:3-management  
```

打开浏览器并访问：`http://hostname:15672/` ，并使用默认用户guest登录，密码也为guest。可以看到管理页面

#### application.yml
```yml
spring:
  rabbitmq:
    host: hostname
    port: 5672
    username: guest
    password: guest
```

运行应用程序 main 方法，可正确连接到rabbitmq
