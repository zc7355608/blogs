## 注解式开发

注解的存在主要是为了简化XML的配置。Spring6倡导全注解开发，接下来我们看下如何通过注解来代替之前Spring的配置文件。

我们来回顾一下：

1. 注解怎么定义，注解中的属性怎么定义？

   ```java
   import java.lang.annotation.ElementType;
   import java.lang.annotation.Retention;
   import java.lang.annotation.RetentionPolicy;
   import java.lang.annotation.Target;
   
   @Target(value = {ElementType.TYPE})
   @Retention(value = RetentionPolicy.RUNTIME)
   public @interface Component {
       String value();
   }
   ```

   以上是自定义了一个注解`@Component`。

   该注解上面修饰的注解包括：`@Target`注解和`@Retention`注解，这两个注解被称为元注解。

   `@Target`注解用来设置`@Component`注解可以出现的位置，以上表示`@Component`注解只能用在类和接口上。

   `@Retention`注解用来设置`@Component`注解的保持性策略，以上表示`@Component`注解可以被反射机制读取。

   `String value();`是`@Component`注解中的一个属性。该属性类型`String`，属性名是`value`。

2. 注解怎么使用？

   ```java
   @Component(value = "userBean")
   public class User {}
   ```

   用法简单，语法格式：

   ```java
   @注解类型名(属性名=属性值, 属性名=属性值, 属性名=属性值......)
   ```

   `userBean`为什么使用双引号括起来，因为`value`属性是String类型，字符串。

   另外如果属性名是`value`，且只设置这一个属性的话，则使用时可以省略属性名直接赋值，例如：

   ```java
   //@Component(value = "userBean")
   @Component("userBean")
   public class User {}
   ```

#### 声明Bean的注解

有4个注解可以用来声明Bean：`@Component`、`@Controller`、`@Service`、`@Repository`，我们可以通过在类上加这4个注解来代替使用`<bean>`标签的声明方式。

这4个注解只有`value`属性，值为BeanId。源码如下：

```java
@Target(value = {ElementType.TYPE})
@Retention(value = RetentionPolicy.RUNTIME)
public @interface Component {
    String value();
}
//-------------------------------------------------
@Target({ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
@Documented
@Component
public @interface Controller {
    @AliasFor(
        annotation = Component.class
    )
    String value() default "";
}
//-------------------------------------------------
@Target({ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
@Documented
@Component
public @interface Service {
    @AliasFor(
        annotation = Component.class
    )
    String value() default "";
}
//-------------------------------------------------
@Target({ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
@Documented
@Component
public @interface Repository {
    @AliasFor(
        annotation = Component.class
    )
    String value() default "";
}
```

通过源码可以看到，`@Controller`、`@Service`、`@Repository`都是`@Component`注解的别名而已，他们的功能都说一样的，用哪个注解声明都是可以的。但是为了增强可读性，建议：

- Controller控制器类上用：`@Controller`

- Service类上用：`@Service`
- DAO类上用：`@Repository`
- 其他场景使用：`@Component`

注意：这4个注解只能放在类上，不能出现在接口、静态工具类、抽象类等无法被Spring容器实例化的类型上。

#### 使用注解方式声明Bean对象

1. `pom.xml`中加入`spring-aop`的依赖。

   我们可以看到当引入了`spring-context`依赖后，会关联引入`spring-aop`的依赖。因此这一步通常不需要做。

   <img src="./assets/image-20261123234222933.png" alt="image-20261123234222933" style="zoom:50%;" />

2. 在Spring配置文件中添加context命名空间（因为要用context标签），并通过`<component-scan>`标签配置包扫描：

   ```xml
   <?xml version="1.0" encoding="UTF-8"?>
   <beans xmlns="http://www.springframework.org/schema/beans"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xmlns:context="http://www.springframework.org/schema/context"
          xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
                              http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context.xsd">
       <!-- 指定要扫描的包，多个包用,隔开。如果要扫描多个包，也可以指定它们的父包 -->
       <context:component-scan base-package="com.itheima.bean,com.itheima.dao"/>
   </beans>
   ```

   通过`<component-scan>`的`base-package`属性指定要扫描的Java包，多个包之间使用`,`隔开。

   如果要扫描多个包，也可以直接扫描它们的父包。

3. 在类上添加注解：

   ```java
   @Component("userBean")
   public class User {...}
   ```

   注解的`value`属性说可选的，如果没有指定BeanId，**默认是首字母小写的简类名**。

#### 选择性实例化Bean

假设某个Java包下有很多类上都加了声明Bean的注解，有的用了`@Component`、有的用了`@Controller`、有的用了`@Service`、有的用了`@Repository`。现在由于某种特殊业务的需要，只允许其中所有的`@Controller`类放入Spring容器中，这应该怎么办呢？

可以这样做。在Spring的包扫描标签中配置过滤规则：

```xml
<context:component-scan base-package="com.itheima.bean" use-default-filters="false">
	<!-- 内部使用include标签，表示只管理有@Controller注解标注的bean -->
    <context:include-filter type="annotation" expression="org.springframework.stereotype.Controller"/>
    <!-- 或者设置为true，默认也是true。用exclude标签来表示，去掉哪些注解不管理 -->
<!--<context:exclude-filter type="annotation" expression="org.springframework.stereotype.Controller"/>-->
</context:component-scan>
```

包扫描标签的`use-default-filters`表示Spring默认的那套扫描规则生不生效，默认为`true`生效，即`@Component`、`@Controller`、`@Service`、`@Repository`这些注解标注的类都纳入Spring的管理。当你把它设为`false`时，表示关闭上述默认扫描规则。此时Spring不再自动识别那4个注解，除非你通过`<include-filter>`标签明确指定要包含哪些规则。

内部也可以通过`<exclude-filter>`标签来配置排除规则，`type="annotation"`表示哪些注解标注的类排除在外、不纳入Spring的管理，此时`expression`属性的值为注解的全类名。（`type`还可以是其他值，需要时可以查看官网）

注意：include标签和exclude标签可以写多个，并且它俩不冲突，可以一起使用。

#### 使用注解的方式进行注入

同样可以使用注解的方式来给Bean进行注入。

> 注意：要使用这些注解，需要在Spring配置文件中加上这个标签`<context:annotaion-config/>`。
>
> 如果已经配置了上面的包扫描标签，那么该标签就可以省略了。一般都会配置包扫描，因此了解即可。

主要有以下几个注解：

- `@Value`：用来注入简单类型。它可以出现在类的属性、setter方法、构造方法形参上。（可以看出注解方式比XML更灵活）

  ```java
  public class User {
      @Value("20")
      private int age;
  }
  ```

  这里虽然没有给`age`属性提供setter方法、类中也没有构造器，但仍然可以完成属性的赋值。因为Spring在某些情况下会通过反射机制来绕过限制。不过还是建议写上构造器或setter方法。

- `@Autowired`：用来注入非简单类型。译为：自动连线的、自动装配的。单独使用`@Autowired`注解时，默认是**根据类型**进行注入的。

  该注解可以出现在属性、构造器、方法、方法的形参、注解上。甚至*当只有一个有参构造器时，`@Autowired`注解还可以省略*。

  > **注意**：该注解中有一个`required`属性，表示在注入时要求被注入的Bean必须是存在的，如果不存在则报错。默认为`true`。如果`required`属性被设置为`false`，表示被注入的Bean存在或不存在都没关系，存在则进行注入，不存在也不会报错。

- `@Qualifier`：`@Autowired`和`@Qualifier`联合使用可以根据名字进行非简单类型的注入，此时必须在`@Qualifier`注解中指定BeanId。

- `@Resource`：用来注入非简单类型。那么它和上面两个注解的区别是什么呢？

  `@Resource`注解是JDK扩展包中的，它属于JDK的一部分；而`@Autowired`是Spring框架中的。因此使用该注解注入非简单类型更通用。
  
  并且`@Resource`注解默认是根据名称进行注入的，未指定`name`属性时，使用属性名作为`name`。如果通过`name`找不到的话，它会自动根据类型注入（此时存在风险）。
  
  `@Resource`只能出现在属性和`setter`方法上。它没有`@Autowired`那么灵活。
  
  该注解底层也是通过反射机制，同样不依赖构造器和setter方法。
  
  该注解使用前需要在`pom.xml`中进行引入：（高于JDK11或低于JDK8都需要引入）
  
  ```xml
  <!-- 这是spring6的@resource注解依赖 -->
  <dependency>
      <groupId>jakarta.annotation</groupId>
      <artifactId>jakarta.annotation-api</artifactId>
      <version>2.1.1</version>
  </dependency>
  ```
  
  > **注意**：
  >
  > 如果你用的是Spring6，Spring6不再支持JavaEE了，它支持的是JakartaEE9。Oracle把JavaEE捐献给Apache软件基金会了，Apache把JavaEE的名字改成JakartaEE了，大家之前所接触的所有的`javax.`包名统一修改为`jakarta.*`了。Spring6以前的版本需要改用这个依赖：
  >
  > ```xml
  > <dependency>
  >    		<groupId>javax.annotation</groupId>
  >    		<artifactId>javax.annotation-api</artifactId>
  >    		<version>1.3.2</version>
  > </dependency>
  > ```
  

#### 全注解开发

所谓的全注解开发就是，不再用Spring的核心配置文件了，而是写一个配置类代替Spring的配置文件。

使用`@Configuration`注解标注的类是Spring中的核心配置类：

```java
//@Configuration注解表示该类是spring核心配置类，下面使用@ComponentScan注解来替代扫描包的标签
@Configuration
@ComponentScan({"com.itheima.dao", "com.itheima.service"})//该注解不写扫描位置，默认扫描，该类所在包下的所有类
public class SpringConfiguration {}
```

上方的`@ComponentScan`注解是包扫描注解，用来替代`<component-scan>`标签。该注解如果不指定`value`属性值，那么默认扫描当前类所在包中的所有类。

> 测试程序：

```java
@Test
public void testNoXml(){
    ApplicationContext applicationContext = new AnnotationConfigApplicationContext(SpringConfiguration.class);
    UserService user = applicationContext.getBean("userBean", userBean.class);
    System.out.println(user);
}
```

注意：注解方式用的是`AnnotationConfigApplicationContext`类，而不是之前的`ClassPathXmlApplicationContext`。

*截止到目前，Spring的IoC部分已经学完了，接下来我们要学Spring的AOP。在学AOP之前，我们先来用下Spring的JDBC模板工具JdbcTemplate*。

## JdbcTemplate

`JdbcTemplate`是Spring提供的一个JDBC代码的模板类，是对JDBC的封装，简化了JDBC代码。它主要用在以下场景：

- **批量操作**：执行大批量数据导入或更新时，`JdbcTemplate` 的 `batchUpdate` 方法比 ORM 框架的逐条处理效率高得多，是处理十万级批量写入的常见方案。
- **复杂统计/报表查询**：当需要执行复杂的聚合 SQL（如千万级数据的报表统计），或者觉得用 JPA/MyBatis 动态拼接 SQL 过于繁琐时，直接使用 `JdbcTemplate` 执行原生 SQL 往往更直接、性能也更好。
- **简单或性能敏感的服务**：如果只是做一些简单的 CRUD，或者对性能有极致要求、不想引入 ORM 框架的额外开销，`JdbcTemplate` 是一个轻量且高效的选择。

`JdbcTemplate` 追求的是**极致的控制和性能**，代价是开发效率。

接下来我们简单使用下，使用`JdbcTemplate`完成增删改查。当然，你也可以让Spring集成其它的ORM框架，MyBatis、Hibernate、Spring Data JPA等。

#### 环境准备

1. 表`t_car`：

   ![image-20240401202825457](./assets/image-20240401202825457.png)

   ![image-20240401202839282](./assets/image-20240401202839282.png)

2. `JdbcTemplate`属于Spring JDBC模块，因此除了`spring-context`这个依赖，还需要引入`spring-jdbc`的依赖。

   ```xml
   <!-- spring-jdbc -->
   <dependency>
       <groupId>org.springframework</groupId>
       <artifactId>spring-jdbc</artifactId>
       <version>6.2.19</version>
   </dependency>
   ```

3. 新建一个JavaBean类`Car`，并将其配置到Spring容器中管理起来。

   ```java
   import lombok.*;
   
   @Data // 自动生成 getter/setter/toString/equals/hashCode
   @NoArgsConstructor // 无参构造
   @AllArgsConstructor // 全参构造
   @Builder // 建造者模式
   public class Car {
       private Long id;
       private String carNum;
       private String brand;
       private Double guidePrice;
       private String produceTime;
       private String carType;
   }
   ```

4. 使用`JdbcTemplate`之前，需要先给该对象的`dataSource`属性注入一个数据源（Druid、C3P0等）。这里我们使用自己手写的数据源。新建`utils`包并创建类文件`MyDataSource.java`：

   ```java
   package com.powernode.spring6.jdbc;
   
   import javax.sql.DataSource;
   import java.io.PrintWriter;
   import java.sql.Connection;
   import java.sql.DriverManager;
   import java.sql.SQLException;
   import java.sql.SQLFeatureNotSupportedException;
   import java.util.logging.Logger;
   
   /**
    * @author 动力节点
    * @version 1.0
    * @className MyDataSource
    * @since 1.0
    **/
   public class MyDataSource implements DataSource {
       // 添加4个属性
       private String driver;
       private String url;
       private String username;
       private String password;
   
       // 提供4个setter方法
       public void setDriver(String driver) {
           this.driver = driver;
       }
   
       public void setUrl(String url) {
           this.url = url;
       }
   
       public void setUsername(String username) {
           this.username = username;
       }
   
       public void setPassword(String password) {
           this.password = password;
       }
   
       // 重点写怎么获取Connection对象就行。其他方法不用管。
       @Override
       public Connection getConnection() throws SQLException {
           try {
               Class.forName(driver);
               Connection conn = DriverManager.getConnection(url, username, password);
               return conn;
           } catch (Exception e) {
               e.printStackTrace();
           }
           return null;
       }
   
       @Override
       public Connection getConnection(String username, String password) throws SQLException {
           return null;
       }
   
       @Override
       public PrintWriter getLogWriter() throws SQLException {
           return null;
       }
   
       @Override
       public void setLogWriter(PrintWriter out) throws SQLException {
   
       }
   
       @Override
       public void setLoginTimeout(int seconds) throws SQLException {
   
       }
   
       @Override
       public int getLoginTimeout() throws SQLException {
           return 0;
       }
   
       @Override
       public Logger getParentLogger() throws SQLFeatureNotSupportedException {
           return null;
       }
   
       @Override
       public <T> T unwrap(Class<T> iface) throws SQLException {
           return null;
       }
   
       @Override
       public boolean isWrapperFor(Class<?> iface) throws SQLException {
           return false;
       }
   }
   ```

   即：编写一个类实现`DataSource`接口、重写`getConnection()`方法，在类中提供`driver`、`url`、`username`、`password`这4个核心的实例属性即可。

5. 将`JdbcTemplate`对象配置到Spring容器中即可：

   ```xml
   <?xml version="1.0" encoding="UTF-8"?>
   <beans xmlns="http://www.springframework.org/schema/beans"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd">
       <!-- 配置自己写的数据源 -->
       <bean id="myDataSource" class="com.powernode.spring6.jdbc.MyDataSource">
           <property name="driver" value="com.mysql.cj.jdbc.Driver"/>
           <property name="url" value="jdbc:mysql://localhost:3306/spring6"/>
           <property name="username" value="root"/>
           <property name="password" value="123456"/>
       </bean>
       <!-- 管理spring写好的JdbcTemplate类，通过这个类就能完成增删改查 -->
       <bean id="jdbcTemplate" class="org.springframework.jdbc.core.JdbcTemplate">
           <!-- 需要注入数据源，这是一定的。这里用我们自己的数据源 -->
           <property name="dataSource" ref="myDataSource"/>
       </bean>
   </beans>
   ```

这样就可以通过`JdbcTemplate`来完成增删改查了。

#### 增删改

增删改的SQL，调用的都是`update()`方法。

```java
@Test
public void testInsert(){
    // 获取JdbcTemplate对象
    ApplicationContext applicationContext = new ClassPathXmlApplicationContext("spring.xml");
    JdbcTemplate jdbcTemplate = applicationContext.getBean("jdbcTempleteBean", JdbcTemplate.class);
    // 执行插入操作
    // 注意：
    //update方法有两个参数：第1个参数是要执行的SQL语句（会有占位符），第2个参数是可变长参数，用于给占位符传值
    String sql = "insert into t_car values(null,?,?,?,?,?)";
    int count = jdbcTemplate.update(sql, "102", "奔驰", 32.00, "2021-09-22", "燃油车");//或直接传Object[]
    System.out.println("插入的记录条数：" + count);
}
```

```java
@Test
public void testDelete(){
    ApplicationContext applicationContext = new ClassPathXmlApplicationContext("spring.xml");
    JdbcTemplate jdbcTemplate = applicationContext.getBean("jdbcTempleteBean", JdbcTemplate.class);
    // 执行delete
    String sql = "delete from t_car where id = ?";
    int count = jdbcTemplate.update(sql, 1);
    System.out.println("删除了几条记录：" + count);
}
```

```java
@Test
public void testUpdate(){
    ApplicationContext applicationContext = new ClassPathXmlApplicationContext("spring.xml");
    JdbcTemplate jdbcTemplate = applicationContext.getBean("jdbcTempleteBean", JdbcTemplate.class);
    // 执行更新操作
    String sql = "update t_car set car_num=? where id=?";
    int count = jdbcTemplate.update(sql,  "1000", 2);
    System.out.println("更新的记录条数：" + count);
}
```

#### 查询一条数据

查询单条数据用的是`queryForObject()`方法。

```java
@Test
public void testSelectOne(){
    ApplicationContext applicationContext = new ClassPathXmlApplicationContext("spring.xml");
    JdbcTemplate jdbcTemplate = applicationContext.getBean("jdbcTempleteBean", JdbcTemplate.class);
    // 执行select
    String sql = "select * from t_car where id = ?";
    /* queryForObject方法的3个参数：
        参数1：sql语句
        参数2：Bean属性值和数据库记录行的映射对象BeanPropertyRowMapper。在构造方法中指定映射的java对象类型
        参数3：可变长参数，给sql的占位符传值
    */
    Car car = jdbcTemplate.queryForObject(sql, new BeanPropertyRowMapper<Car>(Car.class), 2);
    System.out.println(car);
}
```

#### 查值

查值调用的同样是`queryForObject()`方法。

```java
//查值
@Test
public void testSelectOneValue(){
    ApplicationContext applicationContext = new ClassPathXmlApplicationContext("spring.xml");
    JdbcTemplate jdbcTemplate = applicationContext.getBean("jdbcTempleteBean", JdbcTemplate.class);
    // 执行select
    String sql = "select count(*) from t_car";
    Integer count = jdbcTemplate.queryForObject(sql, int.class);//Integer.class也可以
    System.out.println("总记录条数：" + count);
}
```

#### 查询多条数据

查询多条数据用的是`query()`方法。

```java
@Test
public void testSelectAll(){
    ApplicationContext applicationContext = new ClassPathXmlApplicationContext("spring.xml");
    JdbcTemplate jdbcTemplate = applicationContext.getBean("jdbcTempleteBean", JdbcTemplate.class);
    // 执行select
    String sql = "select * from t_car";
    List<Car> cars = jdbcTemplate.query(sql, new BeanPropertyRowMapper<>(Car.class));
    System.out.println(cars);
}
```

#### 批量增删改

调用`batchUpdate()`方法进行批量操作。

```java
@Test
public void testAddBatch(){
    ApplicationContext applicationContext = new ClassPathXmlApplicationContext("spring.xml");
    JdbcTemplate jdbcTemplate = applicationContext.getBean("jdbcTempleteBean", JdbcTemplate.class);
    // 批量添加
    String sql = "insert into t_car values(null,?,?,?,?,?)";

    //用Object[]给一条记录的值封装起来，然后将多条记录装进List集合
    Object[] row1 = {"1111", "小米汽车", 29.8, "2024-04-22", "电动车"};
    Object[] row2 = {"1100", "大众汽车", 29.8, "2024-04-22", "电动车"};
    Object[] row3 = {"2100", "长安汽车", 29.8, "2024-04-22", "电动车"};
    List<Object[]> list = new ArrayList<>();
    list.add(row1);
    list.add(row2);
    list.add(row3);

    //第二个参数传进去list集合
    int[] count = jdbcTemplate.batchUpdate(sql, list);
    System.out.println(Arrays.toString(count));
}
```

#### 回调函数方式

回调函数方式可以可以控制更多JDBC的细节。

```java
@Test
public void testCallback(){
    // 获取JdbcTemplate对象
    ApplicationContext applicationContext = new ClassPathXmlApplicationContext("spring.xml");
    JdbcTemplate jdbcTemplate = applicationContext.getBean("jdbcTempleteBean", JdbcTemplate.class);
    String sql = "select * from t_car where id=?";

    //传进去一个PreparedStatementCallback的匿名内部类，在里面控制jdbc代码
    Car car = jdbcTemplate.execute(sql, new PreparedStatementCallback<Car>() {
        @Override
        public Car doInPreparedStatement(PreparedStatement ps) throws SQLException, DataAccessException {
            Car car = null;
            //从jdbc第3步，预编译sql语句对象之后，开始控制
            ps.setInt(1, 6);
            ResultSet rs = ps.executeQuery();
            if (rs.next()) {
                car = new Car(rs.getLong("id"),
                              rs.getString("car_num"),
                              rs.getString("brand"),
                              rs.getDouble("guide_price"),
                              rs.getString("produce_time"),
                              rs.getString("car_type"));
            }
            return car;
        }
    });
    System.out.println(car);
}
```

#### 使用德鲁伊连接池

我们自己写的链接池（数据源）功能太少了，接下来将它换成Druid链接池。

1. 引入依赖：

   ```xml
   <dependency>
       <groupId>com.alibaba</groupId>
       <artifactId>druid</artifactId>
       <version>1.2.16</version>
   </dependency>
   ```

2. 将链接池对象也一并纳入Spring容器的管理：

   ```xml
   <bean id="druidDataSource" class="com.alibaba.druid.pool.DruidDataSource">
       <property name="driverClassName" value="com.mysql.cj.jdbc.Driver"/>
       <property name="url" value="jdbc:mysql://localhost:3306/spring6"/>
       <property name="username" value="root"/>
       <property name="password" value="root"/>
   </bean>
   ```

## GoF之代理模式（数据代理）

代理模式是GoF23种设计模式之一，属于结构型设计模式。代理模式的作用是：为其他对象提供一种代理，以控制对这个对象的访问。在某些情况下，一个客户不想或者不能直接引用一个对象，此时可以通过一个称之为“代理”的第三者来实现间接引用。代理对象可以在客户端和目标对象之间起到中介的作用，并且可以通过代理对象去掉客户不应该看到的内容和服务或者添加客户需要的额外服务。 通过引入一个新的对象来实现对真实对象的操作或者将新的对象作为真实对象的一个替身，这种实现机制即为代理模式，通过引入代理对象来间接访问一个对象，这就是代理模式的模式动机。

代理模式中有一个非常重要的特点：**对于使用者来说，使用代理对象就像在使用目标对象一样。**

使用代理模式不但可以让目标受到保护，代码也可以得到复用。

#### 代理模式中的角色

- 代理类
- 目标类
- 代理类和目标类的公共接口（或公共父类）：用户在使用代理类时就像在使用目标类，不被用户所察觉，所以代理类和目标类要有共同的行为，也就是实现共同的接口（或父类）。

#### 代理模式的类图

![image-20240403184539287](./assets/image-20240403184539287.png)

#### 代理模式的使用场景

- 在程序中，对象A和对象B无法直接交互，目标需要被保护时
- 在程序中，功能需要增强时

代理模式在代码实现上，包括两种形式：静态代理和动态代理。我们先来看下静态代理。

#### 静态代理

现在有这样一个接口和实现类：

```java
public interface OrderService {
    // 生成订单
    void generate();
    // 查看订单详情
    void detail();
    // 修改订单
    void modify();
}
```

```java
public class OrderServiceImpl implements OrderService {
    public void generate() {
        //生成订单的具体代码
        xxx...
    }
    public void detail() {
        //查看订单的具体代码
        xxx...
    }
    public void modify() {
        //修改订单的具体代码
        xxx...
    }
}
```

项目已上线，并且运行正常，只是客户反馈系统有一些地方运行较慢，要求项目组对系统进行优化。于是项目负责人就下达了这个需求。首先需要搞清楚是哪些业务方法耗时较长，于是让我们统计每个业务方法所耗费的时长。如果是你，你该怎么做呢？

方案1：直接在源码中添加统计时长的代码，然后运行一遍看看耗费的时长。

这个肯定不行，项目运行的好好的，不能改代码。

方案2：编写一个子类继承`OrderServiceImpl`，在子类中重写每个方法，代码如下：

```java
package com.powernode.mall.service.impl;

public class OrderServiceImplSub extends OrderServiceImpl{
    public void generate() {
        long begin = System.currentTimeMillis();
        super.generate();
        long end = System.currentTimeMillis();
        System.out.println("耗时"+(end - begin)+"毫秒");
    }
    public void detail() {
        long begin = System.currentTimeMillis();
        super.detail();
        long end = System.currentTimeMillis();
        System.out.println("耗时"+(end - begin)+"毫秒");
    }
    public void modify() {
        long begin = System.currentTimeMillis();
        super.modify();
        long end = System.currentTimeMillis();
        System.out.println("耗时"+(end - begin)+"毫秒");
    }
}
```

这种通过继承来实现的方式虽然可以解决，但是存在两个问题：

1. 假设系统中有100个这样的业务类，需要提供100个子类，源代码要写太多了，类爆炸。
2. 由于采用了继承的方式，导致代码之间的耦合度较高。而且之前写好的，创建`OrderServiceImpl`对象的代码，都要修改为创建子类对象`OrderServiceImplSub`。这种方式也要改原来的代码，所以也不可取。

方案3：使用静态代理。新增一个代理类实现`OrderService`接口。

```java
public class OrderServiceProxy implements OrderService { // 代理对象
    // 目标对象
    private OrderService orderService;

    // 通过构造方法将目标对象传递给代理对象
    public OrderServiceProxy(OrderService orderService) {
        this.orderService = orderService;
    }

    public void generate() {
        long begin = System.currentTimeMillis();
        // 执行目标对象的目标方法
        orderService.generate();
        long end = System.currentTimeMillis();
        System.out.println("耗时"+(end - begin)+"毫秒");
    }
    public void detail() {
        long begin = System.currentTimeMillis();
        // 执行目标对象的目标方法
        orderService.detail();
        long end = System.currentTimeMillis();
        System.out.println("耗时"+(end - begin)+"毫秒");
    }
    public void modify() {
        long begin = System.currentTimeMillis();
        // 执行目标对象的目标方法
        orderService.modify();
        long end = System.currentTimeMillis();
        System.out.println("耗时"+(end - begin)+"毫秒");
    }
}
```

这种方式的优点：符合OCP开闭原则，并且由于采用的是关联关系（实现），所以程序的耦合度相比于继承要低很多。故该方案被推荐。

客户端程序：

```java
public class Client { //用户来使用代理模式
public static void main(String[] args) {
  // 创建目标对象
  OrderService target = new OrderServiceImpl();
  // 创建代理对象。将目标传给代理
  OrderService proxy = new OrderServiceProxy(target);
  // 调用代理对象的代理方法
  proxy.generate();
  proxy.modify();
  proxy.detail();
}
}
```

这就是静态代理。其中`OrderService`接口是代理类和目标类的公共父接口，`OrderServiceImpl`是目标类，`OrderServiceProxy`是代理类。

思考一下：如果系统中业务接口很多，一个接口要写一个代理类，显然工作量也很大，也会导致类爆炸。怎么解决这个问题？

通过动态代理就可以解决。因为在动态代理中可以在内存中动态的为我们生成代理类的字节码。代理类不需要我们写了，类爆炸解决了。而且代码只需要写一次，代码也会得到复用，不需要大量的工作。

#### 动态代理

在程序运行阶段，在内存中动态生成代理类，去完成动态代理。动态代理是为了减少代理类的源代码数量，解决代码复用的问题。
常见的，可以在程序运行时，在内存中动态生成类可以用反射机制，不过麻烦。常用的动态代理的类库有：

- JDK提供的动态代理技术：**只能代理接口**。底层基于Java的反射机制来实现的。
- CGLIB提供的动态代理技术：CGLib(Code Generation Library)是一个开源项目。是一个强大的，高性能，高质量的Code生成类库，它可以在运行期扩展Java类与实现Java接口。它既可以代理接口，又可以代理类，底层是通过继承的方式实现的。性能比JDK的动态代理要好。（底层有一个小而快的字节码处理框架ASM）
- Javassist提供的动态代理技术：Javassist是一个开源的分析、编辑和创建Java字节码的类库。是由东京工业大学的数学和计算机科学系的Shigeru Chiba （千叶 滋）所创建的。它已加入了开放源代码JBoss 应用服务器项目，通过使用Javassist对字节码操作为JBoss实现动态"AOP"框架。它同样支持代理接口和类。

接下来我们还用上面的目标类`OrderServiceImpl`和公共父接口`OrderService`，看下如何通过CGLib和JDK来实现动态代理。Spring的AOP底层就是基于CGLib和JDK的动态代理实现的（根据目标类是否实现了接口，来决定使用哪种方式）。

##### JDK的动态代理（只能代理接口）

之前我们写静态代理的时候，除了目标类和公共接口，还写了代理类`OrderServiceProxy`。但是现在我们不需要写代理类的代码了，这个类我们通过JDK提供的动态代理、在程序运行时生成。

直接写客户端程序来使用JDK的动态代理：

```java
public class Client {
    public static void main(String[] args) {
        // 1、创建目标对象
        OrderService target = new OrderServiceImpl();
        // 2、创建代理类对象。用java.lang.reflect包下的Proxy类的静态方法来动态生成代理类
        OrderService orderServiceProxy = Proxy.newProxyInstance(target.getClass().getClassLoader(),target.getClass().getInterfaces(),调用处理器对象);
        // 3、调用代理对象的代理方法
        orderServiceProxy.detail();
        orderServiceProxy.modify();
        orderServiceProxy.generate();
    }
}
```

`java.lang.reflect.Proxy`是JDK原生提供的一个类。通过这个`Proxy`类可以在运行时动态生成代理类。关于`newProxyInstance()`的参数：

- 参数1：创建该代理类所使用的类加载器。通过反射机制来动态生成类、需要依赖Java的类加载器来完成，所以要指定类加载器。
- 参数2：目标类和代理类的公共父接口（数组）。代理类和目标类需要实现相同的父接口、来完成相同的行为，所以要指定代理类需要实现哪些接口。
- 参数3：**调用处理器（`java.lang.reflect.InvocationHandler`）**。由于代理类中的增强代码需要我们自己写，因此我们需要编写一个类实现该接口、在里面去写增强代码。**之后生成的代理对象，在每次调用代理方法时，实际上是调用的该接口的`invoke()`方法，并将目标对象的方法和参数传了进去。然后`invoke()`中就可以通过反射机制去调用目标对象的目标方法，此时可以在前后加上自定义的增强代码**。

所以接下来我们写一个`java.lang.reflect.InvocationHandler`接口的实现类，实现接口中的`invoke()`方法就行了：

```java
public class TimerInvocationHandler implements InvocationHandler {
    public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
        return null;
    }
}
```

`invoke()`方法有3个参数：

- 参数1：`Object proxy`。代理对象，就是上面的`orderServiceProxy`。设计这个参数是为了后期的方便，如果想在`invoke()`方法中使用代理对象的话，就通过这个参数来获取。
- 参数2：`Method method`。目标对象的目标方法。
- 参数3：`Object[] args`。目标方法的参数。

我们将来肯定是在`invoke()`中调用“目标方法”的，但是要用反射机制调用目标对象的目标方法的话，需要“目标对象”的存在，“目标对象”从哪儿来呢？

我们可以给`TimerInvocationHandler`提供一个实例属性用于保存这个“目标对象”，通过构造器来给属性赋值：

```java
public class TimerInvocationHandler implements InvocationHandler {
    // 目标对象
    private Object target;
    // 通过构造方法来传目标对象
    public TimerInvocationHandler(Object target) {
        this.target = target;
    }
    public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
        return null;
    }
}
```

有了目标对象，我们就可以在`invoke()`中调用目标方法来完成代码的增强了：

```java
public class TimerInvocationHandler implements InvocationHandler {
    // 目标对象
    private Object target;
    // 通过构造方法来传目标对象
    public TimerInvocationHandler(Object target) {
        this.target = target;
    }
    //这个invoke方法在每次调用代理对象的代理方法时，都会调用invoke方法并将目标对象的目标方法作为参数传进去
    public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
        // ---------前增强------------
        long begin = System.currentTimeMillis();
        // 调用目标对象的目标方法
        Object retValue = method.invoke(target, args);
        // ---------后增强------------
        long end = System.currentTimeMillis();
        System.out.println("耗时"+(end - begin)+"毫秒");
        // 目标方法的执行结果在这里返回，否则代理方法将没有返回结果
        return retValue;
    }
}
```

> 注意：`invoke()`中要返回目标方法的执行结果，否则代理方法将没有返回结果。

接下来写客户端程序来测试JDK的动态代理：

```java
public class Client {
    public static void main(String[] args) {
        // 创建目标对象
        OrderService target = new OrderServiceImpl();
        // 创建代理对象
        OrderService orderServiceProxy = (OrderService) Proxy.newProxyInstance(target.getClass().getClassLoader(),target.getClass().getInterfaces(),new TimerInvocationHandler(target));
		//在每次调用代理方法时，实际上是调用的接口的`invoke()`方法，并将代理方法名和参数传了进去，然后invoke中就可以通过反射机制去调用目标对象的目标方法，并在前后加上自定义的增强代码
        orderServiceProxy.detail();
        orderServiceProxy.modify();
        orderServiceProxy.generate();
    }
}
```

我们可以看到，不管有多少个目标接口和目标类，增强代码只需要在`TimerInvocationHandler`中写一次，代码得到了复用。

##### CGLib动态代理

CGLib既可以代理接口，又可以代理类，底层采用继承（方案2）的方式实现。所以**被CGLib代理的类不能被final修饰**。

> 在JDK 9之后，Java引入了一个新特性叫做“模块化系统”，通过该特性，Java实现了更加严格的访问控制，以提高Java应用程序的安全性和稳定性。解决方法：此时需要配置两个参数，虚拟机参数和环境变量参数，分别是（类似于Javassist）：
>
> ```tex
> # 虚拟机参数
> --add-opens java.base/java.lang=ALL-UNNAMED
> # 环境变量参数
> --add-opens java.base/sun.net.util=ALL-UNNAMED
> ```

这次我们使用CGLib进行动态代理。

1. 使用第三方的工具，首先需要引入依赖包：

   ```xml
   <dependency>
       <groupId>cglib</groupId>
       <artifactId>cglib</artifactId>
       <version>3.3.0</version>
   </dependency>
   ```

2. CGLib不需要目标接口也可以实现代理。将公共接口删掉，直接写客户端程序：

   ```java
   public class Client {
       public static void main(String[] args) {
           // 创建字节码增强器
           Enhancer enhancer = new Enhancer();
           // 告诉cglib要继承哪个类
           enhancer.setSuperclass(OrderServiceImpl.class);
           // 设置回调接口
           enhancer.setCallback(方法拦截器对象);
           // 动态生成代理类对象
           OrderServiceImpl orderServiceProxy = (OrderServiceImpl)enhancer.create();
   
           // 调用代理对象的代理方法。
           orderServiceProxy.login();
           orderServiceProxy.logout();
       }
   }
   ```
   
   类似JDK的动态代理，CGLib中需要提供一个`net.sf.cglib.proxy.MethodInterceptor`接口的实现类对象，重写`intercept()`方法，在其中写增强代码。该方法有4个参数：
   
   - 参数1：目标对象（相比JDK的`invoke()`，这里直接提供了目标对象，可以直接用）
   - 参数2：目标方法
   - 参数3：目标方法的参数
   - 参数4：代理方法（相比JDK的`invoke()`，这里没有提供代理对象，但是提供了代理方法）
   
   `intercept()`中编写增强代码：
   
   ```java
   public class TimerMethodInterceptor implements MethodInterceptor {
       public Object intercept(Object target, Method method, Object[] objects, MethodProxy methodProxy) throws Throwable {
           // 前增强
           long begin = System.currentTimeMillis();
           // 调用目标
           Object retValue = methodProxy.invokeSuper(target, objects)
           // 或这种方式，不过推荐用上面的方式
           //Object retValue = method.invoke(target, objects);
           // 后增强
           long end = System.currentTimeMillis();
           System.out.println("耗时" + (end - begin) + "毫秒");
           // 返回目标方法的执行结果
           return retValue;
       }
   }
   ```
   
   > 注意：`intercept()`中要返回目标方法的执行结果，否则代理方法将没有返回结果。
   
   最后将客户端程序中的【方法拦截器对象】替换为`new TimerMethodInterceptor()`即可。

------

