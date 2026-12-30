老杜语雀笔记地址：

1、https://www.yuque.com/dujubin/java/myxi54xu063hgsl4?singleDoc#aSNCf

2、https://www.yuque.com/dujubin/java/ogwoytryn7bugbl6?singleDoc#IB5dM

3、https://www.yuque.com/dujubin/java/szhdmdqgkl0id6km?singleDoc#YIDyC

4、https://www.yuque.com/dujubin/java/xx2pep14urc8i5b3?singleDoc#x2cgy

5、https://www.yuque.com/dujubin/java/nnv0b4etaq37rhi9?singleDoc#jzGlv

6、https://www.yuque.com/dujubin/java/ya030vq1147hp0zc?singleDoc#SIMK0

7、https://www.yuque.com/dujubin/java/zo4ab0u8ku4fzu6y?singleDoc#JUBil

8、https://www.yuque.com/dujubin/java/rmw13pozxr3zr0bk?singleDoc#%20

9、https://www.yuque.com/dujubin/java/gus9uv1y746q4o2g?singleDoc#%20

10、https://www.yuque.com/dujubin/java/otwub2uw65d1aid3?singleDoc#%20

11、https://www.yuque.com/dujubin/java/px94n1f868chscci?singleDoc#%20

12、https://www.yuque.com/dujubin/java/iptnrxyr74aeehc8?singleDoc#%20

------

# Spring MVC

## 概念

#### 什么是Spring MVC

Spring MVC也叫Spring Web MVC，是一个实现了MVC架构模式的Web框架，底层基于Servlet，是Spring Web子项目的其中一个模块。Spring MVC在Spring3.0之后发布，它是专门做WEB开发的，是对Servlet的一个封装。

Spring MVC是基于MVC模式开发的框架，主要用来优化Controller控制器层的。它将系统中的数据和视图分离开来，由控制器层统一调度。

由于Spring MVC是Spring家族的一员，所以它同样具备IoC和AOP的特点。

#### 什么是MVC

MVC是一种开发模式，它是模型视图控制器的简称。所有的WEB应用基本都是基于MVC模式开发。其中：

- M：模型层，包含实体类，业务逻辑层，数据访问层
- V：视图层，html、javaScript、vue等都是视图层，用来展示数据
- C：控制器，它是用来接收客户端的请求，并响应给客户端数据和视图。Servlet就是典型的控制器

![image.png](https://cdn.nlark.com/yuque/0/2024/png/21376908/1710142469881-5dee11e1-80e8-4cbc-8f0c-726d4e42bbfa.png?x-oss-process=image%2Fformat%2Cwebp)

#### Spring MVC框架的特点

1.  轻量级：相对于其他Web框架，Spring MVC框架比较小巧轻便。（只有几个几百KB左右的Jar包文件）

2.  模块化：请求处理过程被分成多个模块，以模块化的方式进行处理。

   - 控制器模块：Controller

   - 业务逻辑模块：Model

   - 视图模块：View

3.  依赖注入：Spring MVC框架利用Spring框架的依赖注入功能实现对象的管理，实现松散耦合。

4.  易于扩展：提供了很多口子，允许开发者根据需要插入自己的代码，以扩展实现应用程序的特殊需求。

   - Spring MVC框架允许开发人员通过自定义模块和组件来扩展和增强框架的功能。

   - Spring MVC框架与其他Spring框架及第三方框架集成得非常紧密，这使得开发人员可以非常方便地集成其他框架，以获得更好的功能。

5.  易于测试：支持单元测试框架，提高代码质量和可维护性。（对SpringMVC中的Controller测试时，不需要依靠Web服务器）

6.  自动化配置：提供自动化配置，减少配置细节。

7.  Spring MVC框架基于约定大于配置的原则，对常用的配置约定进行自动化配置。

8.  灵活性：Spring MVC框架支持多种视图技术，如JSP、FreeMarker、Thymeleaf等，针对不同的视图配置不同的视图解析器即可。

#### Spring MVC帮我们做了什么，与纯粹的Servlet开发有什么区别？

1.  入口控制：Spring MVC框架通过`DispatcherServlet`作为入口控制器，负责接收请求和分发请求。而在之前的Servlet开发中，需要自己编写大量Servlet类，并在`web.xml`中一一进行配置，才能接受和处理请求。
2.  IoC容器：Spring MVC框架通过IoC容器管理对象，只需要在配置文件中进行相应的配置即可获取实例对象，而在Servlet开发中需要手动创建对象实例。
3.  统一处理请求：Spring MVC框架提供了**拦截器**、**异常处理器**等统一处理请求的机制，并且可以灵活地配置这些处理器。而在Servlet开发中，需要自行编写过滤器、异常处理器等，增加了代码的复杂度和开发难度。
4.  视图解析：Spring MVC框架提供了多种视图模板，如JSP、FreeMarker、Thymeleaf、Velocity等，并且支持国际化、主题等特性。而在Servlet开发中需要手动处理视图层，增加了代码的复杂度。

总之，与传统的Servlet开发相比，使用Spring MVC框架开发可以帮我们节省很多时间和精力，减少代码的复杂度，更加专注于业务。同时，也提供了更多的功能和扩展性，可以更好地满足企业级应用的开发需求。

#### Spring MVC的执行流程

Spring MVC是Spring框架的一员，而Spring是一个容器，所以Spring MVC同样也可以创建对象，然后放在它专属的Spring MVC容器中。Spring MVC容器中是专门放Controller对象的。我们要做的就是使用`@Controller`注解标注控制器类，从而将该对象放入Spring MVC的容器中。之后我们会将Controller对象当作Servlet，由它负责处理用户的请求并显示处理结果。实际上这个Controller对象就是一个普通的类而已，是Spring MVC框架赋予了它一些额外的功能。

JavaWeb开发底层都是Servlet在处理的请求。同样，Spring MVC中也有一个处理请求的核心Servlet对象`DispatcherServlet`中央调度器，它来负责接收用户所有的请求，再由它统一将请求转发给MVC容器中的普通Controller对象，由Controller对象去处理请求，最终返回给`DispatcherServlet`这里做出响应。

## 第一个Spring MVC的程序

1. 新建一个Maven的Java项目，项目模板选择`org.apache.maven.archetypes:maven-archetype-webapp`：

   <img src="./assets/image-20261224234214742.png" alt="image-20261224234214742" style="zoom: 50%;" />

   模板中的目录结构是这样的：

   <img src="./assets/image-20261224234725447.png" alt="image-20261224234725447" style="zoom:50%;" />

   我们给需要的目录进行补齐：

   <img src="./assets/image-20261224234957280.png" alt="image-20261224234957280" style="zoom:50%;" />

   然后在`pom.xml`文件中添加`spring-webmvc`依赖、Servlet依赖、Junit5依赖：

   ```xml
   <project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
            xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
       <modelVersion>4.0.0</modelVersion>
       <groupId>com.itheima</groupId>
       <artifactId>sbmvc</artifactId>
       <version>1.0-SNAPSHOT</version>
       <packaging>war</packaging>
   
       <properties>
           <maven.compiler.source>21</maven.compiler.source>
           <maven.compiler.target>21</maven.compiler.target>
           <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
       </properties>
   
       <dependencies>
           <dependency>
               <groupId>org.springframework</groupId>
               <artifactId>spring-webmvc</artifactId>
               <version>6.2.11</version>
           </dependency>
           <dependency>
               <groupId>jakarta.servlet</groupId>
               <artifactId>jakarta.servlet-api</artifactId>
               <version>6.0.0</version>
               <scope>provided</scope>
           </dependency>
           <dependency>
               <groupId>org.junit.jupiter</groupId>
               <artifactId>junit-jupiter</artifactId>
               <version>5.11.4</version>
               <scope>test</scope>
           </dependency>
       </dependencies>
       <build>
           <finalName>sbmvc</finalName>
       </build>
   </project>
   ```

   引入了`spring-webmvc`依赖后，会关联引入`spring-context`的依赖，这正如之前所说，Spring Framework框架是Spring家族的基础框架，其他框架都以其为基础衍生出来的。

   <img src="./assets/image-20261230215402528.png" alt="image-20261230215402528" style="zoom:50%;" />

2. 类路径下新建`springmvc.xml`配置文件，并配置包扫描，扫描`com.itheima.controller`包：（文件名、位置都不是必须的）

   ```xml
   <?xml version="1.0" encoding="UTF-8"?>
   <beans xmlns="http://www.springframework.org/schema/beans"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xmlns:context="http://www.springframework.org/schema/context"
          xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd http://www.springframework.org/schema/context https://www.springframework.org/schema/context/spring-context.xsd">
       <context:component-scan base-package="com.itheima.controller"/>
   </beans>
   ```

3. 修改`webapp`下的`index.jsp`，里面添加一个超链接跳转到`/some.do`，并在`webapp`下新建`static/main.jsp`：（使用IDEA的JSP模板）

   > index.jsp：

   ```jsp
   <html>
   <body>
   <h2>Hello World!</h2>
   <div>
       <a href="/some.do">goto main page</a>
   </div>
   </body>
   </html>
   ```

   > main.jsp：

   ```jsp
   <%@ page contentType="text/html;charset=UTF-8" language="java" %>
   <html>
   <head>
       <title>main</title>
   </head>
   <body>
   main
   <br />
   <%= request.getAttribute("data1") %><br />
   <%= request.getAttribute("data2") %>
   </body>
   </html>
   ```

4. （重点）Spring MVC是一个WEB框架，在JavaWeb中谁来负责接收请求，处理请求，以及响应呢？当然是Servlet。在Spring MVC框架中已经为我们写好了一个Servlet：`DispatcherServlet`，我们称其为**中央调度器**。

   所有的WEB请求都是基于Servlet的，而`DispatcherServlet`继承了`HttpServlet`，其他所有的处理请求的Controller其实都是普通类，都需要`DispatcherServlet`将请求分配给普通的Controller控制器类才行。

   既然是Servlet，那么它就需要在`web.xml`文件中进行配置。在`web.xml`文件中注册Spring MVC的中央调度器`DispatcherServlet`：

   ```xml
   <!DOCTYPE web-app PUBLIC
           "-//Sun Microsystems, Inc.//DTD Web Application 2.3//EN"
           "http://java.sun.com/dtd/web-app_2_3.dtd" >
   
   <web-app>
       <!-- IDE中的显示名称，不影响程序任何内容 -->
       <display-name>Archetype Created Web Application</display-name>
   
       <!-- 注册springmvc的中央调度器，由它来接管所有前端请求 -->
       <servlet>
           <servlet-name>springmvc</servlet-name>
           <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
           <!--
               Tomcat服务器启动就创建好这个中央调度器对象，为什么启动就创建呢？
               不仅是该Servlet对象负责处理所有的请求，而且它创建时会调用init()方法，方法中执行：
                   WebApplicationContext cts = new ClassPathXmlApplicationContext("springmvc.xml");
                   getServletContext().setAttribute(key,cts);
               这样服务器启动时就会去解析springmvc.xml核心配置文件，并将其中的所有controller都实例化、
               并将mvc的容器对象cts放在context应用域中。等到用户的请求过来后，就可以将请求直接转发给对应的Controller去处理了。
           -->
           <load-on-startup>1</load-on-startup>
           <!--
               需要通过初始化参数来告诉DispatcherServlet，去哪里找springmvc的配置文件。如果没有告诉中央调度器配置文件在哪，
               那么它默认去这里找该文件：/WEB-INF/【中央调度器的servletName】-servlet.xml
           -->
           <init-param>
               <param-name>contextConfigLocation</param-name>
               <param-value>classpath:springmvc.xml</param-value>
           </init-param>
       </servlet>
       <servlet-mapping>
           <servlet-name>springmvc</servlet-name>
           <!--
               配置中央调度器的urlPattern时，通常有两种方式：
                   1、使用扩展名的方式：  *.xxx
                       xxx是自定义的文件扩展名，常用的扩展名为：*.do或*.mvc或*.action
                       例如：http://localhost:8080/myweb/some.do
                   2、使用斜杠“/”，表示除了jsp所有未映射的资源都给它来处理
           -->
           <url-pattern>*.do</url-pattern>
       </servlet-mapping>
   </web-app>
   ```

   为什么要在Tomcat启动时就创建好这个中央调度器呢？

   1. 中央调度器这个Servlet负责接收并转发所有的请求，因此启动时就创建。

   2. 不仅如此，中央调度器创建时会调用`init()`方法，方法中会执行：

      ```java
      WebApplicationContext cts = new ClassPathXmlApplicationContext("springmvc.xml");
      getServletContext().setAttribute(key,cts);
      ```

      这样服务器启动时就会去解析`springmvc.xml`核心配置文件、将其中配置的所有Controller都实例化，然后将MVC容器对象`cts`放在`context`应用域中。等到用户的请求过来之后，就可以将请求转发给对应的Controller去处理了。

      这就是所谓的中央调度器。

   还需要配置初始化参数，用于告诉`DispatcherServlet`，去哪里找Spring MVC的配置文件。如果没有告诉中央调度器配置文件在哪，那么它默认去这里找该文件：`/WEB-INF/【中央调度器的servletName】-servlet.xml`

   配置中央调度器的urlPattern时，通常有两种方式：

   1. 使用扩展名的方式`*.xxx`。xxx是自定义的文件扩展名，常用的扩展名为`*.do`或`*.mvc`或`*.action`。例如：`http://localhost:8080/myweb/some.do`
   2. 使用斜杠`/`。表示除了JSP之外、所有未映射的资源都给它来处理。

5. 在`com.itheima.controller`包下新建控制器类`MyController`：

   ```java
   package com.itheima.controller;
   
   import org.springframework.stereotype.Controller;
   import org.springframework.web.bind.annotation.RequestMapping;
   import org.springframework.web.servlet.ModelAndView;
   
   @Controller
   public class MyController {
       @RequestMapping("/some.do")
       public ModelAndView doSome() {
           /*
           该方法的返回值为：ModelAndView，是springmvc框架的类，里面封装本次请求的处理结果，包括：
       	    Model：数据，要放到request域中的数据，请求处理完成后，要显示给用户的数据
   		    View：视图，跳转的页面，比如jsp等
           （框架后期拿到该对象后，会把其中的数据封装放在request域中，其中的视图url执行forward请求转发）
           */
           ModelAndView mv = new ModelAndView();
           // 添加数据
           mv.addObject("data1", "zs");
           mv.addObject("data2", new Object());
           // 设置视图的完整路径，也就是要转发的路径
           mv.setViewName("/static/main.jsp");
           // 返回ModelAndView对象
           return mv;
       }
   }
   ```

   在Controller类中编写`doSome()`方法来处理中央调度器转发过来的`/some.do`请求：

   - 用注解`@RequestMapping()`标注的方法被称为控制器方法，用注解`@RequestMapping()`标注的类被称为控制器类。

   - `@RequestMapping()`是请求映射注解，用于告诉中央调度器，请求地址和控制器方法的对应关系，一个请求对应一个处理它的控制器方法。这样中央调度器就会将对应URL的请求转发给该方法了。

     > 这和之前纯Servelt方式不同的是：一个请求对应一个Servlet类，而`@RequestMapping`使一个请求对应一个方法，更细粒度更灵活了。

   - `@RequestMapping`注解的`value`属性类型为`String[]`，用于指定`URL`请求地址，一个控制器方法可以对应多个URL请求。默认是`{}`。

   - `@RequestMapping`注解的`method`属性类型为`RequestMethod[]`。`RequestMethod`是个枚举，用于指定该URL的请求方式（GET/POST）。如果不按照请求方式请求就会响应405。默认值空数组`{}`表示什么类型请求都行。

     > 对于每一个请求方式，Spring MVC都提供了对应的注解，如`@PostMapping("/test")`。这种自带请求方式的注解、让我们省略了手写`method`属性，更方便。除此之外还有：`@GetMapping\@PutMapping\@DeleteMapping\@PatchMapping`。

   - `@RequestMapping("/test")`放在类上表示，该控制器类中所有的控制器方法、它们的URL都有一个公共前缀`/test`。这个公共前缀叫做**模块名称**，用于提取URL中的相同部分，将前缀相同的URL纳入同一个模块中。

   - 除此之外，`@RequestMapping`注解还有`params`属性，类型是`String[]`。`params={"user","pwd"}`表示URL中必须携带这俩参数才能匹配成功。

   - `headers`属性和`params`类似，要求请求中必须包含某个请求头才能匹配成功。

     > `@RequestMapping(value="/login", headers={"Referer", "Host"})`表示：请求头信息中必须包含`Referer`和`Host`，才能与当前方法匹配。
     >
     > `@RequestMapping(value="/login", headers={"Referer", "!Host"})`表示：请求头信息中必须包含`Referer`，但不包含`Host`，才能与当前方法匹配。
     >
     > `@RequestMapping(value="/login",headers={"Referer!=http://localhost:8080/springmvc/", "Host"})`表示：请求头信息中必须包含`Referer`和`Host`，并且`Referer`的值不等于`http://localhost:8080/springmvc/`，才能与当前方法匹配。

   这里控制器方法的返回值为`ModelAndView`，是Spring MVC框架中、用于封装本次请求结果的类。包括：

   - `Model`：数据。要放到`request`请求域中的数据。
   - `View`：视图。要响应给用户的页面，比如JSP。

   框架拿到该对象后，会把其中的数据放在`request`请求域中，其中的视图URL会通过`forward()`方法响应给用户。

   注意：`setViewName()`方法设置的视图名，值为视图文件的路径（不包含项目名），也就是要`forward()`转发的路径。

6. 部署项目，启动Tomcat进行测试（项目上下文为`/`）。运行后可以看到：

   ![image-20240405155522566](./assets/image-20240405155522566.png)

## 关于视图解析器

现在我们的第一个程序有个问题：用户可以直接在地址栏输入URL来访问`/static/main.jsp`，这是我们不希望看到的。因为我们要先通过Servlet将数据放在请求域中之后、JSP中的动态数据能正确展示后，才能让用户访问该JSP页面。那怎么让用户访问JSP前必须先通过Servlet的处理呢？

答：放在webapp下的WEB-INF目录中。

我们知道，WEB-INF目录下的资源是受保护的，只能通过Servlet来跳转。因此我们将JSP放在WEB-INF目录下即可。

不过，我们内部有大量的前端文件，路径前面都要加上`/WEB-INF/`这样的前缀，很麻烦。

可以通过配置**视图解析器**来解决静态页面公共前缀的问题，只需要将该对象放入Spring MVC容器中即可。在`springmvc.xml`文件配置：

```xml
<!-- 配置JSP的视图解析器，这个类是mvc框架自己写好的，可以解析jsp，我们直接用即可 -->
<bean class="org.springframework.web.servlet.view.InternalResourceViewResolver">
	<!--配置前缀-->
	<property name="prefix" value="/WEB-INF/"></property>
	<!--配置后缀-->
	<property name="suffix" value=".jsp"></property>
</bean>
```

> 如果后续有文件想单独跳过这个路径的拼接，后面有办法可以做到。

如果用的不是JSP而是Thymeleaf模板技术，则需要配置Thymeleaf的视图解析器。

这种视图模板技术的工作流为：Java处理每一个用户请求，然后读取（缓存中的）Thymeleaf模板（HTML文件），内存中拼接后按照设定的字符集响应给用户HTML文件。注意：我们源码中的HTML文件本质上是Thymeleaf模板，并不是最终响应给用户的HTML文件。

1. 该解析器是`thymeleaf-spring6`的依赖中的，要提前添加它的依赖：

   ```xml
   <dependency>
       <groupId>org.thymeleaf</groupId>
       <artifactId>thymeleaf-spring6</artifactId>
       <version>3.1.2.RELEASE</version>
   </dependency>
   ```

2. 配置Thymeleaf的视图解析器：

   ```xml
   <!-- thymeleaf的视图解析器 -->
   <bean id="thymeleafViewResolver" class="org.thymeleaf.spring6.view.ThymeleafViewResolver">
       <!-- 渲染完成输出采用的字符集 -->
       <property name="characterEncoding" value="UTF-8"/>
       <!-- 如果有多个视图解析器，那么order值越小的优先级越高 -->
       <property name="order" value="1"/>
       <!--当 ThymeleafViewResolver 渲染模板时，会使用该模板引擎来解析、编译和渲染模板-->
       <property name="templateEngine">
           <bean class="org.thymeleaf.spring6.SpringTemplateEngine">
               <property name="templateResolver">
                   <bean class="org.thymeleaf.spring6.templateresolver.SpringResourceTemplateResolver">
                       <!-- 视图前缀 -->
                       <property name="prefix" value="/WEB-INF/templates/"/>
                       <!-- 视图后缀 -->
                       <property name="suffix" value=".html"/>
                       <!-- 模板语法为HTML语法 -->
                       <property name="templateMode" value="HTML"/>
                       <!-- 读取模板文件所使用的编码方式 -->
                       <property name="characterEncoding" value="UTF-8" />
                   </bean>
               </property>
           </bean>
       </property>
   </bean>
   ```

这样配置后，`setViewName("static/main")`方法中就可以只留下逻辑名称，前缀和后缀会被视图解析器加上了。

## 字符编码过滤器

我们之前JavaWeb的学习中，对于低版本的Tomcat会有POST乱码的问题，虽然高版本不存在，但是为了通用性，还是建议通过字符编码过滤器统一处理所有请求的编解码方式。

Spring MVC提供了`CharacterEncodingFilter`字符编码过滤器，通过配置它可以统一处理所有请求的编解码方式。

`web.xml`中配置字符编码过滤器：

```xml
<filter>
    <filter-name>characterEncodingFilter</filter-name>
    <filter-class>org.springframework.web.filter.CharacterEncodingFilter</filter-class>
    <!-- 设置项目中使用的字符集 -->
    <init-param>
        <param-name>encoding</param-name>
        <param-value>UTF-8</param-value>
    </init-param>
    <!-- 强制request对象使用上面的字符集进行解码 -->
    <init-param>
        <param-name>forceRequestEncoding</param-name>
        <param-value>true</param-value>
    </init-param>
    <!-- 强制response对象使用上面的字符集进行编码 -->
    <init-param>
        <param-name>forceResponseEncoding</param-name>
        <param-value>true</param-value>
    </init-param>
</filter>
<filter-mapping>
    <filter-name>characterEncodingFilter</filter-name>
    <!-- 表示所有请求过来都先走过滤器 -->
    <url-pattern>/*</url-pattern>
</filter-mapping>
```

这样用户和服务器之间传输的所有文本数据，只要采用UTF-8方式编码和解码，就能确保资源被正确解析。

> 他底层也是通过`req.setCharacterEncoding()`和`resp.setCharacterEncoding()`来完成的。

## 控制器方法的参数和返回值

#### 控制器方法的参数

控制器方法的形参可以接收以下4种类型参数，这些参数会在控制器方法被调用时自动赋值：

- `HttpServletRequest`
- `HttpServletResponse`
- `HttpSession`
- URL后携带的查询字符串（`?K=V&K=V`格式）、HTTP的请求头、请求体中`K=V&K=V`格式的字符串

还可以接收其他类型和格式的值，后面再说...

其中前3种相当于还是原生的Servlet的API，不建议使用。因为不方便对控制器方法做单元测试，而且我们既然用了框架，为什么还要用Servlet的原生API呢？

因此这里我们重点学习控制器方法的第四种参数。

1. 定义形参来逐个接收：这种方式要求**形参名要和参数的KEY保持一致**。

   - 类型必须对应上，否则在将`String`类型值转为参数时就会出现`ClassCastException`。建议用包装类型接收，参数没有的话也不会报400错误。也可以设置为`String`类型来接收任何参数。
   - 如果参数名不一致，那么可以**在参数前面加`@RequestParam("key")`注解指定参数的KEY**。该注解除了`value`属性还有布尔类型属性`required`，默认值`true`表示参数必须有，没有就报错。还有`defaultValue`属性当前端没有该参数时给形参赋默认值。
   - **`@RequestHeader(value="Refer")`注解可以将请求头映射到形参上**。类似于`@RequestParam`注解，它也有三个属性`value`、`required`、`defaultValue`。
   - **`@CookieValue()`注解可以将请求头中的Cookie数据映射到形参上**，同样有这三个属性`value`、`required`、`defaultValue`。

2. POJO对象接收（常用）：这种方式要求该POJO类的属性名和参数的KEY相同，且要提供setter、getter方法。此时控制器方法的形参定义为该POJO类型，框架会将参数解析后封装成POJO对象传进去。注意：这种方式不能用`@RequestParam`注解

3. 日期处理：（启用注解驱动标签，参数前使用`@DateTimeFormat`注解）

   如果前端提交过来一个日期字符串，控制器方法上是不能直接用`Date`类型来接收的。若日期格式匹配上了还好，格式匹配不上就会出问题。怎么能让前端提交过来的日期字符串，用`Date`类型成功匹配接收呢？

   形参前使用`@DateTimeFormat`注解定义日期的转换格式：

   ```java
   @RequestMapping("/mydate")
   public String mydate(@DateTimeFormat(pattern="yyyy-MM-dd") Date mydate){
       System.out.println(mydate);
       System.out.println(sf.format(mydate));
       return "show";
   }
   ```

   注意：需要启用`<mvc:annotation-driven>`注解驱动标签，因为该注解底层的实现要用到做格式转换的类，该注解驱动就可以启用该类。

   如果形参是`Student`POJO类，它里面有`Date`类型的属性需要匹配前端传来的日期串，那么就**在`Student`类的属性或`setter`方法上使用该注解**。

   如果要将包含`Date`属性的对象返回给前端（返回的是一个JSON串），那么就**在POJO类的属性或`getter`上使用注解`@JsonFormat()`**，来将`Date`类型属性转为`String`。

   如果控制器类中有很多控制器方法，很多方法都要接收`Date`类型，在形参上一个个写注解太麻烦了，此时可以在该控制器类中加上一个方法，用于**注册一个全局的数据处理**：

   ```java
   //该控制器类中注册一个全局的数据处理注解
   @InitBinder
   public void initBinder(WebDataBinder dataBinder){
       //解析本类中所有的日期类型，自动转换。而且无需开启注解驱动
       dataBinder.registerCustomEditor(Date.class,
                   new CustomDateEditor(DateTimeFormatter.ofPattern("yyyy-MM-dd"),true));
   }
   ```

#### 控制器方法的返回值

控制器方法中可以返回以下类型的值，它们对应了不同的场景：（其实无论哪种，最终的返回值都是`ModelAndView`对象）

- `ModelAndView`：返回视图和数据。其中数据会放在请求域中，在与逻辑视图（视图模板）一块处理后返回给用户最终的页面（HTML）。这种方式在转发页面的同时，还可以携带数据。

  > 如果页面和数据只需要使用一个，此时用这个作为返回值就有点浪费了，用下面的方式更为合适。但是最终控制器方法的返回值还是会被封装为该对象。

- `String`：返回一个逻辑视图名称。这种方式只进行资源的转发，不携带数据，即不会将数据放在请求体中。

  > 当然也可以手动在请求域中添加数据`req.setAttribute("key", value)`，不过一般不会这么麻烦的方式。

- `void`（了解）：其实也可以不返回任何值，就纯粹通过`req`和`resp`对象来自行处理请求的转发、响应。此时返回值可以用`void`。

还有其他的返回值，后面再说...

## Spring MVC中使用域对象

#### request域

Spring MVC中使用`request`域有以下几种方式：

1. 使用原生Servlet API方式。通过调度器方法的形参中传过来的`request`对象来使用。

2. 使用`Model`接口。控制器方法中还可以接收`Model`对象，往`Model`对象中放数据就相当于放在了`request`请求域中。

   ```java
   @RequestMapping("/testModel")
   public String testModel(Model model){
       // 向request域中存储数据
       model.addAttribute("testRequestScope", "在SpringMVC中使用Model接口实现request域数据共享");
       return "view";
   }
   ```

3. 使用`ModelMap`接口。控制器方法中还可以接收`ModelMap`对象，往`ModelMap`对象中放数据就相当于放在了`request`请求域中。

   ```java
   @RequestMapping("/testModelMap")
   public String testModelMap(ModelMap modelMap){
       // 向request域中存储数据
       modelMap.addAttribute("testRequestScope", "在SpringMVC中使用ModelMap实现request域数据共享");
       return "view";
   }
   ```

4. 使用`Map`接口。控制器方法中还可以接收一个`Map`，往`Map`中放数据就相当于放在了`request`请求域中。

   ```java
   @RequestMapping("/testMap")
   public String testMap(Map<String, Object> map){
       // 向map中放就是在向request域中存储数据
       map.put("testRequestScope", "在SpringMVC中使用Map接口实现request域数据共享");
       return "view";
   }
   ```

   **无论是`Model`、`ModelMap`还是`Map`接口，框架传过来的都是`BindingAwareModelMap`对象，它是一个`HashMap`**。

5. 返回`ModelAndView`对象。（上面说过了，除了转发还可以往`request`请求域名中存放数据）

其实执行完控制器方法后，框架最终还是将方法返回的视图名、请求域中的数据，封装为`ModelAndView`对象返回给了`DispatcherServlet`中央调度器。

#### session域

除了原生的Servlet API方式，还可以使用`@SessionAttributes`注解往`session`域中添加数据：

```java
@Controller
@SessionAttributes({"x", "y"})
//表示，当key是x或y时，数据将被存储到session域中。如果没有该注解，默认是存储到request域中了
public class SessionScopeTestController {
    @RequestMapping("/testSessionScope2")
    public String testSessionAttributes(ModelMap modelMap){
        // 向session域中存储数据
        modelMap.addAttribute("x", "我是埃克斯");
        modelMap.addAttribute("y", "我是歪");
        return "view";
    }
}
```

`@SessionAttributes({"x", "y"})`表示：当KEY是`x`或`y`时，往域中添加的数据将被存储到`session`域中，而不是默认的`request`域。注意：该注解只能加在Controller类上。

#### application域

一般往应用域加数据都是用Servlet API来做的。

## Spring MVC中视图

现在基本上都是前后端分离的模式开发，前端资源都在**Nginx/CDN中托管**，后端**只管 API**，连静态资源都不碰。像这种彻底的前后端分离模式下，Java后端是不需要配置任何视图解析器，以及响应任何视图的，只负责数据的返回即可。就算前端资源放在后端进行托管，此时后端仍然只返回静态资源，但是不经过任何视图解析器。

这2种情况下**服务端视图渲染不再需要，视图解析器的配置应移除**。并且默认的视图解析器在无视图名返回时不会被触发，保留即可（无害）。

我们这里探讨的是需要后端处理视图的情况，即前后端不分离的项目、或需要服务端渲染视图的情况。 

在Spring MVC中，视图View是支持定制的，例如我们之前在`springmvc.xml`文件中配置的视图解析器：

```xml
<!-- 配置视图解析器，这个类是mvc框架自己写好的，我们直接用即可 -->
<bean class="org.springframework.web.servlet.view.InternalResourceViewResolver">
    <!--配置前缀-->
    <property name="prefix" value="/WEB-INF/"></property>
    <!--配置后缀-->
    <property name="suffix" value=".jsp"></property>
</bean>
```

以上的配置表明当前Spring MVC框架使用的视图层View是JSP、视图解析器是JSP的。

如果你需要换成其他的视图View，修改以上的配置即可。这样就可以非常轻松的完成视图View的替换。

这种设计是完全符合OCP开闭原则的。视图View和框架是解耦合的，耦合度低扩展能力强。视图View可以通过配置文件进行灵活切换。

#### Spring MVC中常见的视图

- `InternalResourceView`：内部资源视图。它是Spring MVC框架内置的，专门为JSP模板语法准备的视图，负责做资源转发的。

  > 注意：`InternalResourceView` 本质上是对 Servlet 容器内**任意资源转发**的封装，JSP 只是它最常见的使用场景。

- `RedirectView`：重定向视图。Spring MVC框架内置的，用来完成重定向的视图。

- `ThymeleafView`：第三方的Thymeleaf的视图模板，需要引入第三方依赖包。它是第三方为解析Thymeleaf模板语法准备的视图。

   ...

#### 实现视图机制的核心类与核心接口

- `DispatcherServlet`类（中央调度器）：它负责接收前端过来的所有请求，根据URL匹配后调用相应的控制器方法，执行后返回一个`ModelAndView`对象。~~之后是处理视图相关的~~

- `ViewResolver`接口（视图解析器）：所有的视图类都需要实现该接口。它的作用是将物理视图名转换为逻辑视图名，并最终返回一个`View`接口对象。

- `View`接口（视图）：它负责将模型数据`Model`渲染为视图格式（HTML），并最终将生成的视图（HTML）响应给客户端（通过`render()`）。

#### Spring MVC中的转发和重定向

Spring MVC框架将原来Servlet中的转发和重定向进行了封装，可以使用简化版的转发和重定向：`forward:`和`redirect:`。它们的特点是：不和视图解析器一同工作，相当于项目中没有配置视图解析器。常用于**跳过视图解析器对路径的拼接**。

Spring MVC中，**默认的资源跳转方式是转发**。我们之前的方法中如果指定了视图的逻辑路径，那么会通过转发的方式跳转过去。并且会使用配置的视图解析器来解析这个逻辑路径。

我们也可以在URL前加上`forward:`，显示指定使用`InternalResourceView`进行资源的转发。这样就不会带上视图解析器中的URL前缀和后缀了。

URL前加上`redirect:`表示使用`RedirectView`这个视图，它是专门做资源重定向的。同样它也不会带上视图解析器配置的前后缀。

注意：重定向方式跳转时，`ModelAndView`中的数据是放在了GET请求的URL中了。这样重定向也可以携带数据。但是重定向不可以直接访问WEB-INF下的资源。

#### 视图控制器

我们之前将JSP放在了WEB-INF下，被保护起来了，此时不能直接访问了，必须通过`DispatcherServlet`的转发才行。

但是通过它访问还需要写控制器方法、通过控制器返回视图名才能跳转到JSP页面，很麻烦。有没有更好的方式？

我们可以在Spring MVC的配置文件中，通过配置**视图控制器**标签来做到这一点：

```xml
<mvc:view-controller path="/test" view-name="index.jsp">
```

它相当于写了一个控制器方法帮我们对JSP视图进行了转发。

`path`和`view-name`属性用于配置，将某个URL直接映射到特定的视图上，不再经过控制器方法。注意：其中的视图名是逻辑名称，会拼接上视图解析器的前后缀的。

一般情况下`<mvc:view-controller>`用于替代一些没有业务逻辑的控制器方法，例如首页、错误页面等。当用户访问配置的URL时，框架将直接匹配到对应的视图，而无需再经过其他控制器方法的处理。

但是要注意：如果加了该标签，那么**它会影响`@RequestMapping`注解**，此时**一定要加注解驱动标签`<mvc:annotation-drivern>`**。

> 更本质的说法：**视图控制器需要 `RequestMappingHandlerMapping` 存在**。`<mvc:annotation-driven/>` 是注册它的最常见方式，不是唯一方式。

## 静态资源的访问

我们知道，Tomcat帮我们内置了一个处理静态资源的`DefaultServlet`，它的urlPattern是`/`。如果你想让`DispatcherServlet`负责处理所有的请求（包括静态资源），那么也可以将它的urlPattern设置为`/`，覆盖掉`DefaultServlet`，此时访问静态资源一定会出问题（动态资源没问题，因为`@RequestMapping`注解设置了动态资源的映射关系）。怎么办呢？通常会这样做：

1. 重新启用Tomcat服务器中的`DefaultServlet`：

   ```xml
   <!-- 重新启用tomcat中的默认Servlet来处理静态资源 -->
   <mvc:default-servlet-handler/>
   ```

   加了之后，底层框架会创建一个`DefaultServletHttpRequestHandler`控制器对象，中央调度器找不到资源发生404时，会将请求转发给该对象，由它转发给Tomcat的`DefaultServlet`去处理。

   > 同样，`<mvc:default-servlet-handler>`和`@RequestMapping`有冲突，必须加上注解驱动标签。

   但是这种方式不太好，因为它依赖了Tomcat服务器中的类，如果项目移植到其他服务器上可能就不行了。因此不推荐。

2. （推荐）配置静态资源标签：

   ```xml
   <!-- 配置静态资源处理，mapping指定访问的url，location是资源在本地的地址；可以有多个 -->
   <mvc:resources mapping="/static/**" location="/static/"/>
   ```

   `<mvc:resources>`的`mapping`指定访问的URL，`location`指定静态资源的地址。该标签可以配置多个。

   加了之后底层框架会实例化一个`ResourceHttpRequestHandle`控制器对象来专门负责静态资源的处理。

   > 同样它也和`@RequestMapping`有冲突需要加注解驱动标签。

这样的话，程序中所有的请求都由框架来处理了。

## RESTful接口

#### 关于RESTful风格的URL

到目前为止，我们的请求路径是这样的：`http://localhost:8080/springmvc/login?username=admin&password=123&age=20`。

除了这种格式的URL，其实还有另外一种**RESTful**风格的请求路径：`http://ip:port/uri/value1/value2/value3`。相较于传统的URL格式，RESTful风格的URL在现代开发中使用的也很多。

RESTful的全称是 Representational State Transfer（表述性状态转移）。简称REST。

- 表述性（Representational）是：URI + 请求方式。
- 状态（State）是：服务器端的数据。
- 转移（Transfer）是：变化。
- 表述性状态转移是指：通过 URI + 请求方式 来控制服务器端数据的变化。

#### 获取RESTful风格URL中的数据

RESTful风格的URL中没有动作（动词），只有被操作的资源（名词）。具体对这些资源的动作（增/删/改/查），是由请求方式决定的。GET是查，POST是增，DELET是删，PUT/PATCH是改（改局部）。

这样通过请求方式和资源URL的配合，就可以说明对某个资源的操作了。并且对资源操作成功还是失败，一定要与HTTP的响应状态码保持一致，成功要返回200、失败返回对应的失败状态码。

如果我们使用RESTful风格的URL，那么在控制器方法中应该如何获取URL中的数据呢？

通过Spring MVC中的`{}`占位符。例如：

前端的URL为：`http://localhost:8080/testRESTful/1/zhangsan/20`

后端控制器方法上，可以在请求注解中使用占位符来定义URL中的数据部分：

```java
@RequestMapping("/testRESTful/{id}/{username}")
```

> 注意：任何以`/testRESTful`开头的URL都能够匹配上该控制器方法。

最终在Java程序中，通过注解`@PathVariable("KEY")`来获取URL中定义的数据部分：

```java
public String testRESTful(@PathVariable("id") int id, @PathVariable("username") String username){
    System.out.println(id + "," + username + "," + age);
    return "testRESTful";
}
```

> 如果是在普通的JavaWeb项目中，则只能手动截取字符串来获取URL中的数据了。

#### Ant风格的URL

Spring MVC中的URL支持Ant风格的模糊匹配，路径中的通配符包括：

- `?`：代表任意1个字符（不包括`?`和`/`）
- `*`：代表任意n个任意字符（不包括`?`和`/`）
- `**`：代表表示任意一层或多层目录，包括`/`和`?`（注意：`**`通配符在使用时，左右只能是`/`）

#### 如何发送PUT/DELETE请求？

通常情况下，HTML表单元素并不能发送PUT方式的请求。要发送PUT请求只能通过JS的`XMLHttpRequest`对象，将请求方法设置为PUT后发送给后端服务器。

还有一种方式可以发送PUT请求：定义一个POST方式的Form表单，放一个`hidden`类型的`<input>`，然后将该`<input>`控件的`name`设为`_method`，`value`设为`PUT`。然后再通过后端设置的过滤器，将数据中带有`_method`数据的都拦截住，然后将该请求的`getMethod()`值改为`PUT`之后再转发给下一个Servlet。这样Servlet获取的请求方式就是`PUT`方式。相当于骗了后端程序，不过需要过滤器的支持。

```java
import javax.servlet.*;
import javax.servlet.annotation.WebFilter;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletRequestWrapper;
import java.io.IOException;

@WebFilter("/*")
public class HiddenHttpMethodFilter implements Filter {

    private static final String METHOD_PARAM = "_method";

    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
            throws IOException, ServletException {

        HttpServletRequest req = (HttpServletRequest) request;

        // 只有 POST 请求才需要转换
        if ("POST".equalsIgnoreCase(req.getMethod())) {
            String method = req.getParameter(METHOD_PARAM);

            if (method != null && !method.trim().isEmpty()) {
                // 包装请求：重写 getMethod()
                HttpServletRequestWrapper wrapper = new HttpServletRequestWrapper(req) {
                    @Override
                    public String getMethod() {
                        return method.toUpperCase();   // 返回 PUT / DELETE / PATCH
                    }
                };
                chain.doFilter(wrapper, response);
                return;
            }
        }

        chain.doFilter(request, response);
    }

    @Override
    public void init(FilterConfig filterConfig) {}

    @Override
    public void destroy() {}
}
```

好消息：Spring MVC已经提供了这个过滤器，可以直接用，前端Form表单提交的数据带有_method就行了。

使用这个过滤器必须满足以下条件：

1. 必须是一个POST请求。

2. 前端发送POST请求的时，URL中必须携带这样的数据：`xxx/xx?_method=PUT&key=value...`

   ```html
   <form action="/api/user" method="post">
       <!-- 隐藏域的方式提交数据：_method=PUT -->
       <input type="hidden" name="_method" value="PUT">
       用户名：<input type="text" name="username"><br>
   </form>
   ```

3. 在`web.xml`文件中注册Spring MVC提供的过滤器`HiddenHttpMethodFilter`（隐藏的HTTP请求方式过滤器）

   ```xml
   <!-- web.xml注册过滤器，使用springmvc中写好的，隐藏的HTTP请求方式过滤器 -->
   <filter>
       <filter-name>hiddenHttpMethodFilter</filter-name>
       <filter-class>org.springframework.web.filter.HiddenHttpMethodFilter</filter-class>
   </filter>
   <filter-mapping>
       <filter-name>hiddenHttpMethodFilter</filter-name>
       <url-pattern>/*</url-pattern>
   </filter-mapping>
   ```

   > **注意：**
   >
   > 该过滤器的路径`/*`和字符编码过滤器冲突了，所以他们俩谁在`web.xml`中先配置谁先执行。那么需要让哪个先执行呢？
   >
   > 必须让**字符编码过滤器先执行**。细心的同学应该注意到了：
   >
   > 在`HiddenHttpMethodFilter`源码中有这样一行代码：`request.getParameter()`，而字符编码的设置需要在这行代码执行之前。因此这两个过滤器有先后顺序的要求。应该**先配置`CharacterEncodingFilter`，然后再配置`HiddenHttpMethodFilter`**。

## 关于HTTP消息转换器

#### 关于`HttpMessageConverter`接口

`HttpMessageConverter`是Spring MVC中一个很重要的接口，其实一直都在用它只是没有详细讲。它是做HTTP消息转换的，其中不同的实现类实现了不同数据格式的转换。该接口下的实现类有：

![image431431](./assets/image431431.png)

HTTP消息其实就是HTTP请求消息和响应消息，就是HTTP协议。HTTP请求和响应消息本质都是字符串。

之前JavaWeb中使用`request`和`response`对象对HTTP消息做的数据转换。而Spring MVC中又进行了一层封装、使用的就是`HttpMessageConverter`HTTP消息转换器来做的数据转换。

以下是一份HTTP POST请求协议：

```http
POST /springmvc/user/login HTTP/1.1                                             --请求行
Content-Type: application/x-www-form-urlencoded                                 --请求头
Content-Length: 32
Host: www.example.com
User-Agent: Mozilla/5.0
Connection: Keep-Alive
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8
                                                                                --空白行
username=admin&password=1234                                                    --请求体
```

以下是一份HTTP GET请求协议：（没有空白行和请求体）

```http
GET /springmvc/user/del?id=1&name=zhangsan HTTP/1.1                             --请求行
Host: www.example.com                                                           --请求头
User-Agent: Mozilla/5.0
Connection: Keep-Alive
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8
```

以下是一份HTTP响应协议：

```http
HTTP/1.1 200 OK                                                                 --状态行
Date: Thu, 01 Jul 2021 06:35:45 GMT                                             --响应头
Content-Type: text/plain; charset=utf-8
Content-Length: 12
Connection: keep-alive
Server: Apache/2.4.43 (Win64) OpenSSL/1.1.1g
                                                                                --空白行
<!DOCTYPE html>                                                                 --响应体
<html>
  <head>
    <title>hello</title>
  </head>
  <body>
    <h1>Hello World!</h1>
  </body>
</html>
```

#### 转换器做了什么？

转换器将**HTTP协议**与**Java对象**进行互相转换。例如在之前的控制器方法中，当形参定义为POJO对象时，框架就是通过`FormHttpMessageConverter`这个转换器的实现类，将`String`类型的参数值转为POJO对象的：

![img243524](./assets/img243524.png)

它主要负责表单数据的转换。再看下图：

![img325234234](./assets/img325234234.png)

Controller返回值看做逻辑视图名称，视图解析器将其转换成物理视图名称、生成视图对象。之后`StringHttpMessageConverter`负责将视图对象中的HTML字符串转换为HTTP响应体的内容。它主要负责字符串格式数据的转换。

通过以上内容的学习，大家应该能够了解到`HttpMessageConverter`接口是用来做什么的了：

![img4131414](./assets/img4131414.png)

如上图所示：`HttpMessageConverter`可以将请求协议转换成Java对象，也可以把Java对象转换为响应协议。

`HttpMessageConverter`是一个接口，Spring MVC帮我们提供了非常多的实现类，每个实现类都有自己不同的使用场景。

对于开发者来说，我们只需要在不同的业务场景下，选择合适的HTTP消息转换器实现类即可。
怎么使用呢？通过Spring MVC为我们提供的注解，通过使用不同的注解来使用不同的消息转换器进行数据的转换。

目前我们重点要掌握的是两个注解和两个类：

- `@ResponseBody`注解和`@RequestBody`注解
- `ResponseEntity`类和`RequestEntity`类

*之前我们只演示了读取简单文本、且为`K=V`格式的简单格式的数据，没有说明怎么读取请求体中Json、二进制等其他复杂格式的数据，其实就是通过以上的注解。接下来我们将进行说明*。

#### `@ResponseBody`

我们之前只介绍了几种简单的返回值类型（视图名和void），现在我们来看下怎么返回一段文本、Json串、以及其他类型数据。即在响应体中写入自定义类型的数据。

我们可以在控制器方法上添加`@ResponseBody`注解，**告诉Spring MVC这个方法的返回值要直接写进 HTTP 响应体，不要把它当成视图名去解析**。

加了该注解之后，Spring MVC会根据情况启动不同的消息转换器，将我们的返回值转换为目标类型，然后写入到响应体中。因此`@ResponseBody`注解的作用是：**将控制器方法的返回值直接写入HTTP响应体中**。

##### 关于注解的`produces`属性

`@ResponseBody`注解有一个属性`produces`，它既与Accept请求头进行匹配（不匹配直接406），又用来声明响应类型、并影响着最终HTTP响应报文的`Content-Type`头。

```java
@ResponseBody(produces="text/html;charset=utf-8")
```

> `@requestMapping`注解中也有这个属性。

##### 关于目标类型

还有一个问题是：框架怎么知道我们控制器方法的返回值，要转为哪种目标类型呢？它是这样决定的：

1. 确定目标类型。按照优先级从高到低：
   1. `@RequestMapping` 注解中的 `produces` 属性 —— 如果写了，就是强约束，直接作为候选。
   2. HTTP请求的 `Accept` 头 —— 如果 `produces` 没写，就根据客户端能接受什么类型来转换。
   3. 返回值对应的转换器默认支持的类型 —— 如果前两者都没有（比如 `Accept: */*` 或不带 `Accept`），就由当前转换器自己决定。
2. 按注册顺序、遍历当前（启用的）消息转换器。拿到目标媒体类型后，Spring MVC会遍历 `HttpMessageConverter` 列表，对每个转换器问一个问题：`canWrite(返回值类型, 目标媒体类型)` 是否为 `true`？即当前转换器是否能够转换为目标类型。第一个返回 `true` 的转换器负责执行转换，并将转换结果写入响应体中。

例如：

```java
@GetMapping("/a")
public User getUser() { return new User("张三", 25); }
```

假设请求带 `Accept: application/json`：

- 第一步：`produces` 没写，`Accept` 是 `application/json`，目标媒体类型为 `application/json`。
- 第二步：遍历转换器。`StringHttpMessageConverter` 对 `User` 类型 `canWrite` 返回 `false`，跳过；`MappingJackson2HttpMessageConverter` 支持 `User` 且支持 `application/json`，选中，使用 Jackson 序列化输出 JSON。

假设同一个方法，请求带 `Accept: text/plain`：

- 目标媒体类型 = `text/plain`。`MappingJackson2HttpMessageConverter` 不支持 `text/plain`（默认只支持 `application/json` 和 `application/*+json`），所有转换器都不匹配，最终抛 `HttpMediaTypeNotAcceptableException`（响应406给前端）。

所以返回值类型决定"谁能写"，Accept/produces 决定"写成什么媒体类型"，两者必须同时匹配才能选中转换器。

##### 返回Json格式

如果控制器方法返回的是一个POJO对象，怎么将POJO对象以JSON格式响应给浏览器呢？有2种方式：

- 手动实现POJO对象到JSON字符串的转换。

   自己写代码将POJO对象转换成JSON格式的字符串，然后`return`该字符串即可。

   这里介绍一个Java对象转Json串的工具Jackson，它虽然速度方便略逊Fastjson，但是综合起来各方面都优于Fastjson。使用方式：

   1. 引入`jackson`依赖：

      ```xml
      <!-- 引入该依赖，关联的jackson-core等其他2个依赖也会关联引入 -->
      <dependency>
          <groupId>com.fasterxml.jackson.core</groupId>
          <artifactId>jackson-databind</artifactId>
          <version>2.9.6</version>
      </dependency>
      ```

   2. 使用方式：

      ```java
      // ObjectMapper 是线程安全的，建议复用，不要每次新建
      ObjectMapper mapper = new ObjectMapper();
      
      User user = new User("张三", 25);
      String json = mapper.writeValueAsString(user);
      System.out.println(json); // {"name":"张三","age":25}
      ```

      Jackson的核心对象为`ObjectMapper`，它的`writeValueAsString()`可以传进去一个Java对象或集合，返回值是Json串。

- 通过Spring MVC内置的消息转换器`MappingJackson2HttpMessageConverter`。

   Spring还提供了更便捷的方式，不用手动转换，只要返回值是`Object`类型，并且加了`@ResponseBody`注解，那么框架会帮你自动做转换。该方式的前提是：**提供了上面的Jackson依赖，且开启了注解驱动**。

   开启注解驱动后，底层会启动共7个内置的消息转换器类（不开启只有4个），其中包含Json格式的转换器`MappingJackson2HttpMessageConverter`，它底层用的是Jackson来实现的Json转换，所以要引入它的依赖。

#### 关于`@RestController`注解

因为我们现代的开发方式基本都是基于AJAX方式的，所以`@ResponseBody`注解很常用。为了方便Spring MVC提供了一个注解`@RestController`，它在类上使用。加上该注解就代表：类上加`@Controller`，以及每个控制器方法上加了`@ResponseBody`注解。

#### `ResponseEntity`响应实体类

`ResponseEntity` 是 `@ResponseBody` 的“增强版载体”：它把响应体、HTTP 状态码和响应头打包在一起，让你能精细控制一次 HTTP 响应的全部要素。

上方的 `@ResponseBody` 注解只能决定“返回值写进响应体”，但状态码永远是默认的 200，响应头也基本没法改。`ResponseEntity` 响应实体类补上了这块短板：**返回值本身就是一个完整的 HTTP 响应描述**。

Spring 官方文档的原话是：`ResponseEntity` 类似于 `@ResponseBody`，但多了状态码和响应头。

##### 简单用法

静态工厂模式：

```java
// 200 OK + 响应体（最常用）
return ResponseEntity.ok(user);

// 201 Created + Location 头
return ResponseEntity.created(locationUri).body(savedUser);

// 404 Not Found，无响应体
return ResponseEntity.notFound().build();
```

##### 复杂用法

用Builder链式调用：

```java
return ResponseEntity.status(HttpStatus.CREATED)
        .header("X-Custom", "abc")
        .contentType(MediaType.APPLICATION_JSON)
        .body(user);
```

也可以通过构造函数的方式使用，不过这种古老的用法很不方便、不常见，因此这里不再介绍。

#### `@RequestBody`

之前我们只讲了控制器方法中，可以接收一些简单的字符串类型，其实可以接收任何类型，就通过这个注解。

`@RequestBody` 注解可以告诉 Spring MVC：**把这个请求体的内容读出来，转成我声明的形参类型**。

它加在控制器方法的形参前，负责把 **HTTP 请求体** 读进来，转化为 Controller 方法的形参类型。

类似的，Spring MVC遍历注册的消息转换器，找到能“读”这个请求体（根据 `Content-Type`）且能“转”成目标参数类型的那个，然后调用它的 `read()` 方法转换后赋值给形参。

注意：

- **Content-Type 必须匹配**。`@RequestBody` 默认依赖 `application/json`，如果前端发的是表单（`application/x-www-form-urlencoded`），它读不了。官方明确提醒：表单数据应该用 `@RequestParam`，不要用 `@RequestBody`。
- **GET 请求不要用**。GET 规范上没有请求体，服务器会忽略 body，导致读不到数据或报错。
- **一个方法中只能有一个 `@RequestBody`**。请求体的输入流只能读一次，声明多个会出问题。复杂数据可以封装成一个POJO对象来接收。
- 它有一个`required` 属性（默认`true`），表示当请求体为空时直接返回 400。设为 `false` 则允许空的请求体，此时接收到的是`null`。

如果前端请求体中提交的数据格式是JSON串，此时也需要使用该注解来将JSON串转成Java对象。底层使用的消息转换器也是`MappingJackson2HttpMessageConverter`。同样**也要开启注解驱动，以及引入jackson依赖**。

#### `RequestEntity`请求实体类

控制器方法的形参中可以声明`RequestEntity`请求实体类，Spring MVC会把当前请求的完整信息注入进来。

`RequestEntity`是 `@RequestBody` 的“增强版载体”：它把一次 HTTP 请求的**方法、URL、请求头、请求体**打包成一个对象，让你在控制器方法中可以一次性拿到请求的全部信息。

用法：

```java
@RequestMapping("/testRequestEntity")
public String test(RequestEntity<String> requestEntity) {
    HttpMethod method = requestEntity.getMethod();      // 请求方法
    URI url = requestEntity.getUrl();                   // 请求 URL
    HttpHeaders headers = requestEntity.getHeaders();   // 请求头
    String body = requestEntity.getBody();              // 请求体
    return "success";
}
```

对于表单提交，`getBody()` 拿到的是 `username=admin&password=123` 这样的字符串。如果声明为 `RequestEntity<User>`，请求体 JSON 会被反序列化成 `User` 对象，`getBody()` 拿到的就是这个`User`对象。

它和 `@RequestBody` 的区别：两者都能拿到请求体，但 `RequestEntity` 多给了你**请求头、方法、URL**。

## Spring MVC中的文件上传与下载

#### 文件上传

1. （可选）如果是Spring MVC 6之前的版本，处理文件上传还需要额外引入依赖，因为要用`MultipartFile`类。而Spring MVC 6中内置了该类，因此这一步是可选的。

   ```xml
   <dependency>
       <groupId>commons-fileupload</groupId>
       <artifactId>commons-fileupload</artifactId>
       <version>1.5</version>
   </dependency>
   ```

2. 前端代码：

   ```html
   <!--文件上传表单-->
   <form action="/file/up" method="post" enctype="multipart/form-data">
       文件：<input type="file" name="img"><br>
       <input type="submit" value="上传">
   </form>
   ```

3. 在后端`web.xml`中为中央调度器添加`<multipart-config>`标签、启用文件分片处理，让它成为支持文件上传的`Servlet`：

   ```xml
   <!--前端控制器-->
   <servlet>
       <servlet-name>dispatcherServlet</servlet-name>
       <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
       <init-param>
           <param-name>contextConfigLocation</param-name>
           <param-value>classpath:springmvc.xml</param-value>
       </init-param>
       <load-on-startup>1</load-on-startup>
       <multipart-config>
           <!--设置单个支持最大文件的大小为100KB-->
           <max-file-size>102400</max-file-size>
           <!--设置整个表单所有文件上传的最大值-->
           <max-request-size>102400</max-request-size>
           <!--设置最小上传文件大小-->
           <file-size-threshold>0</file-size-threshold>
       </multipart-config>
   </servlet>
   <servlet-mapping>
       <servlet-name>dispatcherServlet</servlet-name>
       <url-pattern>/</url-pattern>
   </servlet-mapping>
   ```

   如果是Spring MVC 5，则不是这样配置，而是在`springmvc.xml`文件中，通过`<bean>`标签在容器中加上`CommonsMultipartResolver`这个对象，它里面同样可以注入这3个上传文件相关的属性。但Spring MVC 6已经将该类删除了。

4. 后端程序：

   启用了文件上传之后，处理文件上传请求的控制器方法的参数中，就可以接收到`MultipartFile`对象了。

   > 不同的是，Servletc处理文件上传用的是`Part`对象。

   ```java
   @Controller
   public class FileController {
       @RequestMapping(value = "/file/up", method = RequestMethod.POST)
       public String fileUp(@RequestParam("img") MultipartFile multipartFile, HttpServletRequest request) throws IOException {
           //String name = multipartFile.getName();//img
           //System.out.println(name);
           // 获取真正的文件名
           String originalFilename = multipartFile.getOriginalFilename();
           //System.out.println(originalFilename);
           // 将文件存储到服务器中
           // 获取输入流
           InputStream in = multipartFile.getInputStream();
           // 获取上传之后的存放目录
           File file = new File(request.getServletContext().getRealPath("/upload"));
           // 如果服务器目录不存在则新建
           if(!file.exists()){
               file.mkdirs();
           }
           // 开始写
           //BufferedOutputStream out = new BufferedOutputStream(new FileOutputStream(file.getAbsolutePath() + "/" + originalFilename));
           // 可以采用UUID来生成文件名，防止服务器上传文件时产生覆盖
           BufferedOutputStream out = new BufferedOutputStream(new FileOutputStream(file.getAbsolutePath() + "/" + UUID.randomUUID().toString() + originalFilename.substring(originalFilename.lastIndexOf("."))));
           byte[] bytes = new byte[1024 * 100];
           int readCount = 0;
           while((readCount = in.read(bytes)) != -1){
               out.write(bytes,0,readCount);
           }
           // 刷新缓冲流
           out.flush();
           // 关闭流
           in.close();
           out.close();
           return "ok";
       }
   }
   ```

#### 文件下载

文件下载即响应体中写入一个文件，这里用之前讲过的`ResponseEntity`响应实体类就可以做到。

```java
@GetMapping("/download")
public ResponseEntity<byte[]> downloadFile(HttpServletRequest request) throws IOException {
    // 要下载的文件，保存路径看前端浏览器设置的保存路径是哪里
    File file = new File(request.getServletContext().getRealPath("/upload") + "/1.jpeg");

    // 创建响应头对象
    HttpHeaders headers = new HttpHeaders();
    // 设置响应内容类型
    headers.setContentType(MediaType.APPLICATION_OCTET_STREAM);
    // 设置下载文件的名称
    headers.setContentDispositionFormData("attachment", file.getName());

    // 响应文件，设置响应体、响应头、响应状态码；Files.readAllBytes()是将文件转成byte[]，字节流
    return new ResponseEntity<byte[]>(Files.readAllBytes(file.toPath()), headers, HttpStatus.OK);
}
```

## 异常处理器

#### 关于异常处理器

Spring MVC在Controller层的控制器方法执行过程中，如果出现了异常，可以采用**异常处理器**进行处理。这样就可以在出现异常时，跳转到对应的视图，在视图上展示友好错误信息，类似于Tomcat提供的404、405等错误页。Spring MVC通过异常处理器可以自定义异常跳转的视图页。

Spring MVC为异常处理提供了一个`HandlerExceptionResolver`接口，它的核心方法`resolveException()`中用来编写具体的异常处理方案。它的返回类型是`ModelAndView`，表示异常处理完之后跳转到哪个视图且携带什么数据。

`HandlerExceptionResolver` 接口有两个常用的默认实现：

- （默认）`DefaultHandlerExceptionResolver`
- `SimpleMappingExceptionResolver`

接下来我们一一介绍。

#### 默认的异常处理器`DefaultHandlerExceptionResolver`

它是默认的异常处理器，核心方法是`doResolveException()`。

我们其实一直在用这个异常处理器。之前代码中`@RequestMapping`的`method`指定为`post`方式时，如果前端请求方式不对，后端其实就报了异常，下面的方法根本没执行，已经跳转到默认的异常处理器中了。`DefaultHandlerExceptionResolver`会自动给前端响应对应的405视图页面：

![imagesafasfrew](./assets/imagesafasfrew.png)

#### 自定义的异常处理器`SimpleMappingExceptionResolver`

如果想自定义异常页面，即自定义异常处理器，则需要使用`SimpleMappingExceptionResolver`这个异常处理器。

自定义异常处理机制的两种使用方式：

- （常用）注解方式：

  1. Controller层编写一个控制器类，类上使用`@ControllerAdvice`注解标注，表示这是一个处理异常的控制器。
  2. 在类中编写处理各个异常的控制器方法，方法上用`@ExceptionHandler(异常)`注解标注该方法用于处理哪个异常。
  3. 最后记得**开启注解驱动**。

  ```java
  @ControllerAdvice //它包括了@Controller注解，并且可以指定扫描包的范围
  public class ExceptionController {
      //不同的异常走不同的控制器方法。注解的默认值是根据方法的形参类型来确定的。
      @ExceptionHandler(ClassCastException.class)
      public String tip(Exception e, Model model){
          model.addAttribute("e", e);
          //调转到对应的视图
          return "tip1";
      }
      @ExceptionHandler(ArithmeticException.class)
      public String tip(Exception e){
          return "tip2";
      }
  }
  ```

- XML方式：直接在`springmvc.xml`中配置`SimpleMappingExceptionResolver`。

  ```xml
  <bean class="org.springframework.web.servlet.handler.SimpleMappingExceptionResolver">
      <property name="exceptionMappings">
          <props>
              <!-- 这里配置很多string的键值对，只要任何控制器方法发生该异常，就跳转到对应的逻辑视图 -->
              <prop key="java.lang.Exception">tip</prop>
          </props>
      </property>
      <!-- 将异常信息存储到本次请求的request域，value属性指定域的key，域的value为异常对象Exception -->
      <property name="exceptionAttribute" value="e"/>
  </bean>
  ```

自己写一个异常的页面进行验证。

```html
<!DOCTYPE html>
<!-- 自己写一个异常的html页面 -->
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>出错了</title>
</head>
<body>
<h1>出错了，请联系管理员！</h1>
<div>${e}</div>
</body>
</html>
```

最后，对于没有被捕获的异常，可以在`web.xml`中通过配置`<error-page>`标签来设置处理方式，不至于服务器报错停掉。

## 拦截器

#### 拦截器概述

拦截器（Interceptor）类似于过滤器（Filter），Spring MVC中的拦截器的作用是，**在请求到达控制器方法之前或之后进行拦截**，可以对请求和响应进行一些特定的处理。拦截器可以用于很多场景下：

1.  登录验证：对于需要登录才能访问的网址，使用拦截器可以判断用户是否已登录，如果未登录则跳转到登录页面。 
2.  权限校验：根据用户权限对部分网址进行访问控制，拒绝未经授权的用户访问。 
3.  请求日志：记录请求信息，例如请求地址、请求参数、请求时间等，用于排查问题和性能优化。 
4.  更改响应：可以对响应的内容进行修改，例如添加头信息、调整响应内容格式等。 

拦截器和过滤器的区别在于它们的作用层面不同：

- 过滤器更注重在请求和响应的流程中进行处理，可以修改请求和响应的内容，例如设置编码和字符集、请求头、状态码等。
- 拦截器则更加侧重于对控制器进行前置或后置处理，在请求到达控制器之前或之后进行特定的操作，例如打印日志、权限验证等。

Spring MVC中的拦截器说白了就是，中央调度器和控制器方法之间加的一道过滤网，和过滤器很类似，但是没有过滤器范围广。Spring MVC中所有的拦截器都有3个方法：`preHandle()`、`postHandle()`、`afterCompletion()`。

Filter、Servlet、Interceptor、Controller的执行顺序：

![image2432425245](./assets/image2432425245.png)

注意：Spring MVC中的拦截器是**处理所有经过中央调度器（DispatcherServlet）的请求**。

#### 使用拦截器

1. ##### 定义拦截器

   Spring MVC中的拦截器必须要实现`org.springframework.web.servlet.HandlerInterceptor`接口，其中有三个方法可以进行选择性实现：

   - `preHandle()`：控制器方法之前执行。只有该方法有返回值，`true`放行，`false`拦截。
   - `postHandle()`：控制器方法之后，视图渲染前执行。
   - `afterCompletion()`：视图渲染完成后执行。

2. ##### 启用拦截器

   拦截器的启用有2种方式。

   - （推荐）注解方式：

     Spring MVC的配置类中实现 `WebMvcConfigurer`接口、重写 `addInterceptors` 方法：

     ```java
     import org.springframework.context.annotation.Configuration;
     import org.springframework.web.servlet.config.annotation.InterceptorRegistry;
     import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;
     
     @Configuration
     public class WebConfig implements WebMvcConfigurer {
         @Override
         public void addInterceptors(InterceptorRegistry registry) {
             registry.addInterceptor(new LoginInterceptor())
                     .addPathPatterns("/**")          // 拦截所有路径
                     .excludePathPatterns(            // 排除不需要拦截的路径
                             "/login",
                             "/register",
                             "/static/**",
                             "/error"
                     );
         }
     }
     ```

   - XML方式：

     在 `spring-mvc.xml` 中使用 `<mvc:interceptors>` 标签。

     简单配置，默认拦截所有分发过来的请求：

     ```xml
     <mvc:interceptors>
         <bean class="com.example.interceptor.LoginInterceptor"/>
         <!-- 或者也可以 -->
         <!-- <ref bean="loginInterceptor"/> -->
     </mvc:interceptors>
     ```

     复杂配置，定义哪些路径包含、哪些路径排除掉：

     ```xml
     <mvc:interceptors>
         <mvc:interceptor>
             <!-- 拦截所有路径 -->
             <mvc:mapping path="/**"/>
             <!-- 除了路径以下2种路径 -->
             <mvc:exclude-mapping path="/login"/>
             <mvc:exclude-mapping path="/static/**"/>
             <bean class="com.example.interceptor.LoginInterceptor"/>
         </mvc:interceptor>
     </mvc:interceptors>
     ```

#### 多个拦截器的执行顺序

多个拦截器的执行顺序遵循以下2个原则：

1. 所有的`preHandle()`都返回`true`时，拦截器的顺序根据MVC配置文件中的先后顺序。
2. 只要有一个拦截器`preHandle()`返回`false`，所有的`postHandle()`都不执行。但返回`false`的拦截器的前面的拦截器，会逆序在视图渲染后执行`afterCompletion()`方法。

## SSM整合开发（XML）

1. 创建包结构：![image-20240409195649888](./assets/image-20240409195649888.png)

2. 在`web.xml`中进行配置：

   ```xml
   <?xml version="1.0" encoding="UTF-8"?>
   <web-app xmlns="https://jakarta.ee/xml/ns/jakartaee"
            xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
            xsi:schemaLocation="https://jakarta.ee/xml/ns/jakartaee https://jakarta.ee/xml/ns/jakartaee/web-app_6_0.xsd" version="6.0" metadata-complete="false">
   <!--    注册中央调度器-->
       <servlet>
           <servlet-name>springmvc</servlet-name>
           <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
           <init-param>
               <param-name>contextConfigLocation</param-name>
               <param-value>classpath:springmvc.xml</param-value>
           </init-param>
           <load-on-startup>1</load-on-startup>
       </servlet>
       <servlet-mapping>
           <servlet-name>dispatcherServlet</servlet-name>
           <url-pattern>/</url-pattern>
       </servlet-mapping>
   
   <!--    注册spring的监听器
           ContextLoaderListener监听器会在Web应用程序启动时，创建Spring的根应用程序上下文，
           并将spring容器beanFactory对象存储在Context域中，以便在整个应用程序中共享Spring容器。这样可以确保在整个
           应用程序中都可以访问到Spring管理的Bean，实现了IoC容器的初始化和管理 -->
       <context-param>
           <param-name>contextConfigLocation</param-name>
           <param-value>classpath:applicationContext.xml</param-value>
       </context-param>
       <listener>
           <listener-class>org.springframework.web.context.ContextLoaderListener</listener-class>
       </listener>
   
   <!--    字符编码过滤器-->
       <filter>
           <filter-name>characterEncodingFilter</filter-name>
           <filter-class>org.springframework.web.filter.CharacterEncodingFilter</filter-class>
           <init-param>
               <param-name>encoding</param-name>
               <param-value>UTF-8</param-value>
           </init-param>
           <init-param>
               <param-name>forceRequestEncoding</param-name>
               <param-value>true</param-value>
           </init-param>
           <init-param>
               <param-name>forceResponseEncoding</param-name>
               <param-value>true</param-value>
           </init-param>
       </filter>
       <filter-mapping>
           <filter-name>characterEncodingFilter</filter-name>
           <url-pattern>/*</url-pattern>
       </filter-mapping>
   </web-app>
   ```
   
3. 编写`applicationContext.xml`：（这是spring的核心配置文件）

   ```xml
   <?xml version="1.0" encoding="UTF-8"?>
   <beans xmlns="http://www.springframework.org/schema/beans"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xmlns:context="http://www.springframework.org/schema/context" xmlns:tx="http://www.springframework.org/schema/tx"
          xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd http://www.springframework.org/schema/context https://www.springframework.org/schema/context/spring-context.xsd http://www.springframework.org/schema/tx http://www.springframework.org/schema/tx/spring-tx.xsd">
   <!--    引入jdbc-->
       <context:property-placeholder location="classpath:jdbc.properties"/>
       <context:component-scan base-package="com.itheima.service"/>
   
   <!--    数据源-->
       <bean id="dataSource" class="com.alibaba.druid.pool.DruidDataSource" init-method="init" destroy-method="close">
           <property name="driverClassName" value="${jdbc.driver}"/>
           <property name="url" value="${jdbc.url}"/>
           <property name="username" value="${jdbc.username}"/>
           <property name="password" value="${jdbc.password}"/>
       </bean>
   
   <!--    SqlSessionFactory -->
       <bean id="sqlSessionFactory" class="org.mybatis.spring.SqlSessionFactoryBean">
           <property name="dataSource" ref="dataSource"/>
           <property name="configLocation" value="classpath:mybatis-config.xml"/>
           <!-- mapper文件的位置 -->
           <property name="mapperLocations" value="classpath:com/itheima/mapper/*.xml"/>
           <property name="typeAliasesPackage" value="com.itheima.bean"/>
       </bean>
   
   <!-- mapper文件位置，配置mapper扫描器，主要扫描mapper接口，生成接口的代理Mapper类。然后会自动将mapper实现类对象纳入spring容器的管理，不需要我们手动getMapper了 -->
       <bean class="org.mybatis.spring.mapper.MapperScannerConfigurer">
           <!-- mapper接口的位置 -->
           <property name="basePackage" value="com.itheima.mapper"/>
           <property name="sqlSessionFactoryBeanName" value="sqlSessionFactory"/>
       </bean>
   
       <!-- 配置事务管理器 -->
   	<bean id="txManager" class="org.springframework.jdbc.datasource.DataSourceTransactionManager">
   		<property name="dataSource" ref="dataSource"/>
   	</bean>
   
       <!-- 启用事务注解扫描 -->
   	<tx:annotation-driven transaction-manager="txManager"/>
   </beans>
   ```
   
4. `mybatis-config.xml`核心配置文件只剩下全局的配置了：

   ```xml
   <?xml version="1.0" encoding="UTF-8" ?>
   <!DOCTYPE configuration
           PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
           "http://mybatis.org/dtd/mybatis-3-config.dtd">
   <configuration>
       <!-- 全局设置标签 -->
       <settings>
           <!-- 启用标准日志组件 -->
           <setting name="logImpl" value="STDOUT_LOGGING"/>
           <!-- 开启驼峰命名自动映射 -->
           <setting name="mapUnderscoreToCamelCase" value="true"/>
           <!-- 开启全局懒加载 -->
           <setting name="lazyLoadingEnabled" value="true"/>
       </settings>
   </configuration>
   ```

5. 最后是Spring MVC的核心配置文件`springmvc.xml`：

   ```xml
   <?xml version="1.0" encoding="UTF-8"?>
   <beans xmlns="http://www.springframework.org/schema/beans"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xmlns:context="http://www.springframework.org/schema/context"
          xmlns:mvc="http://www.springframework.org/schema/mvc"
          xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
          http://www.springframework.org/schema/context https://www.springframework.org/schema/context/spring-context.xsd
          http://www.springframework.org/schema/mvc https://www.springframework.org/schema/mvc/spring-mvc.xsd">
   		<!-- 组件扫描，springmvc只负责处理器 -->
       <context:component-scan base-package="com.itheima.handler"/>
   
       <!-- 视图解析器 -->
       <bean class="org.springframework.web.servlet.view.InternalResourceViewResolver">
           <property name="prefix" value="/WEB-INF/jsp/"/>
           <property name="suffix" value=".jsp"/>
       </bean>
   
       <!-- 注解驱动 -->
       <mvc:annotation-driven/>
       <!-- 视图控制器 -->
       <mvc:view-controller path="/test" view-name="index.jsp">
   
       <!-- 配置静态资源处理，mapping指定访问的url，location是资源在本地的地址；可以有多个 -->
       <mvc:resources mapping="/static/**" location="/static/"/>
   </beans>
   ```

## SSM整合开发（全注解）

- #### `web.xml`文件的替代

  > - Servlet3.0规范后新增了一个特性，`web.xml`文件可以不写了。Servlet规范中新加了一个`ServletContainerInitializer`（Servlet容器初始化器）接口，当Tomcat服务器启动的时候，会自动在该项目的源码中找 `ServletContainerInitializer`接口的实现类，找到后实例化对象，并后调用它的`onStartup()`方法来完成Servlet容器（上下文）的初始化，创建所有的Servlet实例。
  >
  > - 编写WebInitializer类实现`ServletContainerInitializer`接口重写`onStartup()`方法：
  >
  >   ```java
  >   public class WebInitializer implements WebApplicationInitializer {
  >       @Override
  >       public void onStartup(ServletContext servletContext) {
  >           // 创建 Spring 应用程序上下文
  >           AnnotationConfigWebApplicationContext springContext = new AnnotationConfigWebApplicationContext();
  >           springContext.register(SpringConfig.class);
  >                         
  >           // 配置 Spring MVC 的中央调度器 DispatcherServlet
  >           AnnotationConfigWebApplicationContext mvcContext = new AnnotationConfigWebApplicationContext();
  >           //让SpringMVC容器拿到ServletContext对象
  >           mvcContext.setServletContext(servletContext);
  >           mvcContext.register(MvcConfig.class);
  >           ServletRegistration.Dynamic servlet = servletContext.addServlet("dispatcherServlet", new DispatcherServlet(mvcContext));
  >           servlet.setLoadOnStartup(1);
  >           servlet.addMapping("/");
  >                         
  >           // 配置字符编码过滤器
  >           FilterRegistration.Dynamic filter = servletContext.addFilter("characterEncodingFilter", CharacterEncodingFilter.class);
  >           filter.setInitParameter("encoding", "UTF-8");
  >           filter.setInitParameter("forceRequestEncoding", "true");
  >           filter.setInitParameter("forceResponseEncoding", "true");
  >           filter.addMappingForUrlPatterns(null, true, "/*");
  >       }
  >   }
  >   ```
  >

  Spring框架中提供了一个对该接口的实现类`SpringServletContainerInitializer`，该实现类的`onStartup()`方法中去加载所有实现了`WebApplicationInitializer`接口的类，该接口下的一个子抽象类`AbstractAnnotationConfigDispatcherServletInitializer`是我们要用的。当我们编写类继承该抽象类，并实现它的抽象方法`onStartup()`后，Tomcat服务器启动时就根据我们写的这个类来初始化Servlet容器（上下文），替代了原来的`web.xml`文件。Spring提供的这种方式，比直接实现`WebApplicationInitializer`的方式更好用：

  ![img23432432](./assets/img23432432.png)

  #### 编写抽象类`AbstractAnnotationConfigDispatcherServletInitializer`的实现类：（不需要web.xml了）

  ```java
  // 写这个配置类就相当于在写web.xml文件
  public class WebAppInitializer extends AbstractAnnotationConfigDispatcherServletInitializer {
      // Spring的配置类
      @Override
      protected Class<?>[] getRootConfigClasses() {
          return new Class[]{SpringConfig.class};//需要在外部有一个spring的配置类，类上有@Configuration标注
      }
      // Spring MVC的配置类
      @Override
      protected Class<?>[] getServletConfigClasses() {
          return new Class[]{SpringMvcConfig.class};//需要在外部有一个SpringMvcConfig的配置类，类上有@Configuration标注
      }
      // 用于配置 DispatcherServlet 的url-pattern，因为这种方式中央调度器已经配置好了，启动时就会创建，容器中叫dispatcherServlet
      @Override
      protected String[] getServletMappings() {
          return new String[]{"/"};
      }
  
  	// 配置过滤器的方法，不设置的话过滤器的urlPattern默认是/*
      @Override
      protected Filter[] getServletFilters() {
          //字符编码过滤器
          CharacterEncodingFilter characterEncodingFilter = new CharacterEncodingFilter();
          characterEncodingFilter.setEncoding("UTF-8");
          characterEncodingFilter.setForceRequestEncoding(true);
          characterEncodingFilter.setForceResponseEncoding(true);
  
          //配置hidden过滤器
          HiddenHttpMethodFilter hiddenHttpMethodFilter = new HiddenHttpMethodFilter();
          return new Filter[]{characterEncodingFilter, hiddenHttpMethodFilter};//注意字符编码过滤器在前
      }
  }
  /*如果希望自定义过滤器的url，可以重写该方法来完成：
  @Override
  protected void registerCharacterEncodingFilter(ServletContext servletContext) {
      FilterRegistration.Dynamic characterEncodingFilter = servletContext.addFilter("characterEncodingFilter", CharacterEncodingFilter.class);
      characterEncodingFilter.setInitParameter("encoding", "UTF-8");
      characterEncodingFilter.setInitParameter("forceEncoding", "true");
      characterEncodingFilter.addMappingForUrlPatterns(EnumSet.allOf(DispatcherType.class), true, "/*");
  }
  */
  ```

- ##### Spring MVC的配置类：

  ```java
  @Configuration
  @ComponentScan("com.itheima.controller")
  // 开启注解驱动
  @EnableWebMvc
  public class SpringMVCConfig implements WebMvcConfigurer {//SpringMVC配置类要用到该接口的方法
      //Thymeleaf视图解析器的配置，注意顺序
      @Bean
      public ThymeleafViewResolver viewResolver(SpringTemplateEngine springTemplateEngine) {
          ThymeleafViewResolver resolver = new ThymeleafViewResolver();
          resolver.setTemplateEngine(springTemplateEngine);
          resolver.setCharacterEncoding("UTF-8");
          resolver.setOrder(1);
          return resolver;
      }
  
      @Bean
      public SpringTemplateEngine templateEngine(SpringResourceTemplateResolver templateResolver) {
          SpringTemplateEngine templateEngine = new SpringTemplateEngine();
          templateEngine.setTemplateResolver(templateResolver);
          return templateEngine;
      }
  
      @Bean
      public SpringResourceTemplateResolver templateResolver(ApplicationContext applicationContext) {
          SpringResourceTemplateResolver resolver = new SpringResourceTemplateResolver();
          resolver.setApplicationContext(applicationContext);
          resolver.setPrefix("/WEB-INF/template/");
          resolver.setSuffix(".html");
          resolver.setTemplateMode(TemplateMode.HTML);
          resolver.setCharacterEncoding("UTF-8");
          resolver.setCacheable(false);//开发时关闭Thymeleaf的缓存
          return resolver;
      }
  
  //    JSP的视图解析器
  //    @Bean
  //    public InternalResourceViewResolver jspViewResolver() {
  //        InternalResourceViewResolver jspViewResolver = new InternalResourceViewResolver();
  //        jspViewResolver.setPrefix("/WEB-INF/template/");
  //        jspViewResolver.setSuffix(".jsp");
  //        return jspViewResolver;
  //    }
  
      //让DefaultServlet来处理静态资源
      @Override
      public void configureDefaultServletHandling(DefaultServletHandlerConfigurer configurer) {
          configurer.enable();
      }
      //让SpringMVC来处理静态资源
  //    @Override
  //    public void addResourceHandlers(ResourceHandlerRegistry registry) {
  //        registry.addResourceHandler("/static/**").addResourceLocations("/static/");
  //        //可以继续注册多个..
  //    }
  
      //视图控制器
      @Override
      public void addViewControllers(ViewControllerRegistry registry) {
          registry.addViewController("/test").setViewName("index.jsp");
          //可以继续配置多个..
      }
  
      //配置拦截器
      @Override
      public void addInterceptors(InterceptorRegistry registry) {
          MyInterceptor myInterceptor = new MyInterceptor();
          registry.addInterceptor(myInterceptor).addPathPatterns("/**").excludePathPatterns("/test");
          //可以继续配置多个..
      }
  }
  ```

- ##### Spring的配置类：（也可以将下面2个配置类的配置都写在SpringConfig配置类中）

  ```java
  @Configuration
  @ComponentScan("com.itheima.service")
  @PropertySource("classpath:jdbc.properties")
  @Import({DataSourceConfig.class, MybatisConfig.class})
  //开启事务的注解驱动
  @EnableTransactionManagement
  public class SpringConfig {
      @Bean("txManager")
      public DataSourceTransactionManager txManager(DataSource dataSource){
          DataSourceTransactionManager txManager = new DataSourceTransactionManager();
          txManager.setDataSource(dataSource);
          return txManager;
      }
  }
  ```

  > `DataSourceConfig.java`：

  ```java
  public class DataSourceConfig {
      @Value("${jdbc.driver}")
      private String driver;
      @Value("${jdbc.url}")
      private String url;
      @Value("${jdbc.username}")
      private String username;
      @Value("${jdbc.password}")
      private String password;
  
      @Bean("dataSource")
      public DataSource getDataSource(){
          DruidDataSource dataSource = new DruidDataSource();
          dataSource.setDriverClassName(driver);
          dataSource.setUrl(url);
          dataSource.setUsername(username);
          dataSource.setPassword(password);
          return dataSource;
      }
      //还有以下的getter and setter...
  }
  ```

  > `MybatisConfig.java`：

  ```java
  public class MybatisConfig {
      @Bean("sqlSessionFactory")
      public SqlSessionFactory sqlSessionFactory(DataSource dataSource) throws Exception {
          SqlSessionFactoryBean sqlSessionFactoryBean = new SqlSessionFactoryBean();
          sqlSessionFactoryBean.setDataSource(dataSource);
          sqlSessionFactoryBean.setTypeAliasesPackage("com.itheima.bean");
          //设置mapper文件的位置
          Resource[] resources = new PathMatchingResourcePatternResolver().getResources("classpath:com/itheima/mapper/*.xml");
          sqlSessionFactoryBean.setMapperLocations(resources);
          //也可以直接返回sqlSessionFactoryBean对象，Spring会自动用该对象创建sqlSessionFactory对象。但此时@Bean的名字是sqlSessionFactoryBean的名字
          return sqlSessionFactoryBean.getObject();
      }
      @Bean
      public MapperScannerConfigurer mapperScannerConfigurer(){
          MapperScannerConfigurer mapperScannerConfigurer = new MapperScannerConfigurer();
          mapperScannerConfigurer.setBasePackage("com.itheima.mapper");
          mapperScannerConfigurer.setSqlSessionFactoryBeanName("sqlSessionFactory");
          return mapperScannerConfigurer;
      }
  }
  ```

------

