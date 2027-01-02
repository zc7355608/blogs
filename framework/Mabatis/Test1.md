(语雀笔记地址：https://www.yuque.com/dujubin/ltckqu/pozck9?# 密码：rs4n)

------

# Mybatis

## Mybaits概述

Java中的常用的框架：SSM三大框架：Spring+SpringMVC+MyBatis，SpringBoot、SpringCloud等。

框架其实就是对通用代码的封装，是别人提前写好了一堆接口和类，我们可以在做项目的时候直接引入这些接口和类（引入框架），基于这些现有的接口和类进行开发，可以大大提高效率。

框架一般都是以jar包的形式存在的，因为这些东西其实就是别人写好的一堆Java代码。

#### JavaWeb项目中的三层架构

三层架构：表现层、服务层、持久层；MyBatis其实就是将持久层（JDBC代码）进行了通用的封装而已。

![image-20240327202908848](./assets/image-20240327202908848.png)

> Java中的SSM三大框架：Spring、Spring MVC、MyBatis
>
> - Spring：项目大管家，负责整个项目所有对象的创建以及维护对象和对象之间的关系
> - Spring MVC：将MVC模式体现的淋漓尽致，在这个基础上开发的WEB项目一定是用了MVC架构模式的，Spring MVC框架已经把MVC架构给你搭建出来了
> - MyBatis：DAO层框架，JBBC代码封装（MyBatis/Spring Data/Hibernate）

为什么需要MyBatis呢？因为jdbc有不足的地方：

1. sql语句写死到java代码中了，改SQL的话就要改Java代码，不灵活，违背开闭原则OCP。
2. 如果表字段很多，用set给?传值且将数据封装到JavaBean中都是非常繁琐的，需要写大量的、重复的代码，代码不美观很冗余。
3. 将结果集封装成Java对象是繁琐的。

这些能不能自动化？？？可以，通过MyBatis可以做到。

#### 关于MyBatis

MyBatis SQL Mapper Framework for Java（MyBatis SQL映射框架for Java），之前叫ibatis，它相较于jdbc的优点：

- 支持定制化 SQL、存储过程、基本映射以及高级映射
- 避免了几乎所有的 JDBC 代码中手动设置参数以及获取结果集
- 支持XML开发，也支持注解式开发
- 将接口和 Java 的 POJOs(Plain Ordinary Java Object，简单普通的Java对象)映射成数据库中的记录
- 体积小好学：两个jar包，两个XML配置文件
- 完全做到sql解耦合
- 提供了基本映射标签
- 提供了高级映射标签
- 提供了XML标签，支持动态SQL的编写

#### ORM（对象关系映射）

O（Object）：JVM中的Java对象
R（Relational）：关系型数据库
M（Mapping）：将JVM中的Java对象映射到数据库表中的一行记录，或是将数据库表中一行记录映射成JVM中的一个Java对象

* MyBatis框架就是一个ORM框架，它可以做什么？它可以：Java对象 <----> 数据库表中的一条记录
* MyBatis是一个半自动化的ORM，因为MyBatis中的SQL语句需要程序员自己来写
* Hibernate是一个全自动化的ORM。使用Hibernate框架的时候，不需要程序员手动编写SQL，可以通过调方法自动生成，它是全自动化的ORM框架（现在很少用了）

目前市场上的ORM框架有（按照使用比例）：Mybatis、MybatisPlus、Spring Data JPA、Hibernate...，大部分都是Mybatis，所以我们用它。

![image-20240327203832869](./assets/image-20240327203832869.png)

![img](./assets/1684939722514-6ca1140d-16fd-4895-9f1e-8aa7c8d38270.png)

#### 开始之前，要具备的环境

##### 工具：

> 开发工具：IDEA2025.1.2
> Navicat Premium：16
> mysql：8.4
> jdk：21

##### 依赖包：

> MyBatis：3.6.0
> mysql驱动：9.7.0
> junit：5.11.3

##### 准备数据库表：(使用navicat for mysql工具建表)

> 汽车表t_car，字段包括：
> id：主键（自增）【int】
> car_num：汽车编号【varchar(255)】
> brand：品牌【varchar(255)】
> guide_price：厂家指导价【decimal类型，专门为财务数据准备的类型】
> produce_time：生产时间【char(10)，年月日即可，'2022-10-11'】
> car_type：汽车类型（燃油车、电车、氢能源）【varchar(255)】
>
> ![image-20240327204827203](./assets/image-20240327204827203.png)
>
> 建表语句：（MySQL 8.4）
>
> ```sql
> CREATE TABLE t_car (
>      id INT NOT NULL AUTO_INCREMENT COMMENT '主键',
>      car_num VARCHAR(255) COMMENT '汽车编号',
>      brand VARCHAR(255) COMMENT '品牌',
>      guide_price DECIMAL(10, 2) COMMENT '厂家指导价',
>      produce_time CHAR(10) COMMENT '生产时间，格式：YYYY-MM-DD',
>      car_type VARCHAR(255) COMMENT '汽车类型（燃油车、电车、氢能源）',
>      PRIMARY KEY (id)
> ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci COMMENT='汽车表';
> ```

##### 使用navicat for mysql工具向t_car表中插入两条数据，如下：

![image-20240327205028202](./assets/image-20240327205028202.png)

## 开始第一个MyBatis程序

> 准备工作：

1. 首先打开IDEA新建一个普通的Java工程（使用Maven）

   <img src="./assets/image-20261109231206094.png" alt="image-20261109231206094" style="zoom: 50%;" />

2. `pom.xml`中设置打包方式为`jar`（因为封装的是JDBC），引入Mybatis、MySQL驱动、Junit5这3个依赖：

   ```xml
   <?xml version="1.0" encoding="UTF-8"?>
   <project xmlns="http://maven.apache.org/POM/4.0.0"
            xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
            xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
       <modelVersion>4.0.0</modelVersion>
   
       <groupId>org.example</groupId>
       <artifactId>mb</artifactId>
       <version>1.0-SNAPSHOT</version>
       <!-- 打包方式为jar包（不写默认也是jar包） -->
       <packaging>jar</packaging>
   
       <properties>
           <maven.compiler.source>21</maven.compiler.source>
           <maven.compiler.target>21</maven.compiler.target>
           <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
           <!-- 定义 JUnit 5 版本 -->
           <junit.jupiter.version>5.11.3</junit.jupiter.version>
       </properties>
   
       <dependencies>
           <!-- mybatis依赖 -->
           <dependency>
               <groupId>org.mybatis</groupId>
               <artifactId>mybatis</artifactId>
               <version>3.6.0</version>
           </dependency>
           <!-- mysql驱动 -->
           <dependency>
               <groupId>com.mysql</groupId>
               <artifactId>mysql-connector-j</artifactId>
               <version>9.7.0</version>
           </dependency>
           <!-- 引入 JUnit 5 核心依赖 (包含了 API, Engine, 参数化测试等) -->
           <dependency>
               <groupId>org.junit.jupiter</groupId>
               <artifactId>junit-jupiter</artifactId>
               <version>${junit.jupiter.version}</version>
               <scope>test</scope>
           </dependency>
       </dependencies>
   </project>
   ```

> 开始第一个Mybatis程序：

1. ##### 在resources目录下创建一个Mybatis的核心配置文件：mybatis-config.xml，内容如下：（也可以去Mybatis官网拷贝）

   > 框架一般都有核心配置文件；Mybatis的核心配置文件用于配置连接数据库的数据库、帐号、密码等公共信息。文件名和存放位置都不是必须的，不过一般都是`mybatis-config.xml`在类路径下，1个就够了，这是规范。

   ```xml
   <?xml version="1.0" encoding="UTF-8" ?>
   <!DOCTYPE configuration
           PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
           "http://mybatis.org/dtd/mybatis-3-config.dtd">
   <configuration>
       <environments default="dev">
           <environment id="dev">
               <transactionManager type="JDBC"/><!-- JDBC类型的事务，默认是不提交的，需要手动提交 -->
               <dataSource type="POOLED">
                   <property name="driver" value="com.mysql.cj.jdbc.Driver"/>
                   <property name="url" value="jdbc:mysql://localhost:3306/test"/>
                   <property name="username" value="root"/>
                   <property name="password" value="a123456789"/>
               </dataSource>
           </environment>
       </environments>
   </configuration>
   ```

   Mybatis中有两种配置文件，都放在`resources`（类路径）下：

   - Mybatis的核心配置文件`mybatis-config.xml`，该配置文件是Mybatis链接数据库的全局配置，只有一个。名字和路径可以随意。一般不改就这个。（后面Spring整合开发可以没有该文件，常用配置全放在Spring的配置文件中）
   - SQL语句配置文件`XxxxMapper.xml`，该配置文件专门用来编写SQL语句的，一个表一个。如：`UserMapper.xml`对应`t_user`表。

   其中的内容目前先了解，后面会详细讲。

2. ##### 在`resources`目录下创建`CarMapper.xml`配置文件：（文件名、位置都不是必须的）

   ```xml
   <?xml version="1.0" encoding="UTF-8" ?>
   <!DOCTYPE mapper
           PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
           "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
   <mapper namespace="t_car">
       <insert id="insertCar">
           insert into t_car(id, car_num, brand, guide_price, produce_time, car_type)
           values (null, '10011', '比亚迪秦', 29.8, '2025-06-11', '电车')
       </insert>
   </mapper>
   ```

   - 在SQL Mapper配置文件中`<mapper>`标签的`namespace`属性翻译为命名空间，这个命名空间主要是为了防止sqlId冲突的。一般一张表一个Mapper文件，因此这个`namespace`一般用表名。
   - 每个SQL都有唯一的ID，`sqlId`和`namespace`唯一标识了这条SQL语句。SQL结尾可不加分号`;`

3. ##### 将`CarMapper.xml`配置文件关联到`mybatis-config.xml`核心配置文件中，告诉MyBatis你的SQL在哪：

   ```xml
   ...
   <!--mybatis-config.xml默认从当前所在的类路径下开始找资源-->
   <mappers>
       <!--resource表示从类路径下开始找资源，还有其他后面再说-->
       <mapper resource="CarMapper.xml"/>
   </mappers>
   ```

   `<mappers>`中定义了一个`<mapper>`文件，`resource`属性表示该文件从类路径下开始找，相对路径是`CarMapper.xml`。（使用 `/` 作为分隔符）

   > `<mappers>`中还可以用`url`属性，值为`file://`协议的计算机本地的绝对路径来加载资源。注意：绝对路径前要加上`file://绝对路径`，例如：`file:///d:/CarMapper.xml`。因为无论哪种操作系统，采用的文件协议都是`file://`协议。
   >
   > 但还是建议使用`resource`属性，`url`绝对路径的方式不太好，移植性太差。
   >
   > 并且`<mapper>`还支持其他方式加载，后面再说。

4. ##### 用junit5编写Mybatis测试程序：（insert语句就用SqlSession对象的insert方法，参数是sqlId，其他的也类似）

   ```java
   package com.atguigu.mybatis;
   
   import org.apache.ibatis.io.Resources;
   import org.apache.ibatis.session.SqlSession;
   import org.apache.ibatis.session.SqlSessionFactory;
   import org.apache.ibatis.session.SqlSessionFactoryBuilder;
   import org.junit.jupiter.api.Test;
   
   import java.io.IOException;
   
   public class MybatisTest {
       @Test
       void testInsertCar() throws IOException {
           /*
            * 创建一个`StringSessionFactoryBuilder`对象，创建该对象目的是：通过它的`build()`方法去解析Mybatis的核心配置文件，
            * 然后用其中的链接数据库的信息，创建`SqlSessionFactory`对象，通过该对象来操作数据库
            */
           SqlSessionFactoryBuilder factoryBuilder = new SqlSessionFactoryBuilder();
   
           // `Resources.getResourceAsStream("url")`是从类路径下加载文件，它是Mybatis提供的一个加载文件（资源）的工具类。当然你也可以用其他方式加载
           SqlSessionFactory factory = factoryBuilder.build(Resources.getResourceAsStream("mybatis-config.xml"));
   
           // `SqlSession`对象类似于JDBC中的`Connection`对象，`openSession(true)`类似于`conn.setAutoCommit(true)`，默认`false`没有开启自动提交
           SqlSession sqlSession = factory.openSession();
   
           // 执行sql。参数"insertCar"是sql的id，如果多个Mapper文件的id重复，前面要加上`namespace.`，如：xxx.insertCar
           int count = sqlSession.insert("insertCar");
           System.out.println("插入几条数据：" + count);
   
           // 提交，默认没有开启自动提交；同样也有`sqlSession.rollback()`方法
           sqlSession.commit();
   
           // 关闭资源，类似于关闭链接对象`Connection`
           sqlSession.close();
       }
   }
   ```
   
   运行结果：
   
   ![image-20240327201316030](./assets/image-20240327201316030.png)
   
   ![image-20261110235226681](./assets/image-20261110235226681.png)
   
   关于以上代码的说明：
   
   - `SqlSession`是专门执行SQL语句的，是一个Java程序和数据库之间的一次数据库会话（类似于JDBC链接），使用后需要关闭资管。多次操作数据库，就得`openSession()`开启多次数据库会话（链接）。
   
   - 要获取`SqlSession`对象，必须先获取`SqlSessionFactory`对象。`SqlSessionFactory`对象是`SqlSession`对象的工厂。通过`SqlSessionFactory`工厂对象的`openSession()`可以开启一个`SqlSession`对象。每次操作数据库都要通过`SqlSessionFactory`对象的`openSession()`来开启一个与数据库之间的会话（一个`SqlSession`对象）。
   
   - `SqlSessionFactory`对象的获取需要知道连接数据库的信息，因此该对象需要通过`SqlSessionFactoryBuilder`对象的`build()`方法，传一个数据库配置文件（`mybatis-config.xml`）进去，才能返回一个`SqlSessionFactory`对象供我们使用。
   
     `SqlSessionFactoryBuilder`对象的`build()`会解析数据库配置文件XML，获取到连接数据库的各种信息后，返回该数据库对应的`SqlSessionFactory`对象。因此**`SqlSessionFactory`对象是一个数据库对应一个**。 
   
     并且`SqlSessionFactory`对象获取到之后，由于它要经常用到，所以不要轻易让JVM回收了。我们通常将该对象设置为类的成员属性，让它一直保存在JVM堆中，而不是作为普通的局部变量使用。
   
     而`SqlSessionFactoryBuilder`对象用它解析完配置文件后，就没用了，因此它一般作为局部变量使用。
   
   - Mybatis配置文件中，目前采用的事务管理器是JDBC，即：根据`openSession(true/false)`方法的参数来决定是否开启自动提交。默认`false`没有开启自动提交，需要手动提交：`sqlSession.commit();`。到后面我们会将事务交给Spring容器来管理，因此这里使用`JDBC`即可。
   
     > 如果`sqlSessionFactory.openSession(true)`时传入了一个`true`，那么底层会执行`conn.setAutoCommit(true)`开启自动提交，此时执行一个sql就直接提交了。但不建议这样做，不安全。所以`openSession()`方法默认`false`不自动提交。
   

## Mybatis中引入日志框架logback

我们想看到Mybatis具体执行的SQL语句、或执行细节，怎么办？我们在Mybatis中引入日志框架logback，它可以帮我们打印程序运行时的一些有用的信息。

*因为当前是学习Mybatis，所以我们只在Mybatis中引入即可。实际项目中，我们会使用Spring框架，logback也在Spring中引入使用，打印生产、开发环境的信息。*

有2种方式：（选其一即可）

- ##### 可以启用Mybatis中集成的日志组件，只需要在`mybatis-config.xml`文件中添加以下配置即可：

  ```xml
  <settings>
      <!-- 启用标准日志组件 -->
      <setting name="logImpl" value="STDOUT_LOGGING" />
  </settings>
  ```

  > 注意：如果上方代码要放到`<environments>`标签前面才行，否则IDE会报错。**Mybatis核心配置配置文件中，对不同标签的出现顺序是有要求的**。如果报错了，查看IDE提示纠正即可。

  重新运行下junit单元测试代码，可以看到这时候就会出现很多输出内容了：

  ```tex
  Logging initialized using 'class org.apache.ibatis.logging.stdout.StdOutImpl' adapter.
  PooledDataSource forcefully closed/removed all connections.
  PooledDataSource forcefully closed/removed all connections.
  PooledDataSource forcefully closed/removed all connections.
  PooledDataSource forcefully closed/removed all connections.
  Opening JDBC Connection
  Created connection 50072771.
  Setting autocommit to false on JDBC Connection [com.mysql.cj.jdbc.ConnectionImpl@2fc0cc3]
  ==>  Preparing: insert into t_car(id, car_num, brand, guide_price, produce_time, car_type) values (null, '10011', '比亚迪秦', 29.8, '2025-06-11', '电车')
  ==> Parameters: 
  <==    Updates: 1
  插入几条数据：1  （这是我们代码中输出的）
  Committing JDBC Connection [com.mysql.cj.jdbc.ConnectionImpl@2fc0cc3]
  Resetting autocommit to true on JDBC Connection [com.mysql.cj.jdbc.ConnectionImpl@2fc0cc3]
  Closing JDBC Connection [com.mysql.cj.jdbc.ConnectionImpl@2fc0cc3]
  Returned connection 50072771 to pool.
  ```

- ##### 它自带的配置不够灵活，并且日志内容也不够详细。我们可以自己选择集成其他的日志组件，例如：log4j，logback等。logback是目前日志框架中性能较好的，较流行的，我们选它。

  Mybaits中引入logback日志框架：

  1. logback日志框架实现了SLF4J规范（沙拉风：日志门面，日志标准），引入logback依赖：

     ```xml
     <dependency>
         <groupId>ch.qos.logback</groupId>
         <artifactId>logback-classic</artifactId>
         <version>1.6.3</version>
         <scope>test</scope>
     </dependency>
     ```

  2. （可选）如果不使用Mybatis自带的日志的话，`<setting`设置日志组件的步骤可有可无。因为Mybatis会通过日志的配置文件来自动识别你当前所使用的日志组件。如果不想依赖这一点的话，也可以设置：

     ```xml
     <settings>
         <!-- 使用实现了SLF4J规范的日志组件logback -->
         <setting name="logImpl" value="SLF4J" />
     </settings>
     ```
  
     其他日志组件也是类似的，只需将`value`属性的值设置为日志框架所遵循的日志规范即可（logback的是【SLF4J】规范）
  
  3. 类路径下新建`logback.xml`文件（**文件名和路径都是必须的**）：
  
     ```xml
     <?xml version="1.0" encoding="UTF-8"?>
     
     <configuration debug="false">
         <!-- 控制台输出 -->
         <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
             <encoder class="ch.qos.logback.classic.encoder.PatternLayoutEncoder">
                 <!--格式化输出：%d表示日期，%thread表示线程名，%-5level：级别从左显示5个字符宽度%msg：日志消息，%n是换行符-->
                 <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level %logger{50} - %msg%n</pattern>
             </encoder>
         </appender>
         <!-- 按照每天生成日志文件 -->
         <appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
             <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
                 <!--日志文件输出的文件名-->
                 <FileNamePattern>${LOG_HOME}/TestWeb.log.%d{yyyy-MM-dd}.log</FileNamePattern>
                 <!--日志文件保留天数-->
                 <MaxHistory>30</MaxHistory>
             </rollingPolicy>
             <encoder class="ch.qos.logback.classic.encoder.PatternLayoutEncoder">
                 <!--格式化输出：%d表示日期，%thread表示线程名，%-5level：级别从左显示5个字符宽度%msg：日志消息，%n是换行符-->
                 <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level %logger{50} - %msg%n</pattern>
             </encoder>
             <!--日志文件最大的大小-->
             <triggeringPolicy class="ch.qos.logback.core.rolling.SizeBasedTriggeringPolicy">
                 <MaxFileSize>100MB</MaxFileSize>
             </triggeringPolicy>
         </appender>
     
         <!--Mybatis log configure-->
         <logger name="com.apache.ibatis" level="TRACE"/>
         <logger name="java.sql.Connection" level="DEBUG"/>
         <logger name="java.sql.Statement" level="DEBUG"/>
         <logger name="java.sql.PreparedStatement" level="DEBUG"/>
     
         <!-- 日志输出级别,logback日志级别包括五个：TRACE < DEBUG < INFO < WARN < ERROR -->
         <root level="DEBUG">
             <appender-ref ref="STDOUT"/>
             <appender-ref ref="FILE"/>
         </root>
     
     </configuration>
     ```
  
  运行单元测试方法：
  
  ```tex
  23:56:48,121 |-INFO in ch.qos.logback.classic.LoggerContext[default] - Found logback-core version 1.6.3
  23:56:48,121 |-INFO in ch.qos.logback.classic.util.ContextInitializer@1800a575 - No custom configurators were discovered as a service.
  23:56:48,121 |-INFO in ch.qos.logback.classic.util.ContextInitializer@1800a575 - Trying to configure with ch.qos.logback.classic.util.DefaultJoranConfigurator
  23:56:48,122 |-INFO in ch.qos.logback.classic.util.ContextInitializer@1800a575 - Constructed configurator of type class ch.qos.logback.classic.util.DefaultJoranConfigurator
  23:56:48,122 |-INFO in ch.qos.logback.classic.LoggerContext[default] - Could NOT find resource [logback-test.xml]
  23:56:48,122 |-INFO in ch.qos.logback.classic.LoggerContext[default] - Found resource [logback.xml] at [file:/C:/prjs/mb/target/classes/logback.xml]
  23:56:48,173 |-INFO in ch.qos.logback.classic.model.processor.ConfigurationModelHandlerFull - Scan attribute not set or set to unrecognized value.
  23:56:48,179 |-INFO in ch.qos.logback.classic.model.processor.CallerInstructionLogic@1458ed9c - No contradictions in caller extraction instruction were detected
  23:56:48,180 |-INFO in ch.qos.logback.core.model.processor.AppenderModelHandler - Processing appender named [STDOUT]
  23:56:48,180 |-INFO in ch.qos.logback.core.model.processor.AppenderModelHandler - About to instantiate appender of type [ch.qos.logback.core.ConsoleAppender]
  23:56:48,208 |-INFO in ch.qos.logback.core.ConsoleAppender[STDOUT] - NOTE: Writing to the console can be slow. Try to avoid logging to the 
  23:56:48,208 |-INFO in ch.qos.logback.core.ConsoleAppender[STDOUT] - console in production environments, especially in high volume systems.
  23:56:48,208 |-INFO in ch.qos.logback.core.ConsoleAppender[STDOUT] - See also https://logback.qos.ch/codes.html#slowConsole
  23:56:48,209 |-INFO in ch.qos.logback.core.model.processor.AppenderModelHandler - Processing appender named [FILE]
  23:56:48,209 |-INFO in ch.qos.logback.core.model.processor.AppenderModelHandler - About to instantiate appender of type [ch.qos.logback.core.rolling.RollingFileAppender]
  23:56:48,212 |-INFO in ch.qos.logback.core.model.processor.ModelInterpretationContext@10a9d961 - value "LOG_HOME_IS_UNDEFINED/TestWeb.log.%d{yyyy-MM-dd}.log" substituted for "${LOG_HOME}/TestWeb.log.%d{yyyy-MM-dd}.log"
  23:56:48,215 |-INFO in c.q.l.core.rolling.TimeBasedRollingPolicy@319689067 - No compression will be used
  23:56:48,218 |-INFO in c.q.l.core.rolling.TimeBasedRollingPolicy@319689067 - Will use the FileNamePattern [LOG_HOME_IS_UNDEFINED/TestWeb.log.%d{yyyy-MM-dd}.log]
  23:56:48,250 |-INFO in c.q.l.core.rolling.DefaultTimeBasedFileNamingAndTriggeringPolicy - The date pattern is 'yyyy-MM-dd' from file name pattern 'LOG_HOME_IS_UNDEFINED/TestWeb.log.%d{yyyy-MM-dd}.log'.
  23:56:48,250 |-INFO in c.q.l.core.rolling.DefaultTimeBasedFileNamingAndTriggeringPolicy - Roll-over at midnight.
  23:56:48,251 |-INFO in c.q.l.core.rolling.DefaultTimeBasedFileNamingAndTriggeringPolicy - Setting initial period to 2026-11-11T15:56:48.250Z
  23:56:48,254 |-WARN in ch.qos.logback.core.rolling.RollingFileAppender[FILE] - A triggering policy of type TimeBasedRollingPolicy was already set.
  23:56:48,254 |-WARN in ch.qos.logback.core.rolling.RollingFileAppender[FILE] - Note that TimeBasedRollingPolicy doubles as a RollingPolicy
  23:56:48,254 |-WARN in ch.qos.logback.core.rolling.RollingFileAppender[FILE] - See also https://logback.qos.ch/codes.html#rfa_reset_rp_or_tp
  23:56:48,255 |-INFO in ch.qos.logback.core.rolling.RollingFileAppender[FILE] - Active log file name: LOG_HOME_IS_UNDEFINED/TestWeb.log.2026-11-11.log
  23:56:48,255 |-INFO in ch.qos.logback.core.rolling.RollingFileAppender[FILE] - File property is set to [null]
  23:56:48,256 |-INFO in ch.qos.logback.classic.model.processor.LoggerModelHandler - Setting level of logger [com.apache.ibatis] to TRACE
  23:56:48,256 |-INFO in ch.qos.logback.classic.model.processor.LoggerModelHandler - Setting level of logger [java.sql.Connection] to DEBUG
  23:56:48,256 |-INFO in ch.qos.logback.classic.model.processor.LoggerModelHandler - Setting level of logger [java.sql.Statement] to DEBUG
  23:56:48,256 |-INFO in ch.qos.logback.classic.model.processor.LoggerModelHandler - Setting level of logger [java.sql.PreparedStatement] to DEBUG
  23:56:48,256 |-INFO in ch.qos.logback.classic.model.processor.RootLoggerModelHandler - Setting level of ROOT logger to DEBUG
  23:56:48,256 |-INFO in ch.qos.logback.core.model.processor.AppenderRefModelHandler - Attaching appender named [STDOUT] to Logger[ROOT]
  23:56:48,256 |-INFO in ch.qos.logback.core.model.processor.AppenderRefModelHandler - Attaching appender named [FILE] to Logger[ROOT]
  23:56:48,256 |-INFO in ch.qos.logback.core.model.processor.DefaultProcessor@e383572 - End of configuration.
  23:56:48,257 |-INFO in ch.qos.logback.classic.joran.JoranConfigurator@5ddf0d24 - Registering current configuration as safe fallback point
  23:56:48,259 |-INFO in ch.qos.logback.classic.util.ContextInitializer@1800a575 - ch.qos.logback.classic.util.DefaultJoranConfigurator.configure() call lasted 135 milliseconds. ExecutionStatus=DO_NOT_INVOKE_NEXT_IF_ANY
  
  2026-11-11 23:56:48.262 [main] DEBUG org.apache.ibatis.logging.LogFactory - Logging initialized using 'class org.apache.ibatis.logging.slf4j.Slf4jImpl' adapter.
  2026-11-11 23:56:48.263 [main] DEBUG org.apache.ibatis.logging.LogFactory - Logging initialized using 'class org.apache.ibatis.logging.slf4j.Slf4jImpl' adapter.
  2026-11-11 23:56:48.273 [main] DEBUG o.apache.ibatis.datasource.pooled.PooledDataSource - PooledDataSource forcefully closed/removed all connections.
  2026-11-11 23:56:48.274 [main] DEBUG o.apache.ibatis.datasource.pooled.PooledDataSource - PooledDataSource forcefully closed/removed all connections.
  2026-11-11 23:56:48.274 [main] DEBUG o.apache.ibatis.datasource.pooled.PooledDataSource - PooledDataSource forcefully closed/removed all connections.
  2026-11-11 23:56:48.274 [main] DEBUG o.apache.ibatis.datasource.pooled.PooledDataSource - PooledDataSource forcefully closed/removed all connections.
  2026-11-11 23:56:48.310 [main] DEBUG o.apache.ibatis.transaction.jdbc.JdbcTransaction - Opening JDBC Connection
  2026-11-11 23:56:48.545 [main] DEBUG o.apache.ibatis.datasource.pooled.PooledDataSource - Created connection 506775047.
  2026-11-11 23:56:48.546 [main] DEBUG o.apache.ibatis.transaction.jdbc.JdbcTransaction - Setting autocommit to false on JDBC Connection [com.mysql.cj.jdbc.ConnectionImpl@1e34c607]
  2026-11-11 23:56:48.550 [main] DEBUG abc.insertCar - ==>  Preparing: insert into t_car(id, car_num, brand, guide_price, produce_time, car_type) values (null, '10011', '比亚迪秦', 29.8, '2025-06-11', '电车')
  2026-11-11 23:56:48.572 [main] DEBUG abc.insertCar - ==> Parameters: 
  2026-11-11 23:56:48.576 [main] DEBUG abc.insertCar - <==    Updates: 1
  插入几条数据：1
  2026-11-11 23:56:48.577 [main] DEBUG o.apache.ibatis.transaction.jdbc.JdbcTransaction - Committing JDBC Connection [com.mysql.cj.jdbc.ConnectionImpl@1e34c607]
  2026-11-11 23:56:48.579 [main] DEBUG o.apache.ibatis.transaction.jdbc.JdbcTransaction - Resetting autocommit to true on JDBC Connection [com.mysql.cj.jdbc.ConnectionImpl@1e34c607]
  2026-11-11 23:56:48.580 [main] DEBUG o.apache.ibatis.transaction.jdbc.JdbcTransaction - Closing JDBC Connection [com.mysql.cj.jdbc.ConnectionImpl@1e34c607]
  2026-11-11 23:56:48.580 [main] DEBUG o.apache.ibatis.datasource.pooled.PooledDataSource - Returned connection 506775047 to pool.
  ```
  
  这次的输出很详细了，并且你可以对输出内容进行定制，去修改`logback.xml`即可。

## Mybatis中的增删改查

#### 封装`SqlSessionUtil`

获取`SqlSession`的步骤太繁琐了，我们来封装一个工具类：

```java
package com.atguigu.mybatis.utils;

import org.apache.ibatis.io.Resources;
import org.apache.ibatis.session.SqlSession;
import org.apache.ibatis.session.SqlSessionFactory;
import org.apache.ibatis.session.SqlSessionFactoryBuilder;

import java.io.IOException;

public class SqlSessionUtil {
    // 构造方法私有化
    private SqlSessionUtil() {
    }

    // 静态变量
    private static SqlSessionFactory sqlSessionFactory = null;

    // 静态代码块，类加载时执行
    static {
            SqlSessionFactoryBuilder sqlSessionFactoryBuilder = new SqlSessionFactoryBuilder();
        try {
            sqlSessionFactory = sqlSessionFactoryBuilder.build(Resources.getResourceAsStream("mybatis-config.xml"));
        } catch (IOException e) {
            throw new RuntimeException(e);
        }
    }

    public static SqlSession openSession(boolean flag) {
        return sqlSessionFactory.openSession(flag);
    }

    public static SqlSession openSession() {
        return sqlSessionFactory.openSession();
    }
}
```

接下来我们使用这个工具类，来继续学习SQL的删除、修改和查询。

#### Mybatis中的占位符

我们之前在Mapper文件中将SQL写死了，接下来用占位符的方式写SQL。在`CarMapper.xml`中新增一个Update语句：

```xml
<update id="updateCar" parameterType="java.util.Map">
    update t_car
    set car_num=#{carNum},
        brand=#{brand},
        guide_price=#{guidePrice},
        produce_time=#{produceTime},
        car_type=#{carType}
    where id = #{id}
</update>
```

说明：

1. MyBatis中的占位符有两种，`#{}`和`${}`。前者底层是`PreparedStatement`，后者底层是`Statement`（会存在SQL注入的风险）。我们一般都用`#{}`。
2. `parameterType`用于指定传过来的参数类型，虽然可以省略（Mybatis可以自动识别某些类型的参数），但是建议写上以增加程序的可读性。
3. 给占位符传值目前先介绍2种方式：Map和Pojo类（JavaBean类）。
   - 如果采用`Map<String, Object>`集合传参，`#{}`中写的是Map的`key`（必须是`String`）。`key`不存在不会报错，数据库表中会插入`NULL`值。
   - 如果采用POJO类传参，`#{}`中写的是：POJO类中，属性的`get()`方法名去掉`get`之后、将剩下单词的首字母变小写。例如：`getAge`对应的是`#{age}`，`getUserName`对应的是`#{userName}`。如果不存在这样的`get()`方法则会报错。

#### 使用`Map`传参

```java
@Test
void testUpdateCar() {
    SqlSession sqlSession = SqlSessionUtil.openSession();
    HashMap<String, Object> hashMap = new HashMap<>();
    // Map的key必须是String
    hashMap.put("id", 1L);
    hashMap.put("carNum", "100");
    hashMap.put("brand", "AE86");
    hashMap.put("guidePrice", 23.0);
    hashMap.put("produceTime", "2023-03-02");
    hashMap.put("carType", "燃油车");
    int count = sqlSession.update("updateCar", hashMap);
    System.out.println("修改数据条数：" + count);

    // 手动提交
    sqlSession.commit();
    // 关闭资源
    sqlSession.close();
}
```

> 注意：`SqlSession`中所有的、执行SQL的方法，都是只有2个参数。第1个是`String`类型的SqlId，第2个是`Object`类型的实参。

运行成功：

![image-20240328101809493](./assets/image-20240328101809493.png)

#### 使用POJO类传参

除了用map来进行传参，也可以用pojo类传参。

接下来新建一个pojo类Car，里面遵循pojo的规范：类公开、属性私有化、无参构造、getter和setter，实现序列化接口，重写hashCode和equals，重写toString。

> 在绝大多数企业级项目中，都会引入 **Lombok** 库。它通过注解在**编译时**为类自动生成 `getter/setter`、`toString`、`equals/hashCode` 等方法，让代码极其简洁。
>
> *开发者只需要写属性，剩下的全交给 Lombok，这是目前最常见的做法。*
>
> 使用：
>
> 1. 添加依赖：
>
>    ```xml
>    <dependency>
>        <groupId>org.projectlombok</groupId>
>        <artifactId>lombok</artifactId>
>        <version>1.18.30</version>
>        <scope>provided</scope>
>    </dependency>
>    ```
>
> 2. IDEA开启配置：
>
>    现在的 IDEA（2020.3 及以上版本）**已经内置了 Lombok 支持**，不需要再像以前那样手动安装插件了。 但你需要确保开启了**注解处理器**：
>
>    1. 打开设置：`File` -> `Settings` (Mac 是 `IntelliJ IDEA` -> `Preferences`)
>    2. 导航到：`Build, Execution, Deployment` -> `Compiler` -> `Annotation Processors`
>    3. 勾选 **Enable annotation processing**（启用注解处理）。
>    4. 点击 Apply 和 OK。
>
> 3. 编写POJO类：
>
>    ```java
>    package com.atguigu.mybatis.bean;
>    
>    import lombok.AllArgsConstructor;
>    import lombok.Builder;
>    import lombok.Data;
>    import lombok.NoArgsConstructor;
>    
>    @Data // 自动生成 getter/setter/toString/equals/hashCode
>    @NoArgsConstructor // 无参构造
>    @AllArgsConstructor // 全参构造
>    @Builder // 建造者模式
>    public class Car {
>        private Integer id;
>        private String carNum;
>        private String brand;
>        private Double guidePrice;
>        private String produceTime;
>        // 默认值要加该注解
>        @Builder.Default
>        private String carType = "燃油车";
>    }
>    ```
>
>    Lombok 的注解分为**类级别**和**字段/方法级别**，日常开发掌握以下几个就足够了：
>
>    1.  类级别“全家桶”
>       - **`@Data`**：**最常用**。相当于同时加上了 `@Getter`、`@Setter`、`@ToString`、`@EqualsAndHashCode` 和 `@RequiredArgsConstructor`。
>       - **`@Getter` / `@Setter`**：只生成 Getter 或 Setter 方法。可以加在类上（为所有字段生成），也可以加在字段上（只为该字段生成）。
>       - **`@ToString`**：生成 `toString()` 方法。
>       - **`@EqualsAndHashCode`**：生成 `equals()` 和 `hashCode()` 方法。
>    2. 构造方法三剑客
>       - **`@NoArgsConstructor`**：生成无参构造方法。
>       - **`@AllArgsConstructor`**：生成包含所有字段的有参构造方法。
>       - **`@RequiredArgsConstructor`**：生成包含 `final` 字段和 `@NonNull` 字段的构造方法（常用于依赖注入）。
>    3. 高级特性
>       - **`@Builder`**：生成建造者模式代码，支持链式调用创建对象，非常优雅。
>       - **`@Slf4j`**：自动生成 `private static final org.slf4j.Logger log = org.slf4j.LoggerFactory.getLogger(Xxx.class);`，告别手写日志对象。
>       - **`@NonNull`**：加在字段或方法参数上，Lombok 会自动生成非空校验代码，如果传入 null 会抛出 `NullPointerException`。
>
> 4. 调用：
>
>    ```java
>    // 传统 new 方式
>    User user1 = new User();
>    user1.setId(1L);
>    user1.setName("Alice");
>                
>    // Builder 链式调用方式（推荐，代码可读性极高）
>    User user2 = User.builder()
>            .id(2L)
>            .name("Bob")
>            .age(25)
>            .build();
>    ```

用POJO类在Mapper中写个增加：

```xml
<insert id="insertCarByPojo" parameterType="com.atguigu.mybatis.bean.Car">
    insert into t_car
    values (null, #{carNum}, #{brand}, #{guidePrice}, #{produceTime}, #{carType})
</insert>
```

代码：

```java
@Test
void testInsertCarByPojo() {
    SqlSession sqlSession = SqlSessionUtil.openSession();
    Car car = Car.builder()
            .carNum("10086")
            .brand("大众")
            .guidePrice(18.8)
            .produceTime("1999-10-02")
            .build();
    int count = sqlSession.insert("insertCarByPojo", car);
    System.out.println("修改数据条数：" + count);

    // 手动提交
    sqlSession.commit();
    // 关闭资源
    sqlSession.close();
}
```

![image-20261113020927642](./assets/image-20261113020927642.png)

#### 删除

```xml
<delete id="deleteCarById" parameterType="Integer">
    delete
    from t_car
    where id = #{id}
</delete>
```

> 注意：当参数只有一个时，SQL中这里的形参名可以随便写，不过用`id`语义化更好。

由于删除只需要一个ID参数，因此直接传值即可。（第二个参数是Object类型的）

代码：

```java
@Test
void testDeleteCar() {
    SqlSession sqlSession = SqlSessionUtil.openSession();
    int count = sqlSession.delete("deleteCarById", 1L);
    System.out.println("删除数据条数：" + count);

    // 手动提交
    sqlSession.commit();
    // 关闭资源
    sqlSession.close();
}
```

![image-20261113210405086](./assets/image-20261113210405086.png)

#### 查询一条

查询会有一条结果集，我们看MyBatis是怎么处理查询结果集的。

SQL语句：

```sql
<select id="selectCarById" parameterType="Integer" resultType="com.atguigu.mybatis.bean.Car">
    select *
    from t_car
    where id = #{id}
</select>
```

> 注意：查询时一定要设置`resultType`结果集，否则MyBatis不知道返回结果拿什么类型给你封装。

代码：

```java
@Test
void testSelectCarById() {
    SqlSession sqlSession = SqlSessionUtil.openSession();
    Car car = sqlSession.selectOne("selectCarById", 2L);
    System.out.println(car);

    sqlSession.close();
}
```

结果：

```tex
PooledDataSource forcefully closed/removed all connections.
PooledDataSource forcefully closed/removed all connections.
Opening JDBC Connection
Created connection 1129433283.
Setting autocommit to false on JDBC Connection [com.mysql.cj.jdbc.ConnectionImpl@4351c8c3]
==>  Preparing: select * from t_car where id = ?
==> Parameters: 2(Integer)
<==    Columns: id, car_num, brand, guide_price, produce_time, car_type
<==        Row: 2, 1001, 奥迪A6, 35.00, 2023-06-01, 燃油车
<==      Total: 1
Car(id=2, carNum=null, brand=奥迪A6, guidePrice=null, produceTime=null, carType=燃油车)
Resetting autocommit to true on JDBC Connection [com.mysql.cj.jdbc.ConnectionImpl@4351c8c3]
Closing JDBC Connection [com.mysql.cj.jdbc.ConnectionImpl@4351c8c3]
Returned connection 1129433283 to pool.
```

上方的信息不难看出，虽然查询出了结果，但是奇怪的是：返回的Car对象，只有`id`和`brand`两个属性有值（`carType`是给的默认值），其它属性的值都是`null`，这是怎么回事？

我们来观察一下查询结果列的名字和Car的属性名是否能一一对应。

查询结果集的列名：id, car_num, brand, guide_price, produce_time, car_type

Car类的属性名：id, carNum, brand, guidePrice, produceTime, carType

通过观察发现：只有`id`和`brand`可以对的上，其他字段名和属性名对应不上，这就是导致`null`的原因；我们尝试在SQL语句中使用`as`关键字来给查询结果列名起别名、让它们能够对的上。SQL这样写：

```sql
<select id="selectCarById" parameterType="Integer" resultType="com.atguigu.mybatis.bean.Car">
    select id,
           car_num      as carNum,
           brand,
           guide_price  as guidePrice,
           produce_time as produceTime,
           car_type     as carType
    from t_car
    where id = #{id}
</select>
```

然后结果就可以正常显示了：

```tex
Car(id=2, carNum=1001, brand=奥迪A6, guidePrice=35.0, produceTime=2023-06-01, carType=燃油车)
```

*当然还有其它解决方案，我们后面再看*。

#### 查询多条

SQL语句：

```sql
<select id="selectCarAll" resultType="com.atguigu.mybatis.bean.Car">
    select id,
           car_num      as carNum,
           brand,
           guide_price  as guidePrice,
           produce_time as produceTime,
           car_type     as carType
    from t_car
</select>
```

> 注意：这里虽然结果List集合，但是`resultType`指定的是List集合中的内容类型。

```java
@Test
void testSelectSelectCarAll() {
    SqlSession sqlSession = SqlSessionUtil.openSession();
    List<Car> cars = sqlSession.selectList("selectCarAll");
    System.out.println(cars);

    sqlSession.close();
}
```

结果：

```tex
Car{id=1, carNum='100', brand='AE86', guidePrice=23.0, produceTime='2023-03-02', carType='燃油车'}
Car{id=2, carNum='101', brand='宝马520Li', guidePrice=45.0, produceTime='2022-11-11', carType='燃油车'}
Car{id=3, carNum='1004', brand='马自达', guidePrice=22.8, produceTime='2019-10-03', carType='电动车'}
```

------

