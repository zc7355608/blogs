## 关于MyBatis的配置文件

MyBatis的核心配置文件使用的是DTD约束，文件的根标签是`<configuration>`，配置都在根标签中进行配置。

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE configuration
        PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
        "http://mybatis.org/dtd/mybatis-3-config.dtd">
<configuration>
    <environments default="test">
        <environment id="test">
            <transactionManager type="JDBC"/>
            <dataSource type="POOLED">
                <property name="driver" value="com.mysql.cj.jdbc.Driver"/>
                <property name="url" value="jdbc:mysql://localhost:3306/powernode"/>
                <property name="username" value="root"/>
                <property name="password" value="root"/>
            </dataSource>
        </environment>
    </environments>
    <mappers>
        <mapper resource="CarMapper.xml"/>
    </mappers>
</configuration>
```

接下来介绍Mybatis的核心配置文件：

- `<environments>`环境标签，里面可以用`<environment>`来配置多个数据库环境。
  - `default`：表示默认使用的是哪个环境（哪个数据库），值是环境标签`<environment>`的`ID`。也可以在`SqlSessionFactoryBuilder`对象的`build(file, envId)`方法解析配置文件时，用第2个参数指定使用的环境ID。

- `<environment>`标签配置具体的数据库环境。其中主要包括：**事务管理器**和**数据源**的配置。一个`SqlSessionFactory`对应一个数据库，一个数据库对应一个`<environment>`环境。

  - `<transactionManager>`标签用于配置该数据库环境的事务管理器，通过`type`属性指定事务管理器的类型，可选值两个：

    - **JDBC**：使用JDBC原生的事务管理机制。底层通过`conn.setAutoCommit(false);`关闭了全局的自动提交，所以需要手动提交`sqlSession.commit();`

      > 注意：如果配置了JDBC来管理事务，那么就不要写`sqlSessionFactory.openSession(true)`了。

    - **MANAGED（默认）**：交给第三方容器（如Spring）来管理事务，MyBatis不管了。此时如果没有第三方来管理，那么事务就处于没人管的状态，默认**执行一条DML语句就提交一次**。

      > 注意：如果你正在使用 Spring + MyBatis，则没有必要配置事务管理器，因为Spring会使用自带的事务管理器来覆盖Mybatis中的配置。

  - `<dataSource>`标签用于指定**数据源**，也就是连接数据库的信息。`type`属性的值可以是**全限定类名**和**预定义别名**两种写法。如果是全限定类名，那么该类必须实现`javax.sql.DataSource`接口；如果是预定义别名，那么该别名必须在`<typeAlias>`别名标签中进行配置；并且 MyBatis 提供了3种内置的数据源类型，即预定义别名，可以直接使用：

    - **UNPOOLED**：不使用数据库连接池技术，每一次`openSession()`时就去创建一个新的`Connection`连接对象。

    - **POOLED**：使用Mybatis自带的数据库连接池，`openSession()`就是从该连接池中获取链接，关闭时将连接还给连接池而不是关闭`Connection`连接对象。
    
    - **JNDI**：MyBatis 不会自己创建连接，而是从 JNDI 服务（如 Tomcat 等应用服务器）中查找现成的 `DataSource` 来使用。这种方式依赖外部容器环境，在独立的 Java 应用或普通 Spring Boot 项目中通常不可用。
    
      > JNDI主要用在**企业内网、由专门的运维团队管理 Tomcat/WebLogic 等容器的环境**中，也就是最终项目打包为`war`包的那种项目。（注意：只有Web的`war`项目中才可以设置为JNDI）
    
      > TIP：
      >
      > 在 Spring Boot 集成 MyBatis 时（`jar`包应用），你**通常不会**去写 `type="某个DataSource的实现类"` 这种配置。核心原因是：**数据源对象的创建和管理权，已经从 MyBatis 转移到了 Spring Boot**。MyBatis 不再自己“造”数据源，而是直接“用” Spring 给它的那个。
      >
      > 在 Spring Boot 里，分工变了：
      >
      > 1. **Spring Boot 负责创建 `DataSource`**：只要你引入了 `mybatis-spring-boot-starter`，它就会自动触发 Spring Boot 的 JDBC 自动配置。你只需要在 `application.yml` 里提供 `spring.datasource.url`、`username`、`password` 等信息，Spring Boot 就会自动帮你构建好一个 `DataSource` Bean（默认是 HikariCP）。
      > 2. **MyBatis 负责使用 `DataSource`**：MyBatis 的 Spring 集成模块（`mybatis-spring`）会自动从 Spring 容器里找到那个现成的 `DataSource` Bean，用它来创建 `SqlSessionFactory`，进而执行 SQL。
      >
      > 因此Spring Boot中根本不需要配置任何的`<dataSource type="xx">`，甚至连Mybatis的核心配置文件都不需要。
      >
      > MyBatis 官方文档特别强调：在 Spring 环境下，这个配置文件里**不要**再写 `<environments>`、`<dataSource>` 或 `<transactionManager>` 了，因为这些已经全权交给了 Spring 管理，MyBatis 会忽略它们。
    
    `<dataSource>`内部的`<property>`标签通过`name`和`value`属性来进行数据源的配置。根据`type`值的不同，内部`property`标签的`name`属性可以有不同的值。不过通常都有`driver`、`url`、`username`、`password`。

- `<mappers>`标签用于配置多个SQL映射文件的位置。通过配置不同的属性，用不同的方式来引入Mapper文件。

  - `resource`属性：表示该文件从类路径下开始找，是一个相对URL，使用用 `/` 作为分隔符。
  - `url`属性（不推荐）：值是一个使用`file://`协议的计算机本地的绝对路径。注意：绝对路径前要加上`file://绝对路径`，例如：`file:///d:/CarMapper.xml`。因为无论哪种操作系统，采用的文件协议都是`file://`协议。

  *mapper中还有其他属性值，后面再说*

我们学习Mybatis的过程中，就用它自带的连接池即可。此时`<property>`标签中的`name`属性就可以这样写：（*其他的连接池这些也都能设置，可能名字略微不同而已*）

```xml
<dataSource type="POOLED">
    <property name="driver" value="com.mysql.cj.jdbc.Driver" />
    <property name="url" value="jdbc:mysql://localhost:3306/test" />
    <property name="username" value="root" />
    <property name="password" value="a123456789" />
    <!-- 除了以上4个基本的之外，name属性还可以这样写 -->
    <!-- 池中最多的存活的连接数量，就是连接池的链接数量。默认值10 -->
    <property name="poolMaximumActiveConnections" value="3" />
    <!-- 池中最多的空闲连接数量。默认值5 -->
    <property name="poolMaximumIdleConnections" value="1" />
    <!-- 强行回归池的时间。默认值20秒 -->
    <property name="poolMaximumCheckoutTime" value="20000" />
    <!-- 当无法获取到空闲连接时，每隔20秒打印一次日志并重新获取链接，避免因代码配置有误，导致傻等 -->
    <property name="poolTimeToWait" value="20000" />
</dataSource>
```

当然，还有其他属性。对于连接池来说，以上几个属性比较重要。

MyBatis配置文件中可以引入外部的`properties`属性配置文件，通过`<properties>`标签：

```xml
<properties resource="jdbc.properties">
    <property name="jdbc.username" value="root"/>
    <property name="jdbc.password" value="a123456789"/>
</properties>
```

`<properties>`标签的属性和`<mapper>`类似，`resource`是类路径引入，`url`是绝对路径引入。

`<properties>`标签里面可以继续通过`<property>`标签来配置`.properties`文件中没有的配置项。

这些配置引入后，Mybatis核心配置文件中的其他地方就可以通过`${key}`来进行引用了。

## MyBatis对象的作用域

- ##### `SqlSessionFactoryBuilder`：

  这个类可以被实例化、使用和丢弃，一旦用它创建过了`SqlSessionFactory`后，`SqlSessionFactoryBuilder`就不再需要了，我们就是用下它来解析核心配置文件而已。因此`SqlSessionFactoryBuilder`对象的最佳作用域是局部作用域。如果还需要解析xml配置文件，你可以重新创建多个`SqlSessionFactoryBuilder`对象。它底层是dom方式解析的xml，所以最好还是不要一直保留着它，以保证所有的XML解析资源可以被释放给更重要的事情。

- ##### SqlSessionFactory：

  `SqlSessionFactory`一旦被创建就应该在应用的运行期间一直存在，没有任何理由丢弃它或重新创建另一个实例。该对象在运行期间不要重复创建多次，多次重建`SqlSessionFactory`被视为一种代码“坏习惯”。因此`SqlSessionFactory`的最佳作用域是“应用域”。比如，我们通过使用单例模式或者静态单例模式来保证该对象只能被创建一个。一个`SqlSessionFactory`对象就对应了一个数据库，一个数据库对应一个`<environment>`环境，所以它就代表了一个数据库环境。

- ##### SqlSession：

  每个线程都应该有它自己的 `SqlSession` 实例。**`SqlSession` 的实例不是线程安全的**，因此是不能被共享的，所以它的最佳的作用域是请求或方法作用域。绝对不能将 `SqlSession` 的实例作为类的静态或实例成员，因为方法区和和只有一个，多线程环境下会存在线程安全问题。也绝不能将 `SqlSession` 实例的引用放在任何类型的托管作用域中，比如 Servlet 框架中的 `HttpSession`会话域中。可以将它放在类似于 `ThreadLocal` 容器中，同一个线程共享一个`SqlSession`。如果你现在正在使用一种 Web 框架，你可以将 `SqlSession` 放在一个和 HTTP 请求域中。换句话说，每次收到 HTTP 请求，就可以打开一个`SqlSession`，返回一个响应后，就关闭它。这个关闭操作很重要，为了确保每次都能执行关闭操作，你应该把这个关闭操作放到 `finally` 代码块中。可以这样关闭`SqlSession`对象：
  
  ```java
  try (SqlSession session = sqlSessionFactory.openSession()) {
  	// 你的应用逻辑代码
  }
  ```

## Mybatis中的接口代理机制

在我们业务开发中，我们经常会写这样的`XxxMapperImpl`这样的DAO层实现类：

```java
public class CarMapperImpl implements CarMapper {
    @Override
    public Car selectById(Integer id) {
        SqlSession sqlSession = SqlSessionUtil.openSession();
        Car car = sqlSession.selectOne("selectById", id);
        sqlSession.close();
        return car;
    }

    @Override
    public int update(Car car) {
        SqlSession sqlSession = SqlSessionUtil.openSession();
        int count = sqlSession.update("update", car);
        sqlSession.commit();
        sqlSession.close();
        return count;
    }
}
```

我们知道，DAO层实现类的代码逻辑是和业务之间没有任何关系。而且这个DAO实现类中的方法，代码很固定。任何DAO层实现类，只要确定了DAO接口、DAO实现类中调用哪个SQL、写法基本就确定了。那么这种固定的DAO层实现类能不能让MyBatis自动生成呢？

当然可以。但是使用MyBatis自动生成DAO实现类这个功能之前，先来看一下能不能通过Javassist来自己实现这个功能。

#### 使用Javassist实现DAO的代理类

**Javassist**（Java Programming Assistant）是一个开源的 Java 字节码分析、编辑和创建类库。它由日本东京工业大学数学与计算机科学系的千叶滋（Shigeru Chiba）创建，后来加入 JBoss 开源应用服务器项目，并为其实现了动态 AOP（面向切面编程）框架。许多主流开源框架（如 Hibernate、Dubbo 等）在其底层都曾使用过 Javassist 来进行动态字节码操作。

Javassist 允许开发者在 JVM 运行时动态定义新类或修改已有的类文件。它最大的优势在于**使用门槛低**——开发者无需深入了解 JVM 的底层指令集和栈操作规范，就可以像写普通 Java 代码一样直接插入代码片段或修改类结构。

在 Javassist 中：

- 每个需要编辑的类都对应一个 `CtClass`（Compile-Time Class，编译时类）实例。
- 所有的 `CtClass` 对象都存放在 **`ClassPool`**（类池）中，它是一个用来管理 `CtClass` 的容器。
- `CtClass` 包含了 `CtField`（对应类的字段）和 `CtMethod`（对应类的方法）等对象。通过操作这些对象，可以轻松实现新增字段、修改方法体等动态操作。

> MyBatis 在底层主要有两处地方用到了动态代理：第一处是为 **Mapper 接口**生成代理对象，让开发者能够面向接口操作数据库，这部分固定使用 **JDK 动态代理**；第二处是在查询结果需要懒加载（延迟加载）时，为目标实体类创建代理子类，这部分默认使用 **Javassist**。至于 MyBatis 为何还引入了 **CGLIB**，其实是为了在实现懒加载时，让开发者能够在 Javassist 和 CGLIB 这两种字节码代理方式之间灵活切换。
>
> MyBatis 的懒加载代理工厂，在 **3.3.0 之前默认用 CGLIB**，**3.3.0 之后默认改用 Javassist**，并且 Javassist 被直接内嵌进了 MyBatis 本体，不需要额外加依赖。
>
> CGLIB 仍然保留，是为了让**那些因为某些原因（比如兼容旧项目）想继续用 CGLIB 的人**，可以在配置里手动把 `proxyFactory` 切回 CGLIB。从 **3.5.10 开始，`CglibProxyFactory` 已被标记为废弃**，官方推荐使用 Javassist。

javassist使用方式：（CGLIB后面学习spring时也会介绍）

1. 要使用javassist，首先引入jar包依赖：（Mybatis中内置了javassist的jar包，所以如果有Mybatis也可以不引入该依赖）

   ```xml
   <dependency>
       <groupId>org.javassist</groupId>
       <artifactId>javassist</artifactId>
       <version>3.29.1-GA</version>
   </dependency>
   ```

2. Javassist示例代码：

   ```java
   public class JavassistTest {
       /**
        * 这是一个使用javassist依赖，在内存中动态生成class字节码执行的例子
        */
       @Test
       public void testJavassist() throws Exception {
           // 获取类池（生成类的）
           ClassPool pool = ClassPool.getDefault();
           // 通过类池创建一个空类
           CtClass ctClass = pool.makeClass("com.itheima.javassist.Test");
   
           // 给空类加一个属性name
           CtField nameField = new CtField(pool.get("java.lang.String"), "name", ctClass);
           // 设置name属性的访问权限为private
           nameField.setModifiers(Modifier.PRIVATE);
           // 设置初始值并将属性加到空类中
           ctClass.addField(nameField, CtField.Initializer.constant("zs"));
   
           // 给name属性生成并加上 getter、setter
           ctClass.addMethod(CtNewMethod.setter("setName", nameField));
           ctClass.addMethod(CtNewMethod.getter("getName", nameField));
   
           // 创建printName()方法；参数是：1.返回值类型 2.方法名 3.形式参数列表 4.所属类
               //造方法也可以直接自己写所有的代码：CtMethod.make("方法的所有代码", ctClass);
           CtMethod ctMethod = new CtMethod(CtClass.voidType, "printName", new CtClass[]{}, ctClass);
           // 设置方法的修饰符列表
           ctMethod.setModifiers(Modifier.PUBLIC);
           // 设置方法体
           ctMethod.setBody("{System.out.println(name);}");
           // 将方法加到类上
           ctClass.addMethod(ctMethod);
   
   
           // 添加无参构造
           CtConstructor cons = new CtConstructor(new CtClass[]{}, ctClass);
           cons.setBody("{}");
           ctClass.addConstructor(cons);
   
           // 添加有参构造
           cons = new CtConstructor(new CtClass[]{pool.get("java.lang.String")}, ctClass);
           // $0就是this，$1,$2,$3... 代表方法的实参
           cons.setBody("{$0.name = $1;}");
           ctClass.addConstructor(cons);
   
           //这里会将这个运行时创建的类编译为.class文件
           ctClass.writeFile("./");
           /**
            * 需要注意的是 ClassPool 会在内存中维护所有被它创建过的 CtClass，当 CtClass 数量过多时，
            * 会占用大量的内存，API中给出的解决方案是：有意识的调用CtClass的detach()方法以释放内存。
            */
   
           // toClass：通过类加载器加载该CtClass
           Class<?> clazz = ctClass.toClass();
   //        通过反射创建该类对象并执行方法
           Object obj = clazz.newInstance();
           Method printName = clazz.getDeclaredMethod("printName");
           printName.invoke(obj);
       }
   }
   ```

   > 注意：第一次执行会出现问题，这是因为JDK版本过高导致的。在JDK 9之后，Java引入了一个新特性叫做“模块化系统”，通过该特性，Java实现了更加严格的访问控制，以提高Java应用程序的安全性和稳定性。解决方法：此时需要配置两个参数，虚拟机参数和环境变量参数，分别是：
   >
   > ```tex
   > # 虚拟机参数
   > --add-opens java.base/java.lang=ALL-UNNAMED
   > # 环境变量参数
   > --add-opens java.base/sun.net.util=ALL-UNNAMED
   > ```

了解了Javassist之后，接下来才是重头戏，我们通过Javassist来动态生成Dao实现类。有了它就不再写Dao类了，只写接口就行。

使用Javassist生成MapperImpl类：

```java
public class GenerateDao {
    public static Object getMapper(SqlSession sqlSession, Class daoInterface) {
        Object ret = null;
//        创建类池，通过类池来造Mapper实现类
        ClassPool pool = ClassPool.getDefault();
//        造一个CarMapperImpl实现类；此时需要知道你给哪个接口造实现类吧，所以需要将接口作为参数传进来
        CtClass ctClass = pool.makeClass(daoInterface.getPackageName() + ".impl." + daoInterface.getSimpleName() + "Impl");
//        让CarMapperImpl实现CarMapper接口
        CtClass ctInterface = pool.makeClass(daoInterface.getName());
        ctClass.addInterface(ctInterface);
//        让CarMapperImpl实现接口的所有方法，否则运行就出问题了
        Method[] methods = daoInterface.getDeclaredMethods();
        Arrays.stream(methods).forEach(method -> {
            StringBuilder methodStr = new StringBuilder();
            //方法的修饰符列表
            methodStr.append("public ");
            String returnTypeName = method.getReturnType().getName();
            //方法的返回值类型
            methodStr.append(returnTypeName);
            methodStr.append(" ");
            //方法名
            String methodName = method.getName();
            methodStr.append(methodName);
            methodStr.append("(");
            //方法的形参
            Class<?>[] parameterTypes = method.getParameterTypes();
            for (int i = 0; i < parameterTypes.length; i++) {
                methodStr.append(parameterTypes[i].getName());
                methodStr.append(" arg");
                methodStr.append(i);
                if (i != parameterTypes.length - 1) {
                    methodStr.append(",");
                }
            }
            methodStr.append("){");
            /**
             * 方法体当中的代码怎么写？我们来看下CarMapperImpl类是怎么写的；我们发现：
             *      第一行是固定的【SqlSession sqlSession = SqlSessionUtil.openSession();】
             *      一定要写全名，否则还得导包啥的；
             */
            methodStr.append("org.apache.ibatis.session.SqlSession sqlSession = com.itheima.utils.SqlSessionUtil.openSession();");
            /**
             * 接下来就不同了，每个方法会对应不同的sql语句，根据sql语句的标签类型来执行selectOne或insert等方法；
             * 也就是说，不同方法对应的sqlId，决定了该方法的方法名是怎样的，所以需要获取，该方法对应的sqlId。
             * sqlId怎么获取呢？一个方法对应一个sql，将来哪个方法中调用哪个mapper文件的哪个sql，这个对应关系是
             * 程序员到时候随意指定的，都不固定那怎么办？所以要制定规范来解决这个问题：（要想让我给你自动生成Mapper实现类，就要遵循我的规范）
             * 一张表对应一个XxxMapper.xml文件，也对应一个Mapper接口和MapperImpl实现类；Mapper文件中的每个sql
             * 都会一一对应在Mapper实现类中的不同方法上，通过不同方法的调用去完成sql的执行。
             * 所以Mybatis规定：要让我们自动生成的MapperImpl实现类，以后namespace和sqlId不能随便写了，
             * 既然它们是一一对应的关系：一个namespace对应一个Mapper接口、一个sql对应Mapper接口中的一个方法。所以规定：
             * namespace必须和Mapper接口全名保持一致；sqlId必须和Mapper接口中的方法名保持一致；
             * 这样一但我们遵循了这样的规范，以后实现类不用写了，接口写好，sql写好，名字之间保持一致，实现类代码MyBatis帮我们自动补全。
             * (注意：namespace必须和接口全名保持一致；sqlId必须和接口中的方法名保持一致)
             */
            //sqlId就有了
            String sqlId = daoInterface.getName() + "." + methodName;
            // 根据sqlId来获取对应的sql标签，需要用SqlSession对象来拿到Mapper文件的内容
            String sqlCommondTypeName = sqlSession.getConfiguration().getMappedStatement(sqlId).getSqlCommandType().name();
                //如果是<SELECT>标签，那么执行selectOne()方法；目前只简单写一个查询一条的，参数也只接收一个
            if ("SELECT".equals(sqlCommondTypeName)) {//这里的obj的类型必须要强转，泛型机制只能在编译时，而javassist生成的是class文件
                methodStr.append(returnTypeName +" obj = (com.itheima.pojo.Car)sqlSession.selectOne(\"" + sqlId + "\", arg0);");
                methodStr.append("sqlSession.close();");
                methodStr.append("return obj;");
                //如果是<UPDATE>标签，执行update方法
            } else if ("UPDATE".equals(sqlCommondTypeName)) {
                methodStr.append("int count = sqlSession.update(\"" + sqlId + "\", arg0);");
                methodStr.append("sqlSession.commit();sqlSession.close();");
                methodStr.append("return count;");
            }
            methodStr.append("}");
            //方法体拼接完成
//            System.out.println(methodStr);
/*
public int update(com.itheima.pojo.Car arg0){
    org.apache.ibatis.session.SqlSession sqlSession = com.ithemia.utils.SqlSessionUtil.openSession();
    int count = sqlSession.update("com.itheima.dao.CarMapper.update", arg0);
    return count;
}
public com.itheima.pojo.Car selectById(java.lang.Integer arg0){
    org.apache.ibatis.session.SqlSession sqlSession = com.ithemia.utils.SqlSessionUtil.openSession();
    com.itheima.pojo.Car obj = sqlSession.selectOne("com.itheima.dao.CarMapper.selectById", arg0);
    return obj;
}
 */
            try {
                // 将方法造出来
                CtMethod ctMethod = CtMethod.make(methodStr.toString(), ctClass);
                // 将方法加上去
                ctClass.addMethod(ctMethod);
            } catch (CannotCompileException e) {
                throw new RuntimeException(e);
            }
        });
        //方法的字节码弄好了

        try{
            // 方法字节码装进jvm
            Class<?> aClass = ctClass.toClass();
            ret = aClass.newInstance();
        }catch (Exception e){
            e.printStackTrace();
        }
        return ret;
    }
}
```

测试写的javassist动态代理Mapper实现类的好不好用：

```java
public class CarMapperTest {
//    CarMapper carMapper = new CarMapperImpl();
    CarMapper carMapper = (CarMapper)GenerateDao.getMapper(SqlSessionUtil.openSession(), CarMapper.class);
    @Test
    public void testSelectById(){
        Car car = carMapper.selectById(1L);
        System.out.println(car);
    }
    @Test
    public void testUpdate(){
        int rows = carMapper.update(new Car(3L, "1110", "红旗", 32.8, "2023-09-21", "燃油车"));
        System.out.println(rows);
    }
}
```

注意此时dao.impl包下并没有实现类：

![image-20240328233426536](./assets/image-20240328233426536.png)

执行结果：

![image-20240328233506415](./assets/image-20240328233506415.png)

![image-20240328233532057](./assets/image-20240328233532057.png)

没问题，确实好用。总结一下重点：

我们知道：一张表对应一个`XxxMapper.xml`文件，也对应一个`Mapper`接口和`MapperImpl`实现类；`Mapper`文件中的每个SQL，都会一一对应`Mapper`实现类中的不同方法，通过不同方法去调用不同的SQL完成数据的增删改查。

但Mapper实现类中的方法，和Mapper文件中的sql语句，之间的对应关系是不确定的，是程序员写实现类的时候随意指定的。所以要让Mybatis自动生成`MapperImpl`实现类，就得告诉它`Mapper`接口中的哪个方法，对应要执行哪个SQL语句，让Mapper接口的方法和SQL语句一一对应起来。所以Mybatis规定：以后`namespace`和`sqlId`不能随便写了，既然它们是一一对应的关系，一个`namespace`（Mapper文件）一一对应一个`Mapper`接口，Mapper文件中的一个SQL对应`Mapper`接口中的一个方法。所以：`namespace`必须和`Mapper`接口全名保持一致，`sqlId`必须和`Mapper`接口中的方法名保持一致。

这样我们只要遵循了这个规范，我们的SQL语句就和`Mapper`接口的方法实现了一一对应，Mybatis就知道了接口的实现类去执行哪个SQL可以实现对应的功能。以后很固定的`Mapper`实现类代码就不用自己写了。程序员将接口写好，SQL写好，名字之间对应起来，实现类MyBatis帮我们自动写了，也就能通过`SqlSession`对象去执行对应的SQL了。

重点：**`namespace`必须和`Mapper`接口全名保持一致、`sqlId`必须和接口中的方法名保持一致**。

#### MyBatis中接口代理机制

好消息！！！其实以上javassist自动生成Mapper实现类的代码，Mybatis内部已经实现了，直接通过`sqlSession.getMapper(Mapper.class)`传一个`Mapper`接口即可获取`Mapper`接口的代理类：

```java
// 将来这个mapper对象会交给Spring容器管理，这行代码也不用写了
CarMapper carMapper = sqlSession.getMapper(CarMapper.class);
// 直接调用接口中的方法即可，底层实现类还是调用的Sqlsession对象的方法
carMapper.add();
carMapper.delete();
carMapper.select();
```

我们用javassist写`GenerateDao`时用到了`SqlSession`和`Mapper`接口，所以上面也需要它俩才能生成`Mapper`实现类。

以后我们只需要写好`Mapper`接口和SQL语句，然后获取`sqlSession`对象，调用它的`getMapper(CarMapper.class)`传进去一个接口，就能够直接调用接口方法来完成表的增删改查了。这就是MyBatis中的接口代理机制。

## MyBatis小技巧

1. ##### typeAliases：

   - Mapper文件中的`parameterType`参数类型和`resultType`结果类型还得写全名，能不能只写简类名呢？

     可以通过在`mybatis-config.xml`中配置`<typeAliases>`标签来给类型起别名，如：

     ```xml
     <typeAliases>
     		<!-- typeAlias可以写多个，type属性指定类型；alias属性指定别名，省略的话默认别名就是简类名Car，不分大小写 -->
     		<typeAlias type="com.itheima.pojo.Car" alias="Car"/>
     </typeAliases>
     ```

     > `type`属性指定类型；`alias`属性指定别名，`alias`属性省略的话默认别名就是简类名`car`。但 MyBatis 的别名注册表在解析时通常是**大小写不敏感**的。

   - 如果一个包下的类太多，每个类都要起别名，会导致`<typeAlias>`标签太多，此时可以用`<package>`包标签的方式，指定包名，该包下的所有类都自动起别名，别名就是简类名，不分大小写。如：

     ```xml
     <typeAliases>
     	<package name="com.itheima.pojo"/><!-- 该标签同样可以有多个 -->
     </typeAliases>
     ```
     
     > 实际上Mybatis中内置了许多常用类的别名，`java.lang.Integer`就可以直接写为`int/Integer`就行。

2. ##### `<mapper>`标签：

   之前说了`<mapper>`标签的`url`和`resource`属性，其实它还可以写`class`和`package`属性。

   - `class`：写`Mapper`接口的全名。此时Mybatis会去接口的同级目录下找`XxxMapper.xml`文件。所以使用该属性必须满足2个条件：**`Mapper`文件和`Mapper`接口在同一个目录下**，**`Mapper`文件名必须和`Mapper`接口的简类名一致**。*（这也是为什么DAO层接口在Mybatis中一般不以`XxxDao`结尾而是`XxxMapper`结尾）*

     ```xml
     <mappers>
         <mapper class="com.itheima.dao.CarMapper"/>
         <mapper class="com.itheima.dao.BlogMapper"/>
         <mapper class="com.itheima.dao.PostMapper"/>
     </mappers>
     ```
     
   - `package`：如果`<mapper>`标签过多，可以用`<package>`标签指定包，如：

     ```xml
     <mappers>
     		<package name="com.itheima.dao"/>
     </mappers>
     ```

     **这里一定要注意了**：如果直接将Mapper配置文件放在了`java`目录中，那么Maven默认不会对非`.java`文件进行处理的。你可能会说：那好办，直接在Maven的`pom`中配置`<resources>`资源标签不就行了吗。不行的，Maven找到后，还是将该配置文件放在了类路径下，只有Java代码在编译时会生成一层层的包中，执行时在接口的`class`文件的包中根本找不到Mapper文件的。

     **那怎么让配置文件Mapper放在，class类文件所在的包目录中呢？**很简单，在`resources`目录下建一个相同的包结构就行了，表面上配置文件和接口不在同一个目录，但是编译后哥俩就在一块了：

     ![image-20240329161946093](./assets/image-20240329161946093.png)

3. ##### 插入数据时获取自动生成的主键：

   JDBC可以获取`insert`插入数据时自动生成的主键，MyBatis中同样可以。

   通过SQL中的`<insert>`标签的两个属性`useGeneratedKeys`和`keyProperty`：

   ```xml
   <!-- 使用自动生成的key，将主键值赋值给，传过来Car对象的id属性上 -->
   <insert id="insert" parameterType="car" useGeneratedKeys="true" keyProperty="id">
       insert into t_car values(#{id}, #{carNum}, #{brand}, #{guidePrice}, #{produceTime}, #{carType})
   </insert>
   ```

   这样Mybatis就会自动将参数对象Car的`id`属性设置为插入后生成的主键值。

   ```java
   @Test
   public void testInsert() {
       SqlSession sqlSession = SqlSessionUtil.openSession();
       CarMapper carMapper = sqlSession.getMapper(CarMapper.class);
       Car car = new Car(null, "1111", "丰田", 22.4, "2021-01-22", "燃油车");
       carMapper.insert(car);
       sqlSession.commit();
       sqlSession.close();
       System.out.println(car.getId());
   }
   ```

   ![image-20240329162308015](./assets/image-20240329162308015.png)

------

