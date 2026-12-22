(语雀笔记地址：https://www.yuque.com/docs/share/866abad4-7106-45e7-afcd-245a733b073f?# 密码：mg9b)

------

# Spring

## Spring启示录

> `UserController.java`：控制器调用Service层的接口

```java
public class UserController {
    private UserService userService = new UserServiceImpl();

    public void login(){
        String username = "admin";
        String password = "123456";
        boolean success = userService.login(username, password);
        if (success) {
            // 登录成功
        } else {
            // 登录失败
        }
    }
}
```

> `UserServiceImpl.java`：Service层接口的实现类中，调用DAO层接口来操作数据库

```java
public class UserServiceImpl implements UserService {
    private UserDao userDao = new UserDaoImplForMySQL();

    public boolean login(String username, String password) {
        User user = userDao.selectByUsernameAndPassword(username, password);
        if (user != null) {
            return true;
        }
        return false;
    }
}
```

> `UserDaoImplForMySQL.java`：DAO层的实现类中，完成数据库的增删改查操作

```java
public class UserDaoImplForMySQL implements UserDao {
    public User selectByUsernameAndPassword(String username, String password) {
        // 连接MySQL数据库，根据用户名和密码查询用户信息
        return null;
    }
}
```

上方代码可以很明显的看出，上层是依赖下层的。`UserController`依赖`UserServiceImpl`，而`UserServiceImpl`依赖`UserDaoImplForMySQL`，这样就会导致：下层只要改动，上层必然会受牵连（也要改代码），所谓牵一发而动全身。如果此时需要链接Oracle数据库，那么`UserServiceImpl`中就需要`new`一个`UserDaoImplForOracle();`的DAO实现类。

这样一来就违背了**OCP开闭原则**。开闭原则是这样说的：在软件开发过程中应当对扩展开放，对修改关闭。也就是说，如果在进行功能扩展的时候，添加额外的类是没问题的，但因为功能扩展而修改之前运行正常的程序，这是忌讳的，不被允许的。因为一旦修改之前运行正常的程序，就会导致项目整体要进行全方位的重新测试。这是相当麻烦的过程。导致以上问题的主要原因是：代码和代码之间的耦合度太高了。

同时它还违背了**依赖倒置原则**(Dependence Inversion Principle)，简称DIP：高层模块不应该依赖低层模块，两者都应该依赖其抽象。该原则主要倡导**面向抽象编程，面向接口编程**。而不是面向具体编程，否则下层改动了，上层的代码也需要修改。按照这个原则开发可以大大降低程序的耦合度，耦合度低了，扩展力就强了，同时代码复用性也会增强。

你可能会说，上面的代码已经面向接口编程了呀，我们就是用接口来调的方法：

```java
userService.login(username, password);
```

但是还没有完全面向接口编程，我们还是在代码中自己`new`对象了：

```java
private UserService userService = new UserServiceImpl();
```

但是如果我们不`new`对象赋值的话，不就发生空指针异常了吗？所以我们现在的核心问题是：*谁来负责对象的创建，以及谁负责把创建好的对象赋值给变量（属性）*。即谁来维护对象与对象之间的关系。

如果将这两个问题解决了，那么我们的代码就能在做到高扩展、解耦合的同时，又符合OCP开闭原则。

很荣幸的通知你：Spring框架可以做到。

使用了Spring框架后，它帮助我们`new`对象，并且会将`new`出来的对象赋到属性上。换句话说，Spring框架可以帮助我们创建对象，并且可以帮助我们维护对象和对象之间的关系。Spring是所有Java对象的容器，是我们项目的大管家。

像这种把对象的创建、管理权交出去，称为**控制反转IoC**：

**控制反转**（Inversion of Control，缩写为IoC）是面向对象编程中的一种设计思想，可以用来降低代码之间的耦合度，符合依赖倒置原则。使用这种思想可以达到OCP原则、DIP原则。

控制反转的核心是：**将对象的创建权交出去，将对象和对象之间关系的管理权交出去，由第三方容器来负责创建与维护**。

控制反转是通过**依赖注入DI**（Dependency Injection）来实现的。通常，依赖注入的实现又包括两种方式：

- set方法注入

- 构造方法注入

**Spring框架就是一个实现了IoC思想的框架**。

> IoC可以认为是一种**全新的思想**，但是理论和时间成熟相对较晚，并没有包含在GoF23种设计模式中。

## Spring概述

#### Spring简介

- Spring是一个主流的、非侵入式的，JavaEE轻量级开源框架，它由“Spring之父”Rod Johnson创建。其目的是为了简化企业开发的复杂性而创建。从简单性、可测试性和松耦合的角度而言，任何Java应用都可以从Spring中受益。
- Spring是一个轻量级的**控制反转(IoC)**和**面向切面(AOP)**的容器框架。
- Spring最初的出现是为了解决EJB臃肿的设计，以及难以测试等问题。
- Spring为简化开发而生，让程序员只需关注核心业务的实现，尽可能的不再关注非业务逻辑代码（事务控制，安全日志等）。

#### Spring的狭义和广义

- 狭义上的Spring框架：特指我们现在要用的Spring Framework。
- 广义上的Spring是指：是指以 Spring 框架为核心的 Spring 技术栈。这些技术栈涵盖了从企业级应用到云计算等各个方面的内容。包括：Spring Data、Spring Batch、Spring Integration、Spring Security、Spring Mobile、Spring Boot、Spring for Android、Spring Cloud、..等技术框架的总称。

#### Spring特点

1. 轻量

   - 从大小与开销两方面而言Spring都是轻量的。完整的Spring框架可以在一个大小只有1MB多的JAR文件里发布。并且Spring所需的处理开销也是微不足道的。
   - Spring是非侵入式的：Spring应用中的对象不依赖于Spring的特定类。

2. **控制反转（IoC）**

   Spring通过一种称作控制反转（IoC）的技术促进了松耦合。当应用了IoC，一个对象依赖的其它对象会通过被动的方式传递进来，而不是这个对象自己创建或者查找依赖对象。你可以认为IoC与JNDI相反——不是对象从容器中查找依赖，而是容器在对象初始化时不等对象请求就主动将依赖传递给它。

3. **面向切面（AOP）**

   Spring提供了面向切面编程的丰富支持，允许通过分离应用的业务逻辑与系统级服务（例如审计（auditing）和事务（transaction）管理）进行内聚性的开发。应用对象只实现它们应该做的——完成业务逻辑——仅此而已。它们并不负责（甚至是意识）其它的系统级关注点，例如日志或事务支持。

4. 容器

   Spring包含并管理应用对象的配置和生命周期，在这个意义上它是一种容器，你可以配置你的每个JavaBean如何被创建——基于一个可配置原型（prototype），你的JavaBean可以创建一个单独的实例或者每次需要时都生成一个新的实例——以及它们是如何相互关联的。然而，Spring不应该被混同于传统的重量级的EJB容器，它们经常是庞大与笨重的，难以使用。

5. 框架

   Spring可以将简单的组件配置、组合成为复杂的应用。在Spring中，应用对象被声明式地组合，典型地是在一个XML文件里。Spring也提供了很多基础功能（事务管理、持久化框架集成等等），将应用逻辑的开发留给了你。

所有Spring的这些特征使你能够编写更干净、更可管理、并且更易于测试的代码。它们也为Spring中的各种模块提供了基础支持。

#### Spring中的8大模块

> 注意：Spring5之后是8个模块。在Spring5中新增了WebFlux模块。

![image-20240331152028992](./assets/image-20240331152028992.png)

以下这些模块我们可以根据需要有选择的使用：

- Spring Core（核心）：

  这是Spring框架**最基础的部分**，它**是任何Spring应用的核心**。**它提供了DI依赖注入，控制反转IoC，Bean配置装载的核心实现**。核心容器的主要组件是Beans、BeanFactory、BeanDefinitinos、ApplicationContext。

- Spring Context：

  如果说核心模块中的BeanFactory使Spring成为容器的话，那么上下文模块就是Spring成为框架的原因。
  这个模块扩展了BeanFactory，增加了对国际化（I18N）消息、事件传播、验证的支持。另外提供了许多企业服务，例如电子邮件、JNDI访问、EJB集成、远程以及时序调度（scheduling）服务。也包括了对模版框架（例如Velocity和FreeMarker）集成的支持。

  > 注意：**如果你只是想用Spring的IoC功能，仅需要引入`spring-context`这个jar包即可。将这个jar包添加到CLASSPATH当中。如果采用Maven只需要引入`spring-context`的依赖即可。**
  >
  > ```xml
  > <dependency>
  >     <groupId>org.springframework</groupId>
  >     <artifactId>spring-context</artifactId>
  >     <version>6.0.18</version>
  > </dependency>
  > ```

- Spring AOP：

  Spring在它的AOP模块中提供了对面向切面编程的丰富支持，Spring AOP 模块为基于 Spring 的应用程序中的对象提供了事务管理服务。通过使用 Spring AOP，不用依赖组件，就可以将声明性事务管理集成到应用程序中，可以自定义拦截器、切点、日志等操作。
  
- Spring DAO：

  提供了一个JDBC的抽象层和异常层次结构，消除了烦琐的JDBC编码和数据库厂商特有的错误代码解析，用于简化JDBC。
  
- Spring ORM：

  Spring提供了ORM模块。Spring并不试图实现它自己的ORM解决方案，而是为几种流行的ORM框架提供了集成方案，包括Hibernate、JDO和iBATIS SQL映射，这些都遵从 Spring 的通用事务和 DAO 异常层次结构。
  
- Spring Web MVC（Spring MVC）：

  Spring为构建Web应用提供了一个功能全面的MVC框架。虽然Spring可以很容易地与其它MVC框架集成，例如Struts，但Spring MVC框架使用IoC对控制逻辑和业务对象提供了完全的分离。
  
- Spring Web：

  Web 上下文模块建立在应用程序上下文模块之上，为基于 Web 的应用程序提供了上下文，提供了Spring和其它Web框架的集成，比如Struts、WebWork。还提供了一些面向服务支持，例如：实现文件上传的multipart请求。
  
- Spring WebFlux：

  Spring Framework 中包含的原始 Web 框架 Spring Web MVC 是专门为 Servlet API 和 Servlet 容器构建的。反应式堆栈 Web 框架 Spring WebFlux 是在 5.0 版的后期添加的。它是完全非阻塞的，支持反应式流(Reactive Stream)背压，并在Netty，Undertow和Servlet 3.1+容器等服务器上运行。

#### Spring框架中的jar包

| **JAR文件**            | **描述**                                                     |
| ---------------------- | ------------------------------------------------------------ |
| spring-aop             | 这个jar 文件包含在应用中使用Spring的AOP特性时所需的类        |
| spring-aspects         | 提供对AspectJ的支持，以便可以方便的将面向切面的功能集成进IDE中 |
| spring-beans           | 这个jar文件是所有应用都要用到的，它包含访问配置文件、创建和管理bean以及进行Inversion ofControl / Dependency Injection（IoC/DI）操作相关的所有类。如果应用只需基本的IoC/DI支持，引入spring-core.jar 及spring-beans.jar文件就可以了。 |
| spring-context         | 这个jar 文件为Spring核心提供了大量扩展。可以找到使用Spring ApplicationContext特性时所需的全部类，JDNI 所需的全部类，instrumentation组件以及校验Validation方面的相关类。 |
| spring-context-indexer | 虽然类路径扫描非常快，但是Spring内部存在大量的类，添加此依赖，可以通过在编译时创建候选对象的静态列表来提高大型应用程序的启动性能。 |
| spring-context-support | 用来提供Spring上下文的一些扩展模块,例如实现邮件服务、视图解析、缓存、定时任务调度等 |
| spring-core            | **Spring框架基本的核心工具类。Spring其它组件要都要使用到这个包里的类，是其它组件的基本核心**，当然你也可以在自己的应用系统中使用这些工具类。 |
| spring-expression      | Spring表达式语言。                                           |
| spring-instrument      | Spring3.0对服务器的代理接口。                                |
| spring-jcl             | Spring的日志模块。JCL，全称为"Jakarta Commons Logging"，也可称为"Apache Commons Logging"。 |
| spring-jdbc            | Spring对JDBC的支持。                                         |
| spring-jms             | 这个jar包提供了对JMS 1.0.2/1.1的支持类。JMS是Java消息服务。属于JavaEE规范之一。 |
| spring-messaging       | 为集成messaging api和消息协议提供支持                        |
| spring-orm             | Spring集成ORM框架的支持，比如集成hibernate，mybatis等。      |
| spring-oxm             | 为主流O/X Mapping组件提供了统一层抽象和封装，OXM是Object Xml Mapping。对象和XML之间的相互转换。 |
| spring-r2dbc           | Reactive Relational Database Connectivity (关系型数据库的响应式连接) 的缩写。这个jar文件是Spring对r2dbc的支持。 |
| spring-test            | 对Junit等测试框架的简单封装。                                |
| spring-tx              | 为JDBC、Hibernate、JDO、JPA、Beans等提供的一致的声明式和编程式事务管理支持。 |
| spring-web             | Spring集成MVC框架的支持，比如集成Struts等。                  |
| spring-webflux         | WebFlux是 Spring5 添加的新模块，用于 web 的开发，功能和 SpringMVC 类似的，Webflux 使用当前一种比较流程响应式编程出现的框架。 |
| spring-webmvc          | SpringMVC框架的类库                                          |
| spring-websocket-5.jar | Spring集成WebSocket框架时使用                                |

## 第一个Spring程序

#### 环境

- IntelliJ IDEA 2025.1.2
- JDK 21（**Spring6要求JDK最低版本是Java17**）
- Maven：3.9.10
- Spring：6.0.18（GA稳定版）
- JUnit：5.11.3

#### 开始第一个Spring入门程序

1. 创建一个基于Maven的Java工程：

   <img src="./assets/image-20261123223122299.png" alt="image-20261123223122299" style="zoom:50%;" />

2. `pom.xml`中引入Spring Context模块的jar包、以及junit5单元测试、lombok依赖：

   ```xml
   <?xml version="1.0" encoding="UTF-8"?>
   <project xmlns="http://maven.apache.org/POM/4.0.0"
            xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
            xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
       <modelVersion>4.0.0</modelVersion>
   
       <groupId>com.atguigu</groupId>
       <artifactId>spprj</artifactId>
       <version>1.0-SNAPSHOT</version>
       <packaging>jar</packaging>
   
       <properties>
           <maven.compiler.source>21</maven.compiler.source>
           <maven.compiler.target>21</maven.compiler.target>
           <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
       </properties>
   
       <dependencies>
           <!-- spring-context -->
           <dependency>
               <groupId>org.springframework</groupId>
               <artifactId>spring-context</artifactId>
               <version>6.2.19</version>
           </dependency>
           <!-- junit5 -->
           <dependency>
               <groupId>org.junit.jupiter</groupId>
               <artifactId>junit-jupiter</artifactId>
               <version>5.11.3</version>
               <scope>test</scope>
           </dependency>
           <!-- lombok -->
           <dependency>
               <groupId>org.projectlombok</groupId>
               <artifactId>lombok</artifactId>
               <version>1.18.30</version>
               <scope>provided</scope>
           </dependency>
       </dependencies>
   </project>
   ```

   > 当加入`spring-context`的依赖之后，会关联引入其他依赖：
   >
   > <img src="./assets/image-20261123234222933.png" alt="image-20261123234222933" style="zoom:50%;" />
   >
   > - `spring-aop`：面向切面编程
   > - `spring-beans`：IoC核心（所有Spring模块都要用到）
   > - `spring-core`：Spring的核心工具包（所有Spring模块都要用到）
   > - `spring-jcl`：Spring的日志包
   > - `spring-expression`：Spring表达式

3. 编写一个Bean类`User.java`，里面写个无参构造输出一句话，用来测试：

   ```java
   package com.atguigu.spring.bean;
   
   import lombok.AllArgsConstructor;
   import lombok.Builder;
   import lombok.Data;
   
   @Data // 自动生成 getter/setter/toString/equals/hashCode
   @AllArgsConstructor // 全参构造
   @Builder // 建造者模式
   public class User {
       private Long id;
       private String name;
   
       public User() {
           System.out.println("User's NoArgsConstructor executed!");
       }
   }
   ```

4. 类路径`resources`下新建Spring框架的核心配置文件（使用IDEA中提供的模板）：`beans.xml`。

   > 注意：文件名、路径都不是必须的。

   ```xml
   <?xml version="1.0" encoding="UTF-8"?>
   <beans xmlns="http://www.springframework.org/schema/beans"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd">
       <!-- id属性是spring容器中，每个对象的唯一标识；class属性指定该对象类型的全类名 -->
       <bean id="userBean" class="com.atguigu.spring.bean.User"/>
   </beans>
   ```

   `<bean>`标签的`id`是Spring框架（容器）中，每个对象的唯一标识。`class`属性指定该对象属于哪个Java类（全类名）。

5. 编写测试用例：`SpringTest.java`

   ```java
   package com.atguigu.spring;
   
   import org.junit.jupiter.api.Test;
   import org.springframework.context.ApplicationContext;
   import org.springframework.context.support.ClassPathXmlApplicationContext;
   
   public class SpringTest {
       @Test
       public void testFirst() {
           ApplicationContext context = new ClassPathXmlApplicationContext("beans.xml");
           Object userBean = context.getBean("userBean");
           System.out.println(userBean);
       }
   }
   ```

   > 代码说明：
   >
   > - 我们通过创建Spring上下文对象（一个`ApplicationContext`实例），就可以完成Spring容器的初始化。
   > - 创建`ApplicationContext`实例（Spring上下文）有多种方式。`ApplicationContext`接口的其中一个实现类就是`ClassPathXmlApplicationContext`，它采用类路径中的配置文件。由于我们当前的`beans.xml`在类路径下，因此通过`new`一个`ClassPathXmlApplicationContext`实例的方式。它的参数是可变长参数，可以传进去多个配置文件名。故Spring的配置文件可以有多个，且名称、路径随意。
   > - 在Spring容器初始化时，会解析Spring的配置文件（`beans.xml`），默认会将其中所有`<bean>`标签中配置的对象进行实例化，并放在Spring容器的应用上下文中进行管理。通过Spring上下文对象（`ApplicationContext`）的`getBean()`方法、传入对象的`id`（即`<bean>`标签中配置的`beanId`）进去，就可以获取到容器中的对象。

   运行结果：

   ```tex
   User's NoArgsConstructor executed!
   User(id=null, name=null)
   ```
   
   注意：我们虽然使用了lombok，但是不要与lombok提供给开发者的简洁方式创建对象的写法搞混。本质上Spring还是通过`new User()`的方式创建的User实例。

#### 关于第一个Spring程序的说明

- 在创建Spring上下文对象`ApplicationContext`去进行Spring容器的初始化时，Spring会去解析`beans.xml`文件，然后创建其中所有的`bean`对象放到Spring容器中。那么它底层是怎么创建对象的呢？

  答：默认是**通过反射机制调用的无参构造器来实例化对象的**。最终会将所有创建好的对象放在一个`Map<String, Object>`中。因此如果类没有无参构造的话会报错，所以必须要**保证Spring管理的类有无参构造器**，可以被Spring容器实例化出来。

- 被Spring管理的类必须是自定义的吗，别人写好的`jar`包中的类可以吗？

  答：可以。Spring配置文件中的JavaBean类可以是任意类，只要这个类不是抽象的，并且提供了无参数构造方法。

- `getBean()`方法返回的类型是`Object`，如果访问子类的特有属性和方法时，还需要手动向下转型，有其它办法可以解决这个问题吗？

  答：可以通过类型结合beanId来获取该实例对象。

  ```java
  User user = applicationContext.getBean("userBean", User.class);
  ```

  也可以只通过类型来获取：

  ```java
  User user = applicationContext.getBean(User.class);
  ```

  > 注意：只通过类型获取时，要确保该类型在容器中只能有一个。

- `ClassPathXmlApplicationContext`是从类路径中加载配置文件，如果配置文件没有在类路径当中，又应该如何加载配置文件呢？

  答：可以使用`FileSystemXmlApplicationContext`，它使用File协议的计算机本地绝对路径来获取。

  ```java
  ApplicationContext context = new FileSystemXmlApplicationContext("d:/spring6.xml");
  ```

  *这种方式很少用，了解即可*。

- `ApplicationContext`（应用上下文）接口的超级父接口是`BeanFactory`（Bean工厂），所有的JavaBean都存放在Bean工厂中。

#### Spring6启用Log4j2日志框架

我们在项目中引入一个日志框架，方便我们进行日志的查看。这里使用Log4j2。

1. 引入log4j2的依赖：

   ```xml
   <!-- log4j2 -->
   <dependency>
       <groupId>org.apache.logging.log4j</groupId>
       <artifactId>log4j-core</artifactId>
       <version>2.25.4</version>
   </dependency>
   <dependency>
       <groupId>org.apache.logging.log4j</groupId>
       <artifactId>log4j-slf4j2-impl</artifactId>
       <version>2.25.4</version>
   </dependency>
   ```

2. 在**类路径下**编写`log4j2.xml`配置文件：

   ```xml
   <?xml version="1.0" encoding="UTF-8"?>
   
   <configuration>
   
       <loggers>
           <!--
               level指定日志级别，从低到高的优先级：
                   ALL < TRACE < DEBUG < INFO < WARN < ERROR < FATAL < OFF
           -->
           <root level="DEBUG">
               <appender-ref ref="spring6log"/>
           </root>
       </loggers>
   
       <appenders>
           <!--输出日志信息到控制台-->
           <console name="spring6log" target="SYSTEM_OUT">
               <!--控制日志输出的格式-->
               <PatternLayout pattern="%d{yyyy-MM-dd HH:mm:ss SSS} [%t] %-3level %logger{1024} - %msg%n"/>
           </console>
       </appenders>
   
   </configuration>
   ```

   注意：文件名必须是log4j2.xml，且必须放到类路径下。

   此时日志已经启用了，重新运行我们的测试程序，控制台会有额外信息：

   ```tex
   2026-11-24 23:04:44 555 [main] DEBUG org.springframework.context.support.ClassPathXmlApplicationContext - Refreshing org.springframework.context.support.ClassPathXmlApplicationContext@b83a9be
   2026-11-24 23:04:44 655 [main] DEBUG org.springframework.beans.factory.xml.XmlBeanDefinitionReader - Loaded 1 bean definitions from class path resource [beans.xml]
   2026-11-24 23:04:44 674 [main] DEBUG org.springframework.beans.factory.support.DefaultListableBeanFactory - Creating shared instance of singleton bean 'userBean'
   User's NoArgsConstructor executed!
   User(id=null, name=null)
   ```

3. （可选）如果想在自己写的代码中记录日志，可以这样做：

   1. 获取类的日志记录器对象：

      ```java
      Logger logger = LoggerFactory.getLogger(MyXxxService.class);
      ```

   2. 根据不同级别输出日志：

      ```java
      logger.info("我是一条日志消息");
      logger.debug("我是一条调试消息");
      logger.error("我是一条错误消息");
      ```

      根据配置文件中的日志级别的不同，`logger`输出的信息也不同。

      之后，只要是`MyXxxService`这个类中`logger`对象的方法执行后，就会输出相关的日志信息。

## Spring对IoC的实现

我们之前介绍了IoC这种思想，它就是为了降低程序耦合度，提高程序扩展力，达到OCP原则，达到DIP原则。这种思想是如何实现的呢？就是靠：依赖注入DI（Dependency Injection）

#### 依赖注入

依赖指的是，对象和对象之间的引用关系。依赖注入是一种数据的传递、关联行为，通过注入来让对象之间产生依赖关系、关联关系。Java中常见的依赖注入有*set注入*和*构造注入*。

- ##### `set`注入（推荐）：

  set注入基于`set()`方法，底层通过反射机制调用属性对应的`setter`方法来给属性赋值。因此这种方式要求属性必须有对应的`setter`方法。
  
  代码：
  
  ```java
  public class UserService {
      private UserDao userDao;
      // 使用set方式注入必须提供set方法，反射机制要调用这个方法给上面的属性userDao赋值
      public void setUserDao(UserDao userDao) {
          this.userDao = userDao;
      }
  }
  ```
  
  ```xml
  <bean id="userDaoBean" class="com.itheima.dao.UserDao"/>
  <bean id="userServiceBean" class="com.itheima.service.UserService">
      <!-- 通过property标签，将userDao属性引用上userDaoBean对象 -->
      <property name="userDao" ref="userDaoBean"/>
      <!-- 或者 -->
      <property name="userDao">
          <ref bean="userDaoBean"/>
      </property>
  </bean>
  ```
  
  set注入需要在`<bean>`标签中使用`<property>`标签，通过标签的`name`指定属性名，通过`ref`指定要注入的JavaBean的`id`。
  
  `<property>`标签的`ref`属性也可以换成`<ref>`子标签，用`<ref>`标签的`bean`属性来指定要注入的JavaBean的`id`。
  
  注意：set注入是分为2步的，先创建该实例，然后再通过`setter`给属性赋值。
  
- ##### 构造注入：

  构造注入基于构造方法，底层通过调用类的构造器来给属性赋值。因此和set注入不同的是，构造注入在创建对象的同时就给属性赋了初始值。创建实例和赋值是一个动作，而set注入则是分开的。
  
  代码：
  
  ```java
  public class UserService {
      private UserDao userDao;
      // 使用构造注入必须提供对应的构造器，反射机制通过该构造器实例化该对象的同时，进行属性的赋值
      public UserService(UserDao userDao){
          this.userDao = userDao;
      }
  }
  ```
  
  ```xml
  <bean id="userDaoBean" class="com.itheima.dao.UserDao"/>
  <bean id="userServiceBean" class="com.itheima.service.UserService">
      <!-- 通过constructor-arg标签，将orderDaoBean对象的引用，传给构造器方法上第1个参数（下标index=0） -->
      <constructor-arg index="0" ref="orderDaoBean"/>
      <!-- 如果构造器有多个参数，就写多个constructor-arg标签 -->
      <!-- 也可以指定参数的名字 -->
      <!-- <constructor-arg name="userDao" ref="orderDaoBean"/> -->
      <!-- 甚至也可以不写下标和名字，让spring自动根据类型推断 -->
      <!-- <constructor-arg ref="orderDaoBean"/> -->
  </bean>
  ```
  
  构造注入需要在`<bean>`标签中使用`<constructor-arg>`标签，通过标签的`index`指定构造器的参数下标，通过`ref`指定要注入的JavaBean的`id`。
  
  也可以通过`<constructor-arg>`标签的`name`指定构造器的参数名来指定注入哪个参数中。
  
  或者`name`和`index`都不写，让Spring根据类型来自动推断，不过该类型的JavaBean必须在Spring容器中是唯一的。
  
  构造注入也可以用`<ref>`标签来代替`ref`属性。
  
  *Spring官方虽然推荐使用构造注入，但这种方式存在循环依赖问题*。

#### 常用的依赖注入方式

##### 内部Bean和外部Bean

上方set注入的例子中，`ref`是一个外部`<bean>`标签的`id`，这种就是注入了一个外部Bean。这是最常用的方式。

也可以注入内部Bean，通过在`<property>`标签中嵌套`<bean>`标签：

```xml
<bean id="userServiceBean" class="com.itheima.service.UserService">
    <property name="userDao">
        <!-- bean不能写id属性了 -->
        <bean class="com.itheima.dao.UserDao"/>
    </property>
</bean>
```

在Spring中，定义在 `<property>` 或 `<constructor-arg>` 标签内部的 `<bean>` 被称为**内部Bean（Inner Bean）**。

注意：内部的`<bean>`标签不能再写`id`属性了，因为它是一个内部Bean，不能被外部其他的对象再引用了。（虽然加了`id`不报错，但是没用）

##### 级联属性赋值（了解）

我们有一个`Student`类，类中有`Clazz`类型的属性`clazz`，`Clazz`类中有`String`类型的`name`属性。这种一个对象的属性关联了另一个对象的情况下，能不能通过`clazz`属性直接给里面的`name`赋值呢？

可以做到。我们不通过`clazzBean`，而是直接通过`studentBean`来给`name`赋值：

```xml
<bean id="studentBean" class="com.itheima.beans.Student">
    <!-- 要点1：以下两行配置的顺序不能颠倒 -->
    <property name="clazz" ref="clazzBean"/>
    <!-- 要点2：clazz属性必须有getter方法 -->
    <property name="clazz.name" value="高三一班"/>
</bean>
<bean id="clazzBean" class="com.itheima.beans.Clazz"/>
```

注意：

1. 必须先给`clazz`属性完成赋值，再通过`clazz.属性名`的方式给其中的级联属性完成赋值。即上方2个`<property>`标签的顺序不能颠倒。

2. 级联属性赋值时，要求`clazz`属性必须有`getter`方法、`name`属性必须要有`setter`方法。

   > 为什么级联属性赋值，这里的`clazz`属性必须有`getter`方法呢？
   >
   > 你想：级联属性赋值是通过`student`类中的`clazz`属性，来给`clazz`中的`name`属性赋值的。所以要想完成`clazz.name`的赋值，必须先获取到`clazz`，所以`clazz`一定要有`getter`方法。

##### 各种类型数据的注入

- 注入**简单类型**：我们之前在进行注入的时候，属性是赋值了一个对象。也可以直接通过`value`注入一个简单类型的字面量，而不是`ref`。如：

  ```xml
  <bean id="userBean" class="com.itheima.bean.User">
      <property name="age" value="10">
          <!-- 或者<value>23</value> -->
      </property>
  </bean>
  ```

  和`ref`类似，`value`也有标签和属性两种写法。

  Spring中可以识别的简单类型包括：

  - 基本数据类型以及他们对应的包装类
  - `String`或其他的`CharSequence`子类
  - `Number`及其子类
  - `Date`及其子类
  - `Enum`及其子类
  - `URI`
  - `URL`
  - `Temporal`及其子类
  - `Locale`
  - `Class`
  - 另外还包括以上类型对应的数组类型

  接下来，我们编写一个程序，把所有的简单类型全部测试一遍。

  编写一个类`A`：

  ```java
  package com.powernode.spring6.beans;
  
  import java.net.URI;
  import java.net.URL;
  import java.time.LocalDate;
  import java.util.Date;
  import java.util.Locale;
  
  public class A {
      private byte b;
      private short s;
      private int i;
      private long l;
      private float f;
      private double d;
      private boolean flag;
      private char c;
  
      private Byte b1;
      private Short s1;
      private Integer i1;
      private Long l1;
      private Float f1;
      private Double d1;
      private Boolean flag1;
      private Character c1;
  
      private String str;
  
      private Date date;
  
      private Season season;
  
      private URI uri;
  
      private URL url;
  
      private LocalDate localDate;
  
      private Locale locale;
  
      private Class clazz;
      
      // 生成setter方法
      // 生成toString方法
  }
  
  enum Season {
      SPRING, SUMMER, AUTUMN, WINTER
  }
  ```

  XML中配置Bean：

  ```xml
  <?xml version="1.0" encoding="UTF-8"?>
  <beans xmlns="http://www.springframework.org/schema/beans"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd">
  
      <bean id="a" class="com.powernode.spring6.beans.A">
          <property name="b" value="1"/>
          <property name="s" value="1"/>
          <property name="i" value="1"/>
          <property name="l" value="1"/>
          <property name="f" value="1"/>
          <property name="d" value="1"/>
          <property name="flag" value="false"/>
  
          <property name="c" value="a"/>
          <property name="b1" value="2"/>
          <property name="s1" value="2"/>
          <property name="i1" value="2"/>
          <property name="l1" value="2"/>
          <property name="f1" value="2"/>
          <property name="d1" value="2"/>
          <property name="flag1" value="true"/>
          <property name="c1" value="a"/>
  
          <property name="str" value="zhangsan"/>
          <!--注意：value后面的日期字符串格式不能随便写，必须是Date对象toString()方法执行的结果。-->
          <!--如果想使用其他格式的日期字符串，就需要进行特殊处理了。具体怎么处理，可以看后面的课程！！！！-->
          <property name="date" value="Fri Sep 30 15:26:38 CST 2022"/>
          <property name="season" value="WINTER"/>
          <property name="uri" value="/save.do"/>
          <!--spring6之后，会自动检查url是否有效，如果无效会报错。-->
          <property name="url" value="http://www.baidu.com"/>
          <property name="localDate" value="EPOCH"/>
          <!--java.util.Locale 主要在软件的本地化时使用。它本身没有什么功能，更多的是作为一个参数辅助其他方法完成输出的本地化。-->
          <property name="locale" value="CHINESE"/>
          <property name="clazz" value="java.lang.String"/>
      </bean>
  </beans>
  ```

  需要注意的是：

  - 上面的有些虽然是简单类型，比如`Date`，但如果把`Date`当做简单类型的话，`value`属性的值必须是一个合法格式的日期字符串，格式必须符合`Date`的`toString()`方法格式。显然这样写起来很麻烦。因此，如果我们将一个这样格式的日期字符串`"2010-10-11"`给`value`，Spring是无法直接赋值给`Date`类型的属性的。
  - 还有`URL`类型。Spring6之后，当注入的是`URL`类型，那么这个`url`字符串是会进行有效性检查的。如果是一个存在的`url`，那就没问题；如果不存在则直接报错。

  正因如此，有时简单类型我们也会用`ref`、将它当作复杂类型来进行注入。例如：给`User`对象的`birth`属性赋`Date`类型值。

  ```xml
  <bean id="userBean" class="com.itheima.bean.User">
      <property name="birth" ref="dateBean"/>
  </bean>
  
  <bean id="dateBean" class="java.util.Date">
      <constructor-arg index="0" value="123"/>
      <constructor-arg index="1" value="10"/>
      <constructor-arg index="2" value="11"/>
  </bean>
  ```

- **注入数组**：用`<array>`标签结合`<value>`或`<ref>`标签来注入一个数组值。

  ```xml
  <bean id="person" class="com.itheima.beans.Person">
      <property name="favariteFoods">
          <array>
              <value>鸡排</value>
              <!--非简单类型用ref标签即可-->
              <ref bean="goods1"/>
          </array>
      </property>
  </bean>
  ```

- **注入List集合**：用`<list>`标签结合`<value>`或`<ref>`标签来注入一个List集合。

  ```xml
  <bean id="peopleBean" class="com.itheima.beans.People">
      <property name="names">
          <list>
              <value>铁锤</value>
              <value>张三</value>
              <value>张三</value>
              <value>张三</value>
              <value>狼</value>
          </list>
      </property>
  </bean>
  ```

- **注入Set集合**：用`<set>`标签结合`<value>`或`<ref>`标签来注入一个Set集合。

  ```xml
  <bean id="peopleBean" class="com.itheima.beans.People">
      <property name="phones">
          <set>
              <!--非简单类型可以使用ref，简单类型使用value-->
              <value>110</value>
              <value>110</value>
              <value>120</value>
              <value>120</value>
              <value>119</value>
              <value>119</value>
          </set>
      </property>
  </bean>
  ```

- **注入Map集合**：用`<map>`标签结合`<entry>`标签来注入一个Map集合。用`<entry>`的`key`属性指定集合的K，`value`属性指定集合的V。如果K-V是引用类型的话，使用`key-ref`和`value-ref`属性。

  ```xml
  <bean id="peopleBean" class="com.itheima.beans.People">
      <property name="addrs">
          <map>
              <!--如果key不是简单类型，使用 key-ref 属性-->
              <!--如果value不是简单类型，使用 value-ref 属性-->
              <entry key="1" value="北京大兴区"/>
              <entry key="2" value="上海浦东区"/>
              <entry key="3" value="深圳宝安区"/>
          </map>
      </property>
  </bean>
  ```

- **注入Properties集合**：用`<props>`标签结合`<prop>`标签来注入一个Properties集合。

  ```xml
  <bean id="peopleBean" class="com.itheima.beans.People">
      <property name="properties">
          <props>
              <!-- Properties集合key和value都是简单类型 -->
              <prop key="driver">com.mysql.cj.jdbc.Driver</prop>
              <prop key="url">jdbc:mysql://localhost:3306/spring</prop>
              <prop key="username">root</prop>
              <prop key="password">123456</prop>
          </props>
      </property>
  </bean>
  ```

- **注入`null`和空串`""`**：空字符串使用`<value/>`标签或`value=""`；注入`null`值使用`<null/>`标签或不进行注入，此时引用类型默认就是`null`。

- **注入的值中包含特殊字符**：XML中有5个特殊字符，分别是【`<`、`>`、`'`、`"`、`&`】，如果这些特殊符号直接出现在注入的字符串当中,它们在XML文件中会被当做XML语法的一部分进行解析，导致语法错误。解决方法有2种：

  - 将特殊符号放到`<![CDATA[这里]]>` 当中，放在CDATA区中的数据不会被XML文件解析器解析。
  
    ```xml
    <bean id="mathBean" class="com.itheima.beans.Math">
        <property name="result">
            <!--只能使用value标签-->
            <value><![CDATA[2 < 3]]></value>
        </property>
    </bean>
    ```
  
    注意：这种方式不能使用`value`属性只能用`<value>`标签。
  
  - 使用XML的实体符号代替。例如`>`用`&gt;`来代替。该方式这里不再赘述，可以参考HTML的语法。

##### Spring中的命名空间

- **p命名空间注入**：这种方式是为了简化配置，少写代码。底层**基于setter注入**，p是`<property>`，所以必须提供`setter`方法。

  使用前需要在XML头部开启p命名空间`xmlns:p="http://www.springframework.org/schema/p"`

  ```xml
  <?xml version="1.0" encoding="UTF-8"?>
  <beans xmlns="http://www.springframework.org/schema/beans"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:p="http://www.springframework.org/schema/p"
         xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd">
      <!-- 如果是非简单类型注入，后面加-ref -->
      <bean id="peopleBean" class="com.itheima.beans.People" p:name="zs" p:age="14" p:family-ref="familyBean"/>
  </beans>
  ```

  这样就可以直接在标签中通过属性（`p:属性名="值"`）的方式来完成注入了。

  注意：简单类型使用`p:属性名`，复杂类型使用`p:属性名-ref`。

- **c命名空间注入**：类似p命名空间注入，底层**基于构造注入**，c是`<constructor>`，所以必须提供有参构造器。

  使用前需要在XML头部开启c命名空间`xmlns:c="http://www.springframework.org/schema/c`

  ```xml
  <?xml version="1.0" encoding="UTF-8"?>
  <beans xmlns="http://www.springframework.org/schema/beans"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:c="http://www.springframework.org/schema/c"
         xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd">
      <bean id="peopleBean" class="com.itheima.beans.People" c:_0="zs" c:age="20" c:_2-ref="familyBean"/>
  </beans>
  ```

  这样就可以直接在标签中通过属性（`c:_下标="值"`或`c:参数名="值"`）的方式来完成注入了。同样：复杂类型后跟`-ref`。

- **util命名空间**：目的是让**配置复用**。本质是一个集合对象，可以是`map/list/set/properties`。用到这个集合的地方通过`ref`指向该对象的`id`即可。

  使用前需要在XML头部开启util命名空间`xmlns:util="http://www.springframework.org/schema/util"`，并且`xsi:schemaLocation`中追加`http://www.springframework.org/schema/util https://www.springframework.org/schema/util/spring-util.xsd`约束地址。

  ```xml
  <?xml version="1.0" encoding="UTF-8"?>
  <beans xmlns="http://www.springframework.org/schema/beans"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xmlns:util="http://www.springframework.org/schema/util"
         xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
                             http://www.springframework.org/schema/util http://www.springframework.org/schema/util/spring-util.xsd">
      <!-- 其实就相当于是一个集合对象，可以是map/list/set/properties -->
      <util:properties id="prop">
          <prop key="driver">com.mysql.cj.jdbc.Driver</prop>
          <prop key="url">jdbc:mysql://localhost:3306/test</prop>
          <prop key="username">root</prop>
          <prop key="password">123456</prop>
      </util:properties>
  
      <bean id="dataSource1" class="com.itheima.beans.MyDataSource1">
          <property name="properties" ref="prop"/>
      </bean>
  
      <bean id="dataSource2" class="com.itheima.beans.MyDataSource2">
          <property name="properties" ref="prop"/>
      </bean>
  </beans>
  ```

##### 自动装配

Spring还可以完成自动注入，称为**自动装配**。

它可以根据**名字**进行自动装配，也可以根据**类型**进行自动装配。**这两种自动装配都基于set注入**。

- *根据名字自动装配*：`<bean>`标签中添加`autowire="byName"`属性，表示通过名字自动装配。要求：**被注入的Bean的`id`需要和属性名保持一致**。
- *根据类型自动装配*：`<bean>`标签中加`autowire="byType"`属性，表示通过类型自动装配。此时如果Spring容器内有两个类型一样的Bean会报错，所以这种方式**要求被注入的对象类型是唯一的**。

开启了自动注入之后，Spring会根据目标对象的属性名或类型，在容器中找到对应的Bean，自动注入到目标对象的属性上。

##### Spring中引入`.properties`属性配置文件

在Spring配置文件中引入**context命名空间**，然后通过`<context:property-placeholder>`的`location`属性指定文件的路径即可。这样就可以在文件的其他位置，通过`${}`来取配置文件中的数据了。

> 注解方式引入：`@PropertySource("classpath:jdbc.properties")`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:context="http://www.springframework.org/schema/context"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
                           http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context.xsd">

    <context:property-placeholder location="classpath:jdbc.properties"/>

    <bean id="dataSource" class="com.itheima.beans.MyDataSource">
        <property name="driver" value="${driver}"/>
        <property name="url" value="${url}"/>
        <property name="username" value="${username}"/>
        <property name="password" value="${password}"/>
    </bean>
</beans>
```

注意：`${key}`默认会先去找操作系统中的环境变量，所以如果你的配置文件中的`key`和系统的环境变量的`key`冲突了就比较尴尬了。因此通常属性配置文件中的`key`会加前缀：`jdbc.url=xxx`

> 小技巧：
>
> 如果需要使用某某命名空间，可以参考XML头部的`xmlns="http://www.springframework.org/schema/beans"`，然后将结尾的`beans`改成该命名空间的名称，并在`xmlns`后加上`:命名空间名称`即可。
> 如果还要用到该命名空间内部的标签的话，还要再给`xsi:schemaLocation`中追加命名空间标签的相关的约束`http://www.springframework.org/schema/名字 http://www.springframework.org/schema/名字/spring-名字.xsd`，多个约束中间以空格分开。

## Bean的作用域

`<bean>`标签中可以写一个`scope`属性，它的值可以是：

- **singleton**：默认情况下，Spring的IoC容器创建的Bean对象是单例的，只有一份。因为`<bean>`标签的`scope`属性的默认值是`singleton`单例的。而且**Bean对象的创建是在初始化Spring上下文对象（`ApplicationContext`）的时候**就完成的。如果不希望某个Bean在容器启动时就创建，可以给`<bean>`标签设置属性：`lazy-init="true"`，`getBean()`调用时才创建。不过一般不建议设置懒加载。
- **prototype**：如果想让Spring的Bean对象以多实例的形式存在，可以在`<bean>`标签中设置`scope="prototype"`属性。这样Spring容器只会在每次执行`getBean()`方法的时候，才会将该Bean对象创建出来。调用几次则创建几次。

`scope`属性的其他值（了解）：

- `singleton`：默认的，单例。

- `prototype`：原型。每调用一次`getBean()`方法、或每次注入到其他位置，都会创建一个新的Bean对象。

- `request`：一个请求对应一个Bean。（仅限于Web应用）

- `websocket`：一个Websocket生命周期对应一个Bean。（仅限于在Web应用）

- `session`：一个会话对应一个Bean。（仅限于在Web应用）

- `global session`：Portlet应用中专用的。如果在Servlet的WEB应用中使用`global session`的话，和`session`一个效果。（仅限于在WEB应用）

  Portlet和Servlet都是规范。Servlet运行在Servlet容器中，例如Tomcat；而Portlet运行在Portlet容器中。

- `application`：一个Web应用对应一个Bean。（仅限于在Web应用）

- **自定义scope**

接下来我们自定义一个`scope`，线程级别的`scope`。同一个线程中，获取的Bean都是同一个实例，跨线程则是不同的实例：

1. 自定义Scope类、实现Scope接口。这里我们用Spring框架中写好的、线程范围的Scope类（`org.springframework.context.support.SimpleThreadScope`），不再自己写代码实现了。

2. 将自定义的Scope类注册到Spring容器中：

   ```xml
   <bean class="org.springframework.beans.factory.config.CustomScopeConfigurer">
       <property name="scopes">
           <map>
               <entry key="myScope">
                   <!-- 这里是内部Bean的写法，因为这个Bean不再被其他地方使用了 -->
                   <bean class="org.springframework.context.support.SimpleThreadScope"/>
               </entry>
           </map>
       </property>
   </bean>
   ```

   注意：`key`不要和上方已有的值重复。

这样`scope`属性的值就可以写`myScope`了。此时`getBean()`在同一个线程中，获取的是同一个实例。

从默认值`singleton`就可以看出来，其实单例的对象才适合交给Spring容器去管理。而一般的JavaBean对象，我们通常是不会放在Spring容器中的。

那么那种对象才适合作为单例对象交给Spring容器去管理呢？

无状态的对象。也就是说：要么该类中没有属性，要么类中的属性不会被改。这就是**无状态对象**。例如：`controller`、`service`、`dao`层的类，它们都是接口，里面没有任何属性，他们就是无状态对象，通常会放在Spring容器中去管理。

而JavaBean类中有很多属性，`utils`工具类中也会有属性，因此它们不是无状态对象，不建议交给Spring容器去管理。

------

