## SSM整合开发

接下来我们将SSM框架整合。

#### 环境准备

IDEA 2025.3（2025.3之前的版本不支持junit6）

数据库表t_car：（参考之前Mybatis中的t_car表）

创建一个Java的Maven工程（基于JDK21），`pom.xml`中设置打包方式为`war`：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.example</groupId>
    <artifactId>untitled2</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>war</packaging>

    <properties>
        <maven.compiler.source>21</maven.compiler.source>
        <maven.compiler.target>21</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

</project>
```

再按照下图补齐缺失的目录：

<img src="./assets/image-20270102015513358.png" alt="image-20270102015513358" style="zoom:50%;" />

最后将Tomcat11（至少要11）添加到IDEA中作为启动环境。

#### XML方式

接下来使用XML的方式来初始化一个SSM的JavaWeb工程。

1. `web.xml`中注册Servlet和Filter：

   ```xml
   <?xml version="1.0" encoding="UTF-8"?>
   <web-app xmlns="https://jakarta.ee/xml/ns/jakartaee"
            xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
            xsi:schemaLocation="https://jakarta.ee/xml/ns/jakartaee
                                https://jakarta.ee/xml/ns/jakartaee/web-app_6_1.xsd"
            version="6.1"
            metadata-complete="false">
   
       <!--
       注册Spring的监听器：
           ContextLoaderListener监听器会在Web应用程序启动时，创建Spring的ApplicationContext对象，
           并将这个容器对象存放在Web应用的Context域中，以便在整个应用程序中使用Spring容器
       -->
       <context-param>
           <param-name>contextConfigLocation</param-name>
           <param-value>classpath:applicationContext.xml</param-value>
       </context-param>
       <listener>
           <listener-class>org.springframework.web.context.ContextLoaderListener</listener-class>
       </listener>
   
       <!-- 注册Spring MVC的中央调度器 -->
       <servlet>
           <servlet-name>dispatcher</servlet-name>
           <servlet-class>org.springframework.web.servlet.DispatcherServlet</servlet-class>
           <init-param>
               <param-name>contextConfigLocation</param-name>
               <param-value>classpath:spring-mvc.xml</param-value>
           </init-param>
           <load-on-startup>1</load-on-startup>
       </servlet>
       <servlet-mapping>
           <servlet-name>dispatcher</servlet-name>
           <url-pattern>/</url-pattern>
       </servlet-mapping>
   
       <!-- 字符编码过滤器 -->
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
   
       <!-- 注意：隐藏域过滤器hiddenHttpMethodFilter一定要放在characterEncodingFilter之后 -->
       <filter>
           <filter-name>hiddenHttpMethodFilter</filter-name>
           <filter-class>org.springframework.web.filter.HiddenHttpMethodFilter</filter-class>
       </filter>
       <filter-mapping>
           <filter-name>hiddenHttpMethodFilter</filter-name>
           <url-pattern>/*</url-pattern>
       </filter-mapping>
   </web-app>
   ```

2. `resources`下新建Spring的核心配置文件`applicationContext.xml`：

   ```xml
   <?xml version="1.0" encoding="UTF-8"?>
   <beans xmlns="http://www.springframework.org/schema/beans"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xmlns:context="http://www.springframework.org/schema/context"
          xmlns:tx="http://www.springframework.org/schema/tx"
          xsi:schemaLocation="
              http://www.springframework.org/schema/beans
              https://www.springframework.org/schema/beans/spring-beans.xsd
              http://www.springframework.org/schema/context
              https://www.springframework.org/schema/context/spring-context.xsd
              http://www.springframework.org/schema/tx
              https://www.springframework.org/schema/tx/spring-tx.xsd">
   
       <!-- 1. 扫描 Service 层，排除 Controller（Controller 由 spring-mvc.xml 管） -->
       <context:component-scan base-package="com.example">
           <context:exclude-filter type="annotation"
                                   expression="org.springframework.stereotype.Controller"/>
       </context:component-scan>
   
       <!-- 2. 引入数据库配置文件 -->
       <context:property-placeholder location="classpath:db.properties"/>
   
       <!-- 3. 数据源 -->
       <bean id="dataSource" class="com.alibaba.druid.pool.DruidDataSource"
             init-method="init" destroy-method="close">
           <property name="driverClassName" value="${jdbc.driver}"/>
           <property name="url" value="${jdbc.url}"/>
           <property name="username" value="${jdbc.username}"/>
           <property name="password" value="${jdbc.password}"/>
   
           <!-- 连接池核心参数 -->
           <property name="initialSize" value="5"/>
           <property name="minIdle" value="5"/>
           <property name="maxActive" value="20"/>
           <property name="maxWait" value="60000"/>
   
           <!-- 空闲连接检测 -->
           <property name="timeBetweenEvictionRunsMillis" value="60000"/>
           <property name="minEvictableIdleTimeMillis" value="300000"/>
           <property name="validationQuery" value="SELECT 1"/>
           <property name="testWhileIdle" value="true"/>
           <property name="testOnBorrow" value="false"/>
           <property name="testOnReturn" value="false"/>
       </bean>
   
       <!-- 4. SqlSessionFactory：MyBatis 与 Spring 整合的核心 -->
       <bean id="sqlSessionFactory" class="org.mybatis.spring.SqlSessionFactoryBean">
           <property name="dataSource" ref="dataSource"/>
           <!-- 可选：指向 mybatis-config.xml -->
           <property name="configLocation" value="classpath:mybatis-config.xml"/>
           <!-- 指定 Mapper XML 文件位置 -->
           <property name="mapperLocations" value="classpath:mapper/*.xml"/>
           <!-- 可选：别名配置 -->
           <property name="typeAliasesPackage" value="com.example.bean"/>
       </bean>
   
       <!-- 5. 扫描 Mapper 接口，自动生成代理类的对象后纳入 Spring 容器中，不需要再getMapper了 -->
       <bean class="org.mybatis.spring.mapper.MapperScannerConfigurer">
           <!-- Mapper接口位置 -->
           <property name="basePackage" value="com.example.mapper"/>
           <property name="sqlSessionFactoryBeanName" value="sqlSessionFactory"/>
       </bean>
   
       <!-- 6. 事务管理器 -->
       <bean id="transactionManager"
             class="org.springframework.jdbc.datasource.DataSourceTransactionManager">
           <property name="dataSource" ref="dataSource"/>
       </bean>
   
       <!-- 7. 开启 @Transactional 事务注解扫描 -->
       <tx:annotation-driven transaction-manager="transactionManager"/>
   </beans>
   ```

3. （可选）编写Mybatis的核心配置文件`mybatis-config.xml`：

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

   可以看到`mybatis-config.xml`核心配置文件只剩下全局的配置了。

4. 最后在`resources`下新建Spring MVC的核心配置文件`spring-mvc.xml`：

   ```xml
   <?xml version="1.0" encoding="UTF-8"?>
   <beans xmlns="http://www.springframework.org/schema/beans"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xmlns:context="http://www.springframework.org/schema/context"
          xmlns:mvc="http://www.springframework.org/schema/mvc"
          xsi:schemaLocation="
              http://www.springframework.org/schema/beans
              https://www.springframework.org/schema/beans/spring-beans.xsd
              http://www.springframework.org/schema/context
              https://www.springframework.org/schema/context/spring-context.xsd
              http://www.springframework.org/schema/mvc
              https://www.springframework.org/schema/mvc/spring-mvc.xsd">
   
       <!-- 1. 只扫描 Controller -->
       <context:component-scan base-package="com.example.controller"/>
   
       <!-- 2. 开启 Spring MVC 注解驱动 -->
       <mvc:annotation-driven/>
   
       <!-- 3. 配置静态资源。mapping指定访问的url，location是资源在本地的地址；可以有多个 -->
       <mvc:resources mapping="/static/**" location="/static/"/>
       <!-- 未在static下的静态资源，使用默认的DefaultServlet进行兜底 -->
       <mvc:default-servlet-handler/>
   
       <!-- 4. JSP的视图解析器 -->
       <bean class="org.springframework.web.servlet.view.InternalResourceViewResolver">
           <property name="prefix" value="/WEB-INF/jsp/"/>
           <property name="suffix" value=".jsp"/>
       </bean>
   
       <!-- 5.（可选）视图控制器。可将注册、登录等无业务的jsp请求直接配置在这里，不需要走controller了 -->
       <mvc:view-controller path="/test" view-name="index"/>
   </beans>
   ```

#### 注解方式

接下来使用全注解的方式来初始化一个SSM的JavaWeb工程。

##### 关于`ServletContainerInitializer`接口

在 Servlet 3.0 之前，Spring MVC 要注册 `DispatcherServlet`、`ContextLoaderListener` 等组件，**只能**通过 `web.xml` 声明。Servlet 3.0 引入 `ServletContainerInitializer` 后，容器启动时会通过 SPI 自动发现所有实现类并回调 `onStartup`，框架终于可以在**没有 `web.xml`** 的情况下，用 Java 代码完成组件的注册。

当Tomcat服务器启动的时候，会自动在该项目的源码中找 `ServletContainerInitializer`接口的实现类，找到后实例化对象，并后调用它的`onStartup()`方法来完成Servlet容器（上下文）的初始化，创建所有的Servlet实例。

##### Spring中对`ServletContainerInitializer`接口的封装

```latex
Servlet API 提供：
    └── ServletContainerInitializer (SPI 接口)
            ↑
            │ 实现
            │
SpringMVC 提供：
    └── SpringServletContainerInitializer
            ↑
            │ 调用
            │
SpringMVC 提供的接口：
    └── WebApplicationInitializer (当然，程序员也可以自己编写WebApplicationInitializer的实现，就是代码多一些，继承这个默认的实现，代码量较少)
            ↑
            │ 实现
            │
SpringMVC 提供的默认实现
    └── AbstractAnnotationConfigDispatcherServletInitializer
```

Spring MVC中提供了一个对`ServletContainerInitializer`接口的实现类`SpringServletContainerInitializer`，该实现类的`onStartup()`方法中去加载所有实现了`WebApplicationInitializer`接口的类，该接口下的一个子抽象类`AbstractAnnotationConfigDispatcherServletInitializer`是我们要用的。当我们编写类继承该抽象类，并实现它的抽象方法`onStartup()`后，Tomcat服务器启动时就调用我们写的这个类来初始化Servlet容器（上下文），替代了原来的`web.xml`文件。Spring提供的这种方式，比开发者直接实现`WebApplicationInitializer`的方式更好用。

> 如果我们自己编写类实现`ServletContainerInitializer`接口，得这样写：（很麻烦）
>
> ```java
> public class WebInitializer implements WebApplicationInitializer {
>     @Override
>     public void onStartup(ServletContext servletContext) {
>         // 创建 Spring 应用程序上下文
>         AnnotationConfigWebApplicationContext springContext = new AnnotationConfigWebApplicationContext();
>         springContext.register(SpringConfig.class);
> 
>         // 配置 Spring MVC 的中央调度器 DispatcherServlet
>         AnnotationConfigWebApplicationContext mvcContext = new AnnotationConfigWebApplicationContext();
>         //让SpringMVC容器拿到ServletContext对象
>         mvcContext.setServletContext(servletContext);
>         mvcContext.register(MvcConfig.class);
>         ServletRegistration.Dynamic servlet = servletContext.addServlet("dispatcherServlet", new DispatcherServlet(mvcContext));
>         servlet.setLoadOnStartup(1);
>         servlet.addMapping("/");
> 
>         // 配置字符编码过滤器
>         FilterRegistration.Dynamic filter = servletContext.addFilter("characterEncodingFilter", CharacterEncodingFilter.class);
>         filter.setInitParameter("encoding", "UTF-8");
>         filter.setInitParameter("forceRequestEncoding", "true");
>         filter.setInitParameter("forceResponseEncoding", "true");
>         filter.addMappingForUrlPatterns(null, true, "/*");
>     }
> }
> ```

##### 注解方式整合SSM

1. `config`包下新建`WebAppInitializer`类，实现`AbstractAnnotationConfigDispatcherServletInitializer`接口：

   ```java
   package com.example.config;
   
   import jakarta.servlet.Filter;
   import org.springframework.web.filter.CharacterEncodingFilter;
   import org.springframework.web.filter.HiddenHttpMethodFilter;
   import org.springframework.web.servlet.support.AbstractAnnotationConfigDispatcherServletInitializer;
   
   public class WebAppInitializer extends AbstractAnnotationConfigDispatcherServletInitializer {
   
       // 指定Spring的配置
       @Override
       protected Class<?>[] getRootConfigClasses() {
           return new Class[]{SpringConfig.class};
       }
   
       // 指定SpringMVC的配置
       @Override
       protected Class<?>[] getServletConfigClasses() {
           return new Class[]{SpringMvcConfig.class};
       }
   
       // 配置DispatcherServlet的url-pattern，基于父类的默认配置，它会在容器启动时就创建，存放在容器叫dispatcherServlet
       @Override
       protected String[] getServletMappings() {
           return new String[]{"/"};
       }
   
       // 配置字符编码过滤器以及隐藏域过滤器
       @Override
       protected Filter[] getServletFilters() {
           CharacterEncodingFilter characterEncodingFilter = new CharacterEncodingFilter();
           characterEncodingFilter.setEncoding("UTF-8");
           characterEncodingFilter.setForceRequestEncoding(true);
           characterEncodingFilter.setForceResponseEncoding(true);
           HiddenHttpMethodFilter hiddenHttpMethodFilter = new HiddenHttpMethodFilter();
           // 注册的过滤器默认的url-pattern就是【/*】，并且数组中的顺序不能乱
           return new Filter[]{characterEncodingFilter, hiddenHttpMethodFilter};
       }
   }
   ```

   该类用来代替`web.xml`文件，因此我们要将`web.xml`文件删掉。并且该类对象的生命周期由Tomcat管理（而不是Spring容器）。

2. `config`包下新建Spring的配置类`SpringConfig`：

   ```java
   package com.example.config;
   
   import com.alibaba.druid.pool.DruidDataSource;
   import org.apache.ibatis.logging.stdout.StdOutImpl;
   import org.apache.ibatis.session.SqlSessionFactory;
   import org.mybatis.spring.SqlSessionFactoryBean;
   import org.mybatis.spring.annotation.MapperScan;
   import org.springframework.beans.factory.annotation.Value;
   import org.springframework.context.annotation.*;
   import org.springframework.core.io.support.PathMatchingResourcePatternResolver;
   import org.springframework.jdbc.datasource.DataSourceTransactionManager;
   import org.springframework.stereotype.Controller;
   import org.springframework.transaction.annotation.EnableTransactionManagement;
   
   import javax.sql.DataSource;
   import java.io.IOException;
   
   @Configuration
   @ComponentScan(basePackages = "com.example",
           excludeFilters = {
                   // 排除 Controller：它们属于 SpringMVC 子容器
                   @ComponentScan.Filter(
                           type = FilterType.ANNOTATION,
                           classes = Controller.class),
                   // 排除 SpringMvcConfig：否则根容器（含单元测试上下文）会把
                   // @EnableWebMvc 一并激活，非 Web 环境下因缺少 ServletContext 而启动失败
                   @ComponentScan.Filter(
                           type = FilterType.ASSIGNABLE_TYPE,
                           classes = SpringMvcConfig.class)})
   @PropertySource("classpath:db.properties")
   @MapperScan("com.example.mapper")
   @EnableTransactionManagement
   public class SpringConfig {
       @Value("${jdbc.driver}")
       private String driver;
       @Value("${jdbc.url}")
       private String url;
       @Value("${jdbc.username}")
       private String username;
       @Value("${jdbc.password}")
       private String password;
   
       @Bean(initMethod = "init", destroyMethod = "close")
       public DataSource dataSource() {
           DruidDataSource ds = new DruidDataSource();
           ds.setDriverClassName(driver);
           ds.setUrl(url);
           ds.setUsername(username);
           ds.setPassword(password);
           ds.setInitialSize(5);
           ds.setMinIdle(5);
           ds.setMaxActive(20);
           ds.setMaxWait(60000);
           ds.setValidationQuery("SELECT 1");
           ds.setTestWhileIdle(true);
           return ds;
       }
   
       @Bean("sqlSessionFactory")
       public SqlSessionFactoryBean sqlSessionFactoryBean(DataSource dataSource) throws IOException {
           SqlSessionFactoryBean sqlSessionFactoryBean = new SqlSessionFactoryBean();
           sqlSessionFactoryBean.setDataSource(dataSource);
           sqlSessionFactoryBean.setTypeAliasesPackage("com.example.bean");
           // 指定 Mapper XML 文件位置
           sqlSessionFactoryBean.setMapperLocations(
                   new PathMatchingResourcePatternResolver()
                           .getResources("classpath:mapper/*.xml"));
           // Mybatis核心配置文件中的大多配置都能在Configuration接口中找到，没有的配置就只能用Mybatis的XML核心配置文件了
           org.apache.ibatis.session.Configuration configuration = new org.apache.ibatis.session.Configuration();
           configuration.setMapUnderscoreToCamelCase(true);
           configuration.setLogImpl(StdOutImpl.class);
           configuration.setLazyLoadingEnabled(true);
           sqlSessionFactoryBean.setConfiguration(configuration);
           /*
           直接返回工厂Bean对象，Spring会自动通过它创建sqlSessionFactory对象，这样将该对象交给 Spring 管生命周期的方式更规范。
           也可以返回sqlSessionFactoryBean.getObject();即为sqlSessionFactory对象，但这会让 SqlSessionFactory 在配置类
           初始化阶段就提前创建，不太规范
           */
           return sqlSessionFactoryBean;
       }
   
       @Bean("transactionManager")
       public DataSourceTransactionManager transactionManager(DataSource dataSource) {
           return new DataSourceTransactionManager(dataSource);
       }
   }
   ```

3. `config`包下新建Spring的配置类`SpringMvcConfig`，并实现`WebMvcConfigurer`接口：

   ```java
   package com.example.config;
   
   import org.springframework.context.annotation.*;
   import org.springframework.web.servlet.config.annotation.*;
   import org.springframework.web.servlet.view.InternalResourceViewResolver;
   
   @Configuration
   @ComponentScan("com.example.controller")
   @EnableWebMvc // 代替：<mvc:annotation-driven/>
   /*
       SpringMVC 的配置类通常需要实现一个固定的接口 WebMvcConfigurer，用于配置静态资源、视图控制器等。
       并且使用了 @EnableWebMvc 的类必须实现 WebMvcConfigurer 接口来配置静态资源处理，否则所有静态资源（CSS、JS、图片）都无法访问
   */
   public class SpringMvcConfig implements WebMvcConfigurer {
   
       // 静态资源配置
       @Override
       public void addResourceHandlers(ResourceHandlerRegistry registry) {
           registry.addResourceHandler("/static/**")
                   .addResourceLocations("/static/");
       }
   
       // 未在static下的静态资源，使用默认的DefaultServlet进行兜底
       @Override
       public void configureDefaultServletHandling(DefaultServletHandlerConfigurer configurer) {
           configurer.enable();
       }
   
       // （可选）视图控制器。可将注册、登录等无业务的jsp请求直接配置在这里，不需要走Controller了
       @Override
       public void addViewControllers(ViewControllerRegistry registry) {
           registry.addViewController("/test").setViewName("index");
       }
   
       // JSP的视图解析器
       @Bean
       public InternalResourceViewResolver viewResolver() {
           InternalResourceViewResolver resolver = new InternalResourceViewResolver();
           resolver.setPrefix("/WEB-INF/jsp/");
           resolver.setSuffix(".jsp");
           return resolver;
       }
   
   //    Thymeleaf视图解析器
   //    @Bean
   //    public ThymeleafViewResolver viewResolver() {
   //        ThymeleafViewResolver viewResolver = new ThymeleafViewResolver();
   //        viewResolver.setTemplateEngine(templateEngine());
   //        viewResolver.setCharacterEncoding("UTF-8");
   //        viewResolver.setOrder(1);
   //        return viewResolver;
   //    }
   //
   //    private SpringTemplateEngine templateEngine() {
   //        SpringTemplateEngine engine = new SpringTemplateEngine();
   //        engine.setTemplateResolver(templateResolver());
   //        return engine;
   //    }
   //
   //    @Bean
   //    public SpringResourceTemplateResolver templateResolver() {
   //        SpringResourceTemplateResolver resolver = new SpringResourceTemplateResolver();
   //        resolver.setPrefix("/WEB-INF/templates/");
   //        resolver.setSuffix(".html");
   //        resolver.setTemplateMode(TemplateMode.HTML);
   //        resolver.setCharacterEncoding("UTF-8");
   //        resolver.setCacheable(false);
   //        return resolver;
   //    }
   }
   ```

#### 补全其他内容

以上就是整合SSM的核心内容，接下来我们补上其他代码，用于启动和测试。

> `pom.xml`中添加依赖：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>com.itheima</groupId>
    <artifactId>untitled1</artifactId>
    <version>1.0-SNAPSHOT</version>
    <packaging>war</packaging>

    <properties>
        <maven.compiler.source>21</maven.compiler.source>
        <maven.compiler.target>21</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>

        <spring.version>7.0.12</spring.version>
        <mybatis.version>3.6.0</mybatis.version>
        <mybatis-spring.version>3.0.3</mybatis-spring.version>
        <mysql.version>26.7.0</mysql.version>
        <druid.version>1.2.23</druid.version>
        <servlet.version>6.1.0</servlet.version>
        <lombok.version>1.18.30</lombok.version>
        <junit.version>6.0.1</junit.version>
    </properties>

    <dependencies>
        <!-- Spring 相关依赖 -->
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-context</artifactId>
            <version>${spring.version}</version>
        </dependency>
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-webmvc</artifactId>
            <version>${spring.version}</version>
        </dependency>
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-jdbc</artifactId>
            <version>${spring.version}</version>
        </dependency>
        <dependency>
            <groupId>org.springframework</groupId>
            <artifactId>spring-test</artifactId>
            <version>${spring.version}</version>
            <scope>test</scope>
        </dependency>

        <!-- MyBatis与Spring的集成 -->
        <dependency>
            <groupId>org.mybatis</groupId>
            <artifactId>mybatis</artifactId>
            <version>${mybatis.version}</version>
        </dependency>
        <dependency>
            <groupId>org.mybatis</groupId>
            <artifactId>mybatis-spring</artifactId>
            <version>${mybatis-spring.version}</version>
        </dependency>

        <!-- Mysql驱动 -->
        <dependency>
            <groupId>com.mysql</groupId>
            <artifactId>mysql-connector-j</artifactId>
            <version>${mysql.version}</version>
        </dependency>

        <dependency>
            <groupId>com.alibaba</groupId>
            <artifactId>druid</artifactId>
            <version>${druid.version}</version>
        </dependency>

        <!-- Servlet依赖 -->
        <dependency>
            <groupId>jakarta.servlet</groupId>
            <artifactId>jakarta.servlet-api</artifactId>
            <version>${servlet.version}</version>
            <scope>provided</scope>
        </dependency>

        <!-- lombok依赖 -->
        <dependency>
            <groupId>org.projectlombok</groupId>
            <artifactId>lombok</artifactId>
            <version>${lombok.version}</version>
            <scope>provided</scope>
        </dependency>

        <!-- Junit单元测试 -->
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <version>${junit.version}</version>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <!-- 编译时保留方法参数名，供 Spring MVC 绑定请求参数（如 Integer id） -->
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.13.0</version>
                <configuration>
                    <parameters>true</parameters>
                </configuration>
            </plugin>
        </plugins>
    </build>

</project>
```

> `resources/db.properties`：

```properties
jdbc.driver=com.mysql.cj.jdbc.Driver
jdbc.url=jdbc:mysql://localhost:3306/数据库名?useUnicode=true&characterEncoding=utf8&sslMode=DISABLED&serverTimezone=Asia/Shanghai
jdbc.username=用户名
jdbc.password=密码
```

> `resources/mapper/CarMapper.xml`：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper
        PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.example.mapper.CarMapper">

    <!-- 新增 -->
    <insert id="insert" parameterType="Car" useGeneratedKeys="true" keyProperty="id">
        INSERT INTO t_car (car_num, brand, guide_price, produce_time, car_type)
        VALUES (#{carNum}, #{brand}, #{guidePrice}, #{produceTime}, #{carType})
    </insert>

    <!-- 根据 id 删除 -->
    <delete id="deleteById" parameterType="Integer">
        DELETE
        FROM t_car
        WHERE id = #{id}
    </delete>

    <!-- 根据 id 修改 -->
    <update id="updateById" parameterType="Car">
        UPDATE t_car
        SET car_num      = #{carNum},
            brand        = #{brand},
            guide_price  = #{guidePrice},
            produce_time = #{produceTime},
            car_type     = #{carType}
        WHERE id = #{id}
    </update>

    <!-- 根据 id 查询 -->
    <select id="selectById" parameterType="Integer" resultType="Car">
        SELECT id, car_num, brand, guide_price, produce_time, car_type
        FROM t_car
        WHERE id = #{id}
    </select>

</mapper>

```

> `webapp`下新建`static/test.css`：

```css
/* 静态资源验证文件：由 spring-mvc.xml 中 <mvc:resources mapping="/static/**" location="/static/"/> 提供
   访问地址：{contextPath}/static/test.css */
body {
    font-family: "Microsoft YaHei", Arial, sans-serif;
    margin: 24px;
    background-color: #f7f9fc;
    color: #333;
}

h1 {
    color: #2c5f8a;
    border-bottom: 2px solid #2c5f8a;
    padding-bottom: 8px;
}

h2 {
    color: #2c5f8a;
}

table {
    border-collapse: collapse;
    background-color: #fff;
}

th {
    background-color: #2c5f8a;
    color: #fff;
}

th, td {
    border: 1px solid #b8c9d9;
    padding: 8px 12px;
}

tr:nth-child(even) {
    background-color: #eef4fa;
}

button {
    background-color: #2c5f8a;
    color: #fff;
    border: none;
    padding: 6px 18px;
    cursor: pointer;
}

button:hover {
    background-color: #1d4264;
}

.message {
    color: #1a7a2e;
    font-weight: bold;
    background-color: #eaf7ee;
    border: 1px solid #9fd4ac;
    padding: 10px;
}
```

> `webapp`下新建`static-test.txt`：

```txt
静态资源兜底验证文件
====================

该文件位于 webapp 根目录（不在 /static 目录下），
访问地址：{contextPath}/static-test.txt

由于 web.xml 中 DispatcherServlet 的 url-pattern 是 "/"，会拦截所有请求。
spring-mvc.xml 中配置了 <mvc:default-servlet-handler/>，
未被 HandlerMapping 处理的请求会被转发给 Servlet 容器的 DefaultServlet（如 Tomcat 默认 Servlet），
由它按静态资源方式返回本文件。

如果浏览器能正常显示本文件内容，说明 <mvc:default-servlet-handler/> 配置生效。
```

`WEB-INF`下新建`jsp`目录，在里面添加以下6个JSP文件：

> `index.jsp`：

```jsp
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<html>
<head>
    <title>Index</title>
    <link rel="stylesheet" type="text/css" href="${pageContext.request.contextPath}/static/test.css">
</head>
<body>
<h1>Spring + SpringMVC 配置验证</h1>
<p>welcome</p>

<table>
    <tr>
        <th>#</th>
        <th>验证内容</th>
        <th>对应配置</th>
        <th>操作</th>
    </tr>
    <tr>
        <td>1</td>
        <td>视图控制器：不写 Controller 直接返回 index.jsp</td>
        <td>spring-mvc.xml → mvc:view-controller</td>
        <td><a href="${pageContext.request.contextPath}/test">访问 /test</a></td>
    </tr>
    <tr>
        <td>2</td>
        <td>视图解析器：视图名 car-query 解析到 /WEB-INF/jsp/car-query.jsp</td>
        <td>spring-mvc.xml → InternalResourceViewResolver</td>
        <td><a href="${pageContext.request.contextPath}/car/query">访问 /car/query</a></td>
    </tr>
    <tr>
        <td>3</td>
        <td>Controller 组件扫描 + MVC 注解驱动 + 表单参数绑定</td>
        <td>spring-mvc.xml → context:component-scan、mvc:annotation-driven</td>
        <td><a href="${pageContext.request.contextPath}/car/add">访问 /car/add</a></td>
    </tr>
    <tr>
        <td>4</td>
        <td>Service 扫描 + Mapper 自动扫描 + Druid 数据源 + MyBatis 整合（新增后查询）</td>
        <td>applicationContext.xml → component-scan、dataSource、sqlSessionFactory、MapperScannerConfigurer</td>
        <td><a href="${pageContext.request.contextPath}/car/add">新增车辆</a> |
            <a href="${pageContext.request.contextPath}/car/query">查询车辆</a></td>
    </tr>
    <tr>
        <td>5</td>
        <td>声明式事务：提交 2 条 / 回滚 2 条（查 t_car 表确认）</td>
        <td>applicationContext.xml → transactionManager、tx:annotation-driven</td>
        <td><a href="${pageContext.request.contextPath}/car/tx">事务验证页</a></td>
    </tr>
    <tr>
        <td>6</td>
        <td>静态资源映射 /static/**（本页样式即来自 test.css）</td>
        <td>spring-mvc.xml → mvc:resources</td>
        <td><a href="${pageContext.request.contextPath}/static/test.css">查看 /static/test.css</a></td>
    </tr>
    <tr>
        <td>7</td>
        <td>默认 Servlet 兜底（webapp 根目录下的静态文件）</td>
        <td>spring-mvc.xml → mvc:default-servlet-handler</td>
        <td><a href="${pageContext.request.contextPath}/static-test.txt">查看 /static-test.txt</a></td>
    </tr>
    <tr>
        <td>8</td>
        <td>字符编码过滤器：中文请求 / 中文响应不乱码</td>
        <td>web.xml → CharacterEncodingFilter</td>
        <td><a href="${pageContext.request.contextPath}/encoding-test">中文响应测试</a></td>
    </tr>
    <tr>
        <td>9</td>
        <td>隐藏域过滤器：POST + _method=PUT/DELETE 进入 @PutMapping/@DeleteMapping</td>
        <td>web.xml → HiddenHttpMethodFilter</td>
        <td><a href="${pageContext.request.contextPath}/car/update">更新页</a> |
            <a href="${pageContext.request.contextPath}/car/delete">删除页</a></td>
    </tr>
</table>

<p>提示：执行 SQL 时控制台会打印 SQL 语句（mybatis-config.xml → logImpl=STDOUT_LOGGING）。</p>
</body>
</html>
```

> `car-add.jsp`：

```jsp
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<html>
<head>
    <title>新增车辆</title>
    <link rel="stylesheet" type="text/css" href="${pageContext.request.contextPath}/static/test.css">
</head>
<body>
<h2>新增车辆（验证中文编码过滤器）</h2>
<p><a href="${pageContext.request.contextPath}/">&larr; 返回首页</a></p>

<p>表单默认值带中文，提交后返回的提示信息中若中文正常显示，说明 CharacterEncodingFilter 生效。</p>

<form action="${pageContext.request.contextPath}/car/doAdd" method="post">
    <table>
        <tr><td>车牌号 carNum</td><td><input type="text" name="carNum" value="京A88888"></td></tr>
        <tr><td>品牌 brand</td><td><input type="text" name="brand" value="丰田"></td></tr>
        <tr><td>指导价 guidePrice</td><td><input type="text" name="guidePrice" value="20.59"></td></tr>
        <tr><td>出厂日期 produceTime</td><td><input type="text" name="produceTime" value="2027-01-01"></td></tr>
        <tr><td>车型 carType</td><td><input type="text" name="carType" value="轿车"></td></tr>
        <tr><td colspan="2"><button type="submit">提交新增</button></td></tr>
    </table>
</form>

<p class="message">${message}</p>
</body>
</html>
```

> `car-delete.jsp`：

```jsp
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<html>
<head>
    <title>删除车辆</title>
    <link rel="stylesheet" type="text/css" href="${pageContext.request.contextPath}/static/test.css">
</head>
<body>
<h2>删除车辆（验证 HiddenHttpMethodFilter：POST + _method=DELETE）</h2>
<p><a href="${pageContext.request.contextPath}/">&larr; 返回首页</a></p>

<p>本表单用 POST 提交，附带隐藏域 <code>_method=DELETE</code>，由 web.xml 中的
    HiddenHttpMethodFilter 转成 DELETE 请求进入 <code>@DeleteMapping("/doDelete")</code>。
    若返回“已删除”提示，说明该过滤器生效。</p>

<form action="${pageContext.request.contextPath}/car/doDelete" method="post">
    <input type="hidden" name="_method" value="DELETE">
    id（要删除的记录）：<input type="number" name="id" value="1" required>
    <button type="submit">提交删除</button>
</form>

<p class="message">${message}</p>
</body>
</html>
```

> `car-query.jsp`：

```jsp
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<html>
<head>
    <title>车辆查询</title>
    <link rel="stylesheet" type="text/css" href="${pageContext.request.contextPath}/static/test.css">
</head>
<body>
<h2>按 id 查询车辆</h2>
<p><a href="${pageContext.request.contextPath}/">&larr; 返回首页</a></p>

<form action="${pageContext.request.contextPath}/car/doQuery" method="post">
    id：<input type="number" name="id" value="1" required>
    <button type="submit">查询</button>
</form>

<p class="message">${message}</p>

<% if (request.getAttribute("car") != null) { %>
<table>
    <tr><th>字段</th><th>值</th></tr>
    <tr><td>id</td><td>${car.id}</td></tr>
    <tr><td>carNum</td><td>${car.carNum}</td></tr>
    <tr><td>brand</td><td>${car.brand}</td></tr>
    <tr><td>guidePrice</td><td>${car.guidePrice}</td></tr>
    <tr><td>produceTime</td><td>${car.produceTime}</td></tr>
    <tr><td>carType</td><td>${car.carType}</td></tr>
</table>
<% } %>
</body>
</html>
```

> `car-tx.jsp`：

```jsp
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<html>
<head>
    <title>事务验证</title>
    <link rel="stylesheet" type="text/css" href="${pageContext.request.contextPath}/static/test.css">
</head>
<body>
<h2>声明式事务验证（@Transactional）</h2>
<p><a href="${pageContext.request.contextPath}/">&larr; 返回首页</a></p>

<p>验证 applicationContext.xml 中的 transactionManager + tx:annotation-driven。
    每个按钮都会通过 CarService 的 @Transactional 方法向 t_car 表插入 2 条记录，
    请执行前后对比数据库 t_car 表中的数据：</p>
<ul>
    <li><b>事务提交</b>：执行后 t_car 表中应<b>新增</b>车号 TX-COMMIT-1、TX-COMMIT-2 两条记录；</li>
    <li><b>事务回滚</b>：方法内插入 2 条后故意抛异常，执行后 t_car 表中应<b>没有</b>
        车号 TX-ROLLBACK-1、TX-ROLLBACK-2 的记录。</li>
</ul>

<form action="${pageContext.request.contextPath}/car/txCommit" method="post">
    <button type="submit">事务提交验证（新增 2 条，正常提交）</button>
</form>
<br>
<form action="${pageContext.request.contextPath}/car/txRollback" method="post">
    <button type="submit">事务回滚验证（新增 2 条后抛异常，应回滚）</button>
</form>

<p class="message">${message}</p>
</body>
</html>
```

> `car-update.jsp`：

```jsp
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<html>
<head>
    <title>修改车辆</title>
    <link rel="stylesheet" type="text/css" href="${pageContext.request.contextPath}/static/test.css">
</head>
<body>
<h2>修改车辆（验证 HiddenHttpMethodFilter：POST + _method=PUT）</h2>
<p><a href="${pageContext.request.contextPath}/">&larr; 返回首页</a></p>

<p>本表单用 POST 提交，附带隐藏域 <code>_method=PUT</code>，由 web.xml 中的
    HiddenHttpMethodFilter 转成 PUT 请求进入 <code>@PutMapping("/doUpdate")</code>。
    若返回“更新成功”提示，说明该过滤器生效。</p>

<form action="${pageContext.request.contextPath}/car/doUpdate" method="post">
    <input type="hidden" name="_method" value="PUT">
    <table>
        <tr><td>id（要修改的记录）</td><td><input type="number" name="id" value="1" required></td></tr>
        <tr><td>车牌号 carNum</td><td><input type="text" name="carNum" value="京B66666"></td></tr>
        <tr><td>品牌 brand</td><td><input type="text" name="brand" value="本田"></td></tr>
        <tr><td>指导价 guidePrice</td><td><input type="text" name="guidePrice" value="22.99"></td></tr>
        <tr><td>出厂日期 produceTime</td><td><input type="text" name="produceTime" value="2027-02-02"></td></tr>
        <tr><td>车型 carType</td><td><input type="text" name="carType" value="SUV"></td></tr>
        <tr><td colspan="2"><button type="submit">提交修改</button></td></tr>
    </table>
</form>

<p class="message">${message}</p>
</body>
</html>
```

添加单元测试类`CarMapperTest`：

```java
package com.example;

import com.example.bean.Car;
import com.example.config.SpringConfig;
import com.example.mapper.CarMapper;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.test.context.junit.jupiter.SpringJUnitConfig;
import org.springframework.transaction.annotation.Transactional;

import static org.junit.jupiter.api.Assertions.*;

/**
 * CarMapper 单元测试。
 *
 * 说明：
 * 1. 类上的 @Transactional 会让每个测试方法运行在独立事务中，方法结束后自动回滚
 *    （Spring Test 默认行为），不会向真实数据库写入任何数据；
 * 2. 每个方法先插入一条属于自己的数据，再用插入后回填的自增 id 操作，
 *    不依赖库中已有记录，也不依赖其他测试方法的执行顺序。
 */
@SpringJUnitConfig(SpringConfig.class)
// XML方式使用：@SpringJUnitConfig(locations = "classpath:applicationContext.xml")
@Transactional
public class CarMapperTest {

    @Autowired
    private CarMapper carMapper;

    /** 构造一条测试用车辆记录 */
    private Car buildCar(String carNum) {
        Car car = new Car();
        car.setCarNum(carNum);
        car.setBrand("丰田");
        car.setGuidePrice(20.59);
        car.setProduceTime("2024-01-01");
        car.setCarType("轿车");
        return car;
    }

    @Test
    void testInsert() {
        Car car = buildCar("京A12345");

        int rows = carMapper.insert(car);
        assertEquals(1, rows);
        // useGeneratedKeys="true" keyProperty="id"：插入后自增主键应回填到对象中
        assertNotNull(car.getId());
    }

    @Test
    void testSelectById() {
        Car inserted = buildCar("京A12345");
        carMapper.insert(inserted);

        Car car = carMapper.selectById(inserted.getId());
        assertNotNull(car);
        assertEquals("京A12345", car.getCarNum());
        assertEquals("丰田", car.getBrand());
    }

    @Test
    void testUpdateById() {
        Car inserted = buildCar("京A12345");
        carMapper.insert(inserted);

        Car update = buildCar("京B67890");
        update.setId(inserted.getId());
        update.setBrand("本田");
        update.setGuidePrice(22.99);
        update.setProduceTime("2024-06-01");
        update.setCarType("SUV");

        int rows = carMapper.updateById(update);
        assertEquals(1, rows);

        Car car = carMapper.selectById(inserted.getId());
        assertNotNull(car);
        assertEquals("京B67890", car.getCarNum());
        assertEquals("本田", car.getBrand());
    }

    @Test
    void testDeleteById() {
        Car inserted = buildCar("京A12345");
        carMapper.insert(inserted);

        int rows = carMapper.deleteById(inserted.getId());
        assertEquals(1, rows);
        assertNull(carMapper.selectById(inserted.getId()));
    }
}
```

> `bean`目录下新建`Car`类：

```java
package com.example.bean;

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

@Data // 自动生成 getter/setter/toString/equals/hashCode
@NoArgsConstructor // 无参构造
@AllArgsConstructor // 全参构造
@Builder // 建造者模式
public class Car {
    private Integer id;
    private String carNum;
    private String brand;
    private Double guidePrice;
    private String produceTime;
    private String carType;
}
```

> `controller`目录下新建`IndexController`、`CarController`：

```java
package com.example.controller;

import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.ResponseBody;

/**
 * 首页与通用验证接口，用于验证 spring-mvc.xml / web.xml 中的配置。
 * 注意：该类位于 com.example.controller 包，由 spring-mvc.xml 的
 * context:component-scan 扫描（applicationContext.xml 会排除 @Controller）。
 */
@Controller
public class IndexController {

    /**
     * 验证 InternalResourceViewResolver（prefix=/WEB-INF/jsp/，suffix=.jsp）：
     * 返回视图名 "index"，最终转发到 /WEB-INF/jsp/index.jsp
     */
    @GetMapping({"/", "/index"})
    public String index() {
        return "index";
    }

    /**
     * 验证 web.xml 中 CharacterEncodingFilter 的 forceResponseEncoding：
     * 浏览器中显示的中文不乱码即为通过。
     */
    @ResponseBody
    @GetMapping(value = "/encoding-test", produces = "text/plain;charset=UTF-8")
    public String encodingTest() {
        return "中文响应测试：这段中文没有乱码，说明 CharacterEncodingFilter（UTF-8）生效。";
    }
}
```

```java
package com.example.controller;

import com.example.bean.Car;
import com.example.service.CarService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.*;

/**
 * 车辆管理 Controller，用于验证 spring-mvc.xml / web.xml 中的配置：
 * 1. spring-mvc.xml 的 context:component-scan（com.example.controller）能扫描到本类；
 * 2. mvc:annotation-driven 支持 @GetMapping/@PostMapping/@PutMapping/@DeleteMapping 与表单参数绑定；
 * 3. InternalResourceViewResolver 把视图名解析到 /WEB-INF/jsp/xxx.jsp；
 * 4. 能通过 @Autowired 注入父容器（applicationContext.xml）中的 CarService，
 *    间接验证两个容器的父子关系与 Service 层扫描配置；
 * 5. web.xml 的 HiddenHttpMethodFilter：表单 POST + _method=PUT/DELETE 进入 @PutMapping/@DeleteMapping；
 * 6. web.xml 的 CharacterEncodingFilter：表单提交中文不乱码（新增功能）。
 */
@Controller
@RequestMapping("/car")
public class CarController {

    @Autowired
    private CarService carService;

    /* ==================== 页面（验证视图解析器） ==================== */

    @GetMapping("/query")
    public String queryPage() {
        return "car-query";
    }

    @GetMapping("/add")
    public String addPage() {
        return "car-add";
    }

    @GetMapping("/update")
    public String updatePage() {
        return "car-update";
    }

    @GetMapping("/delete")
    public String deletePage() {
        return "car-delete";
    }

    @GetMapping("/tx")
    public String txPage() {
        return "car-tx";
    }

    /* ==================== 功能 ==================== */

    /**
     * 查询：验证 Mapper 注入、typeAliasesPackage 别名、mapUnderscoreToCamelCase 驼峰映射。
     */
    @PostMapping("/doQuery")
    public String doQuery(@RequestParam(value = "id", required = false) Integer id, Model model) {
        if (id == null) {
            model.addAttribute("message", "请输入 id");
            return "car-query";
        }
        Car car = carService.getById(id);
        if (car == null) {
            model.addAttribute("message", "未查询到 id=" + id + " 的记录");
        } else {
            model.addAttribute("car", car);
            model.addAttribute("message", "查询成功（验证 Mapper 注入 + 别名 Car + 驼峰映射 OK）");
        }
        return "car-query";
    }

    /**
     * 新增：表单中带中文，保存后再查询，若中文正常则 CharacterEncodingFilter 生效。
     */
    @PostMapping("/doAdd")
    public String doAdd(Car car, Model model) {
        carService.add(car);
        model.addAttribute("message",
                "新增成功！品牌 = " + car.getBrand() + "，车型 = " + car.getCarType()
                        + "（若此处中文正常显示，说明 CharacterEncodingFilter 生效）");
        return "car-add";
    }

    /**
     * 修改：由表单 POST + 隐藏域 _method=PUT 触发，
     * 能进入本方法即说明 HiddenHttpMethodFilter 生效。
     */
    @PutMapping("/doUpdate")
    public String doUpdate(Car car, Model model) {
        carService.update(car);
        model.addAttribute("message",
                "更新成功！能进入 @PutMapping 说明 HiddenHttpMethodFilter（_method=PUT）生效");
        return "car-update";
    }

    /**
     * 删除：由表单 POST + 隐藏域 _method=DELETE 触发，
     * 能进入本方法即说明 HiddenHttpMethodFilter 生效。
     */
    @DeleteMapping("/doDelete")
    public String doDelete(@RequestParam("id") Integer id, Model model) {
        carService.delete(id);
        model.addAttribute("message",
                "已删除 id=" + id + "！能进入 @DeleteMapping 说明 HiddenHttpMethodFilter（_method=DELETE）生效");
        return "car-delete";
    }

    /**
     * 事务提交验证：@Transactional 方法插入 2 条记录正常返回，
     * 数据库中应出现车号 TX-COMMIT-1 / TX-COMMIT-2 两条记录。
     */
    @PostMapping("/txCommit")
    public String txCommit(Model model) {
        carService.addTwoCarsInTx(buildTxCar("TX-COMMIT-1"), buildTxCar("TX-COMMIT-2"));
        model.addAttribute("message",
                "事务提交完成：数据库 t_car 表中应出现车号 TX-COMMIT-1、TX-COMMIT-2 两条记录。"
                        + "若出现，说明 @Transactional + transactionManager 提交生效");
        return "car-tx";
    }

    /**
     * 事务回滚验证：@Transactional 方法插入 2 条记录后抛异常，
     * 数据库中不应出现车号 TX-ROLLBACK-1 / TX-ROLLBACK-2。
     */
    @PostMapping("/txRollback")
    public String txRollback(Model model) {
        try {
            carService.addTwoCarsThenRollback(buildTxCar("TX-ROLLBACK-1"), buildTxCar("TX-ROLLBACK-2"));
            model.addAttribute("message", "异常未抛出，请检查 CarService.addTwoCarsThenRollback 是否被正确调用");
        } catch (RuntimeException e) {
            model.addAttribute("message",
                    "已捕获业务异常：" + e.getMessage()
                            + "。此时数据库 t_car 表中不应出现 TX-ROLLBACK-1、TX-ROLLBACK-2，"
                            + "若未出现说明 @Transactional 回滚生效");
        }
        return "car-tx";
    }

    /** 构造一条事务验证用的车辆记录（带中文，顺带验证编码） */
    private Car buildTxCar(String carNum) {
        Car car = new Car();
        car.setCarNum(carNum);
        car.setBrand("测试品牌·中文验证");
        car.setGuidePrice(9.99);
        car.setProduceTime("2027-01-01");
        car.setCarType("测试车型");
        return car;
    }
}
```

> `mapper`目录下新增接口`CarMapper`：

```java
package com.example.mapper;

import com.example.bean.Car;
import org.apache.ibatis.annotations.Param;

public interface CarMapper {

    /** 新增 */
    int insert(Car car);

    /** 根据 id 删除 */
    int deleteById(@Param("id") Integer id);

    /** 根据 id 修改 */
    int updateById(Car car);

    /** 根据 id 查询 */
    Car selectById(@Param("id") Integer id);
}
```

> `service`目录下新增`CarService`类：

```java
package com.example.service;

import com.example.bean.Car;
import com.example.mapper.CarMapper;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

/**
 * Service 层，用于验证 applicationContext.xml 中的以下配置：
 * 1. context:component-scan（com.example，排除 @Controller）能把 @Service 纳入 Spring 容器；
 * 2. MapperScannerConfigurer 扫描 com.example.mapper，可直接 @Autowired 注入 Mapper 代理对象；
 * 3. Druid 数据源 + SqlSessionFactory（mybatis-config.xml / mapper/*.xml / 别名包）能正常执行 SQL；
 * 4. tx:annotation-driven + transactionManager，@Transactional 事务提交 / 回滚生效。
 */
@Service
public class CarService {

    @Autowired
    private CarMapper carMapper;

    /** 查询单条：验证 SqlSessionFactory 的 typeAliasesPackage、驼峰映射、mapper XML */
    public Car getById(Integer id) {
        return carMapper.selectById(id);
    }

    /** 新增 */
    public int add(Car car) {
        return carMapper.insert(car);
    }

    /** 修改 */
    public int update(Car car) {
        return carMapper.updateById(car);
    }

    /** 删除 */
    public int delete(Integer id) {
        return carMapper.deleteById(id);
    }

    /**
     * 事务提交验证：连续插入 2 条记录后正常返回，
     * 若数据库最终出现这 2 条记录，说明 @Transactional 事务提交生效。
     */
    @Transactional(rollbackFor = Exception.class)
    public void addTwoCarsInTx(Car car1, Car car2) {
        carMapper.insert(car1);
        carMapper.insert(car2);
    }

    /**
     * 事务回滚验证：插入 2 条记录后故意抛出运行时异常，
     * 若数据库中没有出现这 2 条记录，说明 @Transactional 事务回滚生效。
     */
    @Transactional(rollbackFor = Exception.class)
    public void addTwoCarsThenRollback(Car car1, Car car2) {
        carMapper.insert(car1);
        carMapper.insert(car2);
        throw new RuntimeException("故意抛出异常，用于验证事务回滚");
    }
}
```

以上就是所有代码，接下来启动Tomcat11即可验证功能：

![image-20270102024633029](./assets/image-20270102024633029.png)

**另外，大家再思考一下，虽然以上 SSM 框架集成时可以通过全注解的方式，方便了不少，但搭建过程仍然很繁琐，还是要编写大量的配置，例如我们编写了 `web.xml` 的配置 `WebAppInitializer`，Spring 的配置 `SpringConfig`，SpringMVC 的配置`SpringMvcConfig`，包括 SSM 集成时，依赖也是我们自己手动引入的，手动引入依赖难免存在依赖版本兼容的问题**。

**有没有人写一个开源项目，能够帮我们自动引入一套完全兼容的 SSM 依赖，能不能帮我们写好默认的 Spring 配置，默认的 SpringMVC 的配置，默认的 Web 配置，这样我们直接使用 Maven 的继承机制，继承这个开源项目，立即就可以开始写项目的业务代码了，不需要我们在环境搭建方面浪费太多的时间**。

**答案是：有这样的开源项目，它就是 SpringBoot**。

------

