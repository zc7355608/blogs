## MyBatis中的参数

其实`#{}`中的完整写法是：

```java
#{name,javaType=String,jdbcType=VARCHAR}
```

表示`name`参数的Java类型为`String`，对应SQL的类型是`varchar`。这里指定的类型、包括SQL标签中的`parameterType`属性，都是用来帮助Mybatis对参数进行类型推断的。大多数情况下它们都可以省略，因为Mybatis它有强大的自动类型推断机制，所以了解即可。

我们之前只讲了Mapper文件的占位符`#{}`里面，可以传POJO对象或者Map集合，接下来我们看下还可以传哪些类型的参数。

#### 单个参数

如果是单个以下类型的参数，此时SQL中可以不用指定`parameterType`属性，Mybatis可以做**类型的自动推断**。

- **单个简单类型**：`byte/short/int/long/float/double/boolean/char`以及它们各自的包装类型，还有`String、java.util.Date、java.sql.Date`。
- **单个Map类型**：`#{}`里写Map的`key`。注意**map的key只能是`String`类型**。
- **单个POJO类**：`#{}`里写POJO类的属性名，底层会调用POJO类中对应的`getter()`方法进行传值。

#### 多个参数

有时我们需要给SQL传多个参数，但是`sqlSession`的方法中只能传单个参数（Map、POJO..），怎么办？

我们可以将多个参数封装到一个`Map<String, Object>`集合里，指定Map集合的`key`为`String`的arg1、arg2..，将Map集合作为单个参数传给`sqlSession`对象的方法中。此时Mapper文件中用arg0、arg1...来取Map中的数据就行了。

但问题是：现在我们自己不写Mapper实现类了，直接用Mybatis生成的，sqlSession对象的方法是Mybatis生成的Mapper实现类在调用。这怎么办呢？

其实Mybatis为我们考虑到了这一点，它底层的原理和上面是一样的：Mybatis会帮我们将接口方法中的多个参数，先进行封装。它底层会创建一个`Map<String, Object>`，将接口的多个参数封装到这个Map中，其中Map的key是`#{arg0}`、`#{arg1}`...或`#{param1}`、`#{param2}`..这样的形式。

> 注意：Mybatis 3.4.2 之前的版本参数命名不是这样的，要用`#{0}`和`#{1}`这种方式取参数。

但是它封装的这种方式可读性太差了，能不能自定义Map的`key`呢？

可以，在参数前用注解`@param()`。这相当于告诉Mybatis，我的这些参数，存到Map中时，用我给这个key来存。例如下面的接口：

```java
import org.apache.ibatis.annotations.Param;
...

List<Student> selectByNameAndAge(@Param(value="name") String name, @Param("age") int age);
```

> 注意：如果形参是**单个**数组或List集合，Mybatis的`getMapper()`会自动将其封装为只有一个元素的Map，可以用`#{array}`或`#{list}`来取这个数组或List集合。不过建议手动加`@Param()`注解指定数组或List集合在Map中的键名。

## MyBatis中的结果集

我们之前用`sqlSession`的`selectOne()`查询单条数据时，返回结果用POJO类来接收的；用`sqlSession`的`selectList()`查询多条数据时，返回结果用`List<>`来接收的。

但如果没有合适的POJO类，也可以**用`Map<String, Object>`集合来接收单条数据**，字段名作Map的key（必须是`String`），值做Map的value。一个Map对应一条查询结果。对应的，如果有多条数据，`sqlSession`对象的`selectList()`返回的结果也可以用`List<Map>`来接收。

当我们用`List<Map>`来接收多条数据时，有时候取数据不太方便。此时也可以用大`Map<K, Map>`接收数据，key是数据的描述信息，Map是数据。通常我们会将查询结果的主键当作大Map的key，例如：

```java
// 通过注解，将结果集字段id的值，作为整个大map的key
@MapKey("id")
Map<Integer, Map<String, Object>> selectAllRetMap();
```

并且可以在接口上用`@MapKey("id")`注解来指定使用结果集中某个列字段的值来作为Map的key。

还有一个问题是，我们之前查询时发现，POJO类属性名和结果集的字段名对不上，还必须要用`as`起别名，现在有更好的方式：

- 全局开启**驼峰命名自动映射**。在`mybatis-config.xml`中进行配置：

  ```xml
  <settings>
      <!-- 开启驼峰命名自动映射 -->
      <setting name="mapUnderscoreToCamelCase" value="true"/>
  </settings>
  ```

  使用这种方式的**前提是**：POJO类的属性名遵循Java的驼峰命名规范，数据库表的字段名遵循SQL的命名规范。

  - Java命名规范：首字母小写，后面每个单词首字母大写，遵循小驼峰命名方式；
  - SQL命名规范：全部小写，单词之间采用下划线分割；

- **`resultMap`结果映射**：在SQL语句的Mapper文件中，通过配置`<resultMap>`结果映射标签，然后在`<select>`标签中通过`resultMap`属性关联上这个结果映射标签即可：

  ```xml
  <!-- resultMap:
      id：这个结果映射的标识，作为select标签的resultMap属性的值。
      type：结果集要映射成Java的什么类型。可以使用别名
  -->
  <resultMap id="selectAllResultMap" type="Car">
      <!-- 对象的唯一标识，官方解释是：为了提高Mybatis的性能。建议写上 -->
      <id column="id" property="id"/>
      <result column="car_num" property="carNum"/>
      <!-- 当属性名和数据库列名一致时，可以省略，但建议都写上 -->
      <result column="brand" property="brand"/>
      <result column="guide_price" property="guidePrice"/>
      <result column="produce_time" property="produceTime"/>
      <!-- javaType用来指定属性的类型，可以用别名。jdbcType用来指定列类型。这俩一般都可以省略 -->
      <result column="car_type" property="carType" javaType="string" jdbcType="VARCHAR"/>
  </resultMap>
  
  <!-- resultMap属性的值必须和resultMap标签中id属性值一致，建议命名为sqlid+ResultMap -->
  <select id="selectAll" resultMap="selectAllResultMap">
  		select * from t_car
  </select>
  ```
  
  其中：
  
  - `<resultMap>`的`id`标识唯一的结果映射，`type`属性表示结果要映射为Java的哪个类型（支持别名）。
  
  - `<resultMap>`中的`<result>`标签用于指定，每个数据库列名与Java类的每个属性之间的映射关系。`column`表示列名，`property`表示Java类的属性名。
  
    > 当属性名和数据库列名一致时，`<result>`标签可以省略，但建议显式地写上增加可读性。
  
  - `<result>`标签的`javaType`可以进一步指定属性的类型，`jdbcType`可以进一步指定列字段在数据库中的类型，这两个属性通常可以省略。
  
  - `<resultMap>`中的`<id>`标签用于指定Java对象的唯一标识，官方解释是：为了提高Mybatis的性能。建议加上。
  
  有了`<resultMap>`标签指定了映射关系之后，`<select>`标签就可以通过`resultMap`属性关联上这个`<resultMap>`的`id`了。

## 动态SQL

有的业务场景，也需要SQL语句能够进行动态拼接，为了让SQL语句更加灵活，Mybatis提供了很多标签：

- `<if>`：根据条件来拼接SQL。其中`<if>`标签的`test`属性是必须的，值是`false`或`true`；如果`test`为`true`，则`<if>`标签中内容会进行拼接，反之则不会。

  ```xml
  <select id="selectByMultiCondition" resultType="car">
      select * from t_car where 1=1 //这里要加一个恒成立条件，如果不加这个条件，3个条件都不成立此时sql语句最后会有一个where关键字
      <if test="brand != null and brand != ''">
          and brand like "%"#{brand}"%"
      </if>
      <if test="guidePrice != null and guidePrice != ''">
          and guide_price >= #{guidePrice}
      </if>
      <if test="carType != null and carType != ''">
          and car_type = #{carType}
      </if>
  </select>
  ```

  注意：（以下属性其他SQL标签中也有）

  1. `test`属性中使用的是 **OGNL（Object-Graph Navigation Language）表达式**，既不是纯粹的 Java 语法，也不是 SQL 语法。其中的“且”只能用`and`来表示，因为在`.xml`文件中`&`是元字符。不过这种语法和Java很相似，用到时再翻文档即可。
  2. `test`中可以使用的变量和`#{}`中保持一致。

- `<where>`：它的作用是让`where`子句更加动态智能；当于`<where>`标签中有内容时，会自动生成`where`关键字（没内容没效果），并且会自动去除内容**前面**多余的`and`或`or`。

  ```xml
  <select id="selectByMultiCondition" resultType="car">
  	select * from t_car
  	<where>//where标签时专门负责where子句的动态生成的，最前面的这个and/or关键字会根据需去掉
  		<if test="brand != null and brand != ''">
  			and brand like "%"#{brand}"%"
  		</if>
  		<if test="guidePrice != null and guidePrice != ''">
  			and guide_price >= #{guidePrice}
  		</if>
  		<if test="carType != null and carType != ''">
  			and car_type = #{carType}
  		</if>
  	</where>
  </select>
  ```

- `<trim>`：给标签里的内容加上或去除前缀。`<trim>`标签有四个属性，`prefix`加前缀，`suffix`加后缀，`prefixOverrides`删除前缀，`suffixOverrides`删除后缀：

  ```xml
  <select id="selectByMultiCondition" resultType="car">
  	select * from t_car
  	
  	<trim prefix="where" suffixOverrides="and|or">
  		<if test="brand != null and brand != ''">
  			brand like "%"#{brand}"%" and
  		</if>
  		<if test="guidePrice != null and guidePrice != ''">
  			guide_price >= #{guidePrice} and
  		</if>
  		<if test="carType != null and carType != ''">
  			car_type = #{carType} and
  		</if>
  	</trim>
  </select>
  ```

  `<trim>`标签是在整个`trim`块的前后操作的，并且和`<where>`标签一样，标签内没内容就没效果。

- `<set>`：主要使用在`update`语句当中，用来生成`set`关键字，同时去掉**最后**多余的逗号。

  ```xml
  <update id="updateWithSet">
    update t_car
    <set>
      <if test="carNum != null and carNum != ''">car_num = #{carNum},</if>
      <if test="brand != null and brand != ''">brand = #{brand},</if>
      <if test="guidePrice != null and guidePrice != ''">guide_price = #{guidePrice},</if>
      <if test="produceTime != null and produceTime != ''">produce_time = #{produceTime},</if>
      <if test="carType != null and carType != ''">car_type = #{carType},</if>
    </set>
    where id = #{id}
  </update>
  ```

- `<choose>、<when>、<ohterwise>`：这三个标签是在一起使用的，类似于`switch`，只有一个分支会被选择。

  ```xml
  <select id="selectWithChoose" resultType="car">
    select * from t_car
    <where>
      <choose>
        <when test="brand != null and brand != ''">
          brand like #{brand}"%"
        </when>
        <when test="guidePrice != null and guidePrice != ''">
          guide_price >= #{guidePrice}
        </when>
        <otherwise>
          produce_time >= #{produceTime}
        </otherwise>
      </choose>
    </where>
  </select>
  ```

- `<foreach>`：遍历数组或List集合，动态生成SQL。例如：

  ```sql
  # 批量删除
  delete from t_car where id in(1,2,3);
  delete from t_car where id = 1 or id = 2 or id = 3;
  # 批量添加
  insert into t_car values
    (null,'1001','凯美瑞',35.0,'2010-10-11','燃油车'),
    (null,'1002','比亚迪唐',31.0,'2020-11-11','新能源'),
    (null,'1003','比亚迪宋',32.0,'2020-10-11','新能源')
  ```

  ```xml
  <!--
      collection：要遍历的集合或数组
      item：集合或数组中的元素
      separator：分隔符
      open：foreach标签中所有内容的开始要加的内容
      close：foreach标签中所有内容的结束要加的内容
  以下是动态的：delete from t_car where id in(1,2,3);
  -->
  <delete id="deleteBatchByForeach">
    delete from t_car where id in
    <foreach collection="ids" item="id" separator="," open="(" close=")">
      #{id}
    </foreach>
  </delete>
  ```

  其中：

  - `collection`属性指定要遍历的List集合或数组。
  - `item`是集合或数组中的每个元素。
  - `separator`是元素中间的分隔符。
  - `open`是开始字符。
  - `close`是结尾字符。

- `<sql>`和`<include>`：`<sql>`标签用来声明可重复使用的SQL片段；`<include>`标签用来将声明的SQL片段引入到某个SQL语句当中。它俩用于复用SQL。

  ```xml
  <sql id="carCols">id,car_num carNum,brand,guide_price guidePrice,produce_time produceTime,car_type carType</sql>
  
  <select id="selectAllRetMap" resultType="map">
    select <include refid="carCols"/> from t_car
  </select>
  
  <select id="selectAllRetListMap" resultType="map">
    select <include refid="carCols"/> carType from t_car
  </select>
  
  <select id="selectByIdRetMap" resultType="map">
    select <include refid="carCols"/> from t_car where id = #{id}
  </select>
  ```

## MyBatis的高级映射

什么是高级映射，就是说表和表之间有关系。我们之前都是从1张表查的结果，可以对应一个POJO类；那么如果是多张表链接查询的结果，应该怎么封装到POJO类中呢？看例子：

准备工作：

1. 首先准备数据库表，t_clazz和t_student，两个表之间有逻辑上的外键关系，一个班级对应多个学生：（外键关系通常不用数据库维护，Java程序来维护）

   ![image-20240329234818058](./assets/image-20240329234818058.png)

   ![image-20240330173719652](./assets/image-20240330173719652.png)

   > SQL语句：

   ```sql
   create table t_clazz
   (
       cid int auto_increment primary key,
       cname varchar(255) default '' null comment '班级名称'
   ) comment '班级表';
   
   create table t_student
   (
       sid int auto_increment comment '学生id' primary key,
       sname varchar(255) default '' null comment '学生姓名',
       cid int not null comment '班级id',
       constraint t_student_pk unique (sid)
   ) comment '学生表';
   ```

2. 创建两个POJO类Clazz（除了cid和cname，还有`List<Student>`的students属性）和Student（sid、sname和Clazz属性），分别模拟一对多，多对一的场景。

   ```java
   package com.atguigu.mybatis.bean;
   
   import lombok.AllArgsConstructor;
   import lombok.Builder;
   import lombok.Data;
   import lombok.NoArgsConstructor;
   
   @Data // 自动生成 getter/setter/toString/equals/hashCode
   @NoArgsConstructor // 无参构造
   @AllArgsConstructor // 全参构造
   @Builder // 建造者模式
   public class Student {
       private Integer sid;
       private String sname;
       private Clazz clazz;
   }
   ```

   ```java
   package com.atguigu.mybatis.bean;
   
   import lombok.AllArgsConstructor;
   import lombok.Builder;
   import lombok.Data;
   import lombok.NoArgsConstructor;
   
   import java.util.List;
   
   @Data // 自动生成 getter/setter/toString/equals/hashCode
   @NoArgsConstructor // 无参构造
   @AllArgsConstructor // 全参构造
   @Builder // 建造者模式
   public class Clazz {
       private Integer cid;
       private String cname;
       private List<Clazz> students;
   }
   ```

3. 最后再创建Mapper接口`StudentMapper.java`、`ClazzMapper.java`，以及Mapper映射文件`StudentMapper.xml`、`ClazzMapper.xml`。还有两个Mapper接口的测试用例，`ClazzMapperTest`和`StudentMapperTest`。目前都是空文件。

#### 当学生表为主表

此时学生表和班级表之间是多对一关系。多个学生对象关联同一个班级对象。Mybatis中有2种方式实现方式：

1. ##### 级联属性映射：

   该方式需要我们写连接查询的SQL语句。

   > `StudentMapper.java`：

   ```java
   Student selectById(Integer id);
   ```

   > `StudentMapper.xml`：

   ```xml
   <?xml version="1.0" encoding="UTF-8" ?>
   <!DOCTYPE mapper
           PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
           "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
   <mapper namespace="com.atguigu.mybatis.mapper.StudentMapper">
       <select id="selectById" resultMap="selectResultMap">
           select s.sid, s.sname, s.cid, c.cname
           from t_student s
                    left join t_clazz c
                              on s.cid = c.cid
           where s.sid = #{id}
       </select>
   
       <resultMap id="selectResultMap" type="Student">
           <id column="sid" property="sid"/>
           <result column="sname" property="sname"/>
           <!-- association翻译为“关联”，表示student对象的clazz属性要关联一个Clazz类型的Java对象 -->
           <association property="clazz" javaType="Clazz">
               <!-- 结果集字段的cid映射到Clazz对象的cid属性，是主键 -->
               <id column="cid" property="cid"/>
               <!-- 结果集字段的cname映射到Clazz对象的cname属性 -->
               <result column="cname" property="cname"/>
           </association>
   
           <!-- 也可以这样 -->
           <!-- <result column="cid" property="clazz.cid"/> -->
           <!-- <result column="cname" property="clazz.cname"/> -->
       </resultMap>
   </mapper>
   ```

   说明：

   - `<association>`标签翻译为关联，可以将属性关联到一个Java对象。`property`指定要关联的属性，`javaType`指定要关联的Java对象的类型。

   - `<association>`内部也是通过`<id>`和`<result>`标签来指定对象属性与列名之间的映射关系。

   - 连接查询也可以不使用`<association>`进行关联，直接通过`<result>`标签的`属性对象.属性名`的方式，将列名映射到属性对象的属性上。

     ```xml
     <!-- 也可以这样 -->
     <result column="cid" property="clazz.cid"/>
     <result column="cname" property="clazz.cname"/>
     ```

   - 注意：只有`<association>`中加了`<id>`标签，这样`clazz`属性才会关联到同一个Clazz对象，而不是重复创建多个Clazz对象进行那个关联。

   > 编写测试代码，`StudentMapperTest.java`：

   ```java
   package com.atguigu.mybatis;
   
   import com.atguigu.mybatis.bean.Student;
   import com.atguigu.mybatis.mapper.StudentMapper;
   import com.atguigu.mybatis.utils.SqlSessionUtil;
   import org.apache.ibatis.session.SqlSession;
   import org.junit.jupiter.api.Test;
   
   public class StudentMapperTest {
       @Test
       public void testSelectById() {
           try (SqlSession sqlSession = SqlSessionUtil.openSession()) {
               StudentMapper studentMapper = sqlSession.getMapper(StudentMapper.class);
               Student student = studentMapper.selectById(1);
               System.out.println(student);
           }
       }
   }
   ```

   > 结果：

   ```tex
   Opening JDBC Connection
   Created connection 464649704.
   Setting autocommit to false on JDBC Connection [com.mysql.cj.jdbc.ConnectionImpl@1bb1fde8]
   ==>  Preparing: select s.sid, s.sname, s.cid, c.cname from t_student s left join t_clazz c on s.cid = c.cid where s.sid = ?
   ==> Parameters: 1(Integer)
   <==    Columns: sid, sname, cid, cname
   <==        Row: 1, 369, 1, TES
   <==      Total: 1
   Student(sid=1, sname=369, clazz=Clazz(cid=1, cname=TES, students=null))
   Resetting autocommit to true on JDBC Connection [com.mysql.cj.jdbc.ConnectionImpl@1bb1fde8]
   Closing JDBC Connection [com.mysql.cj.jdbc.ConnectionImpl@1bb1fde8]
   Returned connection 464649704 to pool.
   ```

   > 这里的`clazz`的`students`属性为`null`是正常的，否则就递归了。

2. ##### 分步查询：（推荐）

   这种方式的优点是：不用写连接查询了，代码复用性增强；并且支持懒加载，能提高执行效率。

   > 懒加载：暂时不访问的数据先不查，提高程序的执行效率。
   >

   > `StudentMapper.java`：

   ```java
   Student selectStep1(Integer id);
   ```

   > `StudentMapper.xml`：

   ```xml
   <select id="selectStep1" resultMap="step1">
       select sid, sname, cid
       from t_student
       where sid = #{id}
   </select>
   <resultMap id="step1" type="Student">
       <!-- 有id标签，则不会重复创建多个Clazz实例 -->
       <id column="sid" property="sid"/>
       <result column="sname" property="sname"/>
       <!-- cid对应的是clazz属性，select表示clazz属性的值来自于第2步SQL语句的查询结果，select指向第2步的sqlId。它会拿着cid去查，将查到的Clazz对象赋值给clazz属性 -->
       <association
               column="cid"
               select="com.atguigu.mybatis.mapper.ClazzMapper.selectStep2"
               property="clazz"
   		/>
   </resultMap>
   ```

   > 这里是`<association>`标签的第2种用法：表示将`cid`传给`select`指定的SQL，SQL根据该参数查询后，将返回的结果对象映射给`clazz`属性。

   第2步的`ClazzMapper.java`：
   
   ```java
   Clazz selectStep2(Integer id);
   ```
   
   第2步的SQL在`ClazzMapper.xml`中：
   
   ```xml
   <?xml version="1.0" encoding="UTF-8" ?>
   <!DOCTYPE mapper
           PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
           "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
   <mapper namespace="com.atguigu.mybatis.mapper.ClazzMapper">
       <!-- 分布查询第2步；这里的`id`参数来自于第1步SQL中，`<association>`标签`column`指定的字段值，最后会将查询结果Clazz对象传给第1步SQL的`property`指定的属性 -->
       <select id="selectStep2" resultType="Clazz">
           select cid, cname
           from t_clazz
           where cid = #{id}
       </select>
   </mapper>
   ```

   > 分布查询第2步：
   >
   > 这里的`id`参数来自于第1步SQL中、`<association>`标签`column`指定的字段值。最后会将查询结果`Clazz`对象回传给第1步SQL的`property`指定的`clazz`属性上。

   测试代码：

   ```java
   @Test
   public void testSelectByStep(){
       try (SqlSession sqlSession = SqlSessionUtil.openSession()) {
           StudentMapper studentMapper = sqlSession.getMapper(StudentMapper.class);
           Student student = studentMapper.selectStep1(1);
           System.out.println(student.getSid());
           System.out.println(student.getSname());
       }
   }
   ```
   
   查看结果：
   
   - 未开启懒加载时：
   
     ![image-20240330193646857](./assets/image-20240330193646857.png)
   
     虽然暂时没有访问`clazz`属性，但2条SQL都编译执行了。
   
   - 开启懒加载时：
   
     ![image-20240330180739593](./assets/image-20240330180739593.png)
   
     因为暂时没用到`clazz`属性，因此第2个SQL没有执行，用到再执行。此时`clazz`属性为`null`。
   
   **怎么开启懒加载**：
   
   在第1步的`<association>`标签中添加属性`fetchType="lazy"`即可。不过这是**局部的懒加载**，全局的在Mybatis核心配置文件中：
   
   ```xml
   <settings>
       <!-- 开启全局懒加载 -->
   		<setting name="lazyLoadingEnabled" value="true"/>
   </settings>
   ```
   
   实际项目中，通常都会开启全局懒加载。如果某个地方不希望懒加载，可以单独在`<association>`标签局部设置不懒加载：`fetchType="eager"`。

#### 当班级表为主表

此时班级表和学生表之间是一对多关系。一个班级对象中包含了多个学生对象。

1. ##### 级联属性映射：

   该方式需要我们写连接查询的SQL语句。

   > `ClazzMapper.java`：

   ```java
   Clazz selectById(Integer id);
   ```

   > `ClazzMapper.xml`：

   ```xml
   <select id="selectById" resultMap="selectResultMap">
       select c.cid, c.cname, s.sid, s.sname
       from t_clazz c
                left join t_student s on c.cid = s.cid
       where c.cid = #{id}
   </select>
   <resultMap id="selectResultMap" type="Clazz">
       <id column="cid" property="cid"/>
       <result column="cname" property="cname"/>
   
       <!-- collection表示Clazz对象的students属性是集合，ofType指定集合中元素的类型 -->
       <collection property="students" ofType="Student">
           <id column="sid" property="sid"/>
           <result column="sname" property="sname"/>
       </collection>
   </resultMap>
   ```

   > 注意：
   >
   > - `collection`用来将属性映射为一个集合。这里表示将`Clazz`对象的`students`属性映射为一个集合。
   > - `ofType`指定集合中每个元素的类型。这样Mybatis就会将`cid`相同的多条查询结果合并为一条，将它们放在`students`这个集合中。
   > - 集合中元素的映射关系，通过里面的`<id>`和`<result>`标签设置后，会生成多个Java对象存入这个集合中。
   > - 此时集合中`Student`对象的`clazz`属性为`null`是正常的，否则就形成了循环引用了。

   测试代码：

   ```java
   @Test
   public void testSelect(){
       try (SqlSession sqlSession = SqlSessionUtil.openSession()) {
           ClazzMapper clazzMapper = sqlSession.getMapper(ClazzMapper.class);
           Clazz clazz = clazzMapper.selectById(1);
           System.out.println(clazz);
       }
   }
   ```

   结果：

   ```tex
   ==>  Preparing: select c.cid, c.cname, s.sid, s.sname from t_clazz c left join t_student s on c.cid = s.cid where c.cid = ?
   ==> Parameters: 1(Integer)
   <==    Columns: cid, cname, sid, sname
   <==        Row: 1, TES, 1, 369
   <==        Row: 1, TES, 2, jacklove
   <==        Row: 1, TES, 8, tian
   <==        Row: 1, TES, 9, crame
   <==        Row: 1, TES, 10, zhuo
   <==      Total: 5
   Clazz(cid=1, cname=TES, students=[Student(sid=1, sname=369, clazz=null), Student(sid=2, sname=jacklove, clazz=null), Student(sid=8, sname=tian, clazz=null), Student(sid=9, sname=crame, clazz=null), Student(sid=10, sname=zhuo, clazz=null)])
   Resetting autocommit to true on JDBC Connection [com.mysql.cj.jdbc.ConnectionImpl@12bcd0c0]
   Closing JDBC Connection [com.mysql.cj.jdbc.ConnectionImpl@12bcd0c0]
   Returned connection 314364096 to pool.
   ```

2. ##### 分布查询：

   我们来使用分布查询的方式，不写连接查询了。

   > `ClazzMapper.java`：

   ```java
   Clazz selectStep1(Integer id);
   ```

   > `ClazzMapper.xml`：

   ```xml
   <select id="selectStep1" resultMap="step1">
       select cid, cname
       from t_clazz
       where cid = #{id}
   </select>
   <resultMap id="step1" type="Clazz">
       <id column="cid" property="cid"/>
       <result column="cname" property="cname"/>
       <!-- 将cid传给第2步的sql，select指向第2步的sqlId，查到的结果对象List<Student>给students属性 -->
       <collection
               column="cid"
               select="com.atguigu.mybatis.mapper.StudentMapper.selectStep2"
               property="students"
       />
   </resultMap>
   ```

   > 这里是`<collection>`标签的第2种用法：表示将`cid`传给`select`指定的SQL，SQL根据该参数查询后，将返回的结果对象映射给`students`属性。

   第2步的`StudentMapper.java`：

   ```java
   List<Student> selectStep2(Integer id);
   ```

   第2步的SQL在`StudentMapper.xml`中：

   ```xml
   <!-- 分布查询第2步；这里的cid接收第1步SQL传过来的column属性的值 -->
   <select id="selectStep2" resultType="Student">
       select sid, sname
       from t_student
       where cid = #{id}
   </select>
   ```

   > 分布查询第2步：
   >
   > 这里的`id`参数来自于第1步SQL中、`<collection>`标签`column`指定的字段值。最后会将查询结果`List<Student>`集合对象回传给第1步SQL的`property`指定的`students`属性上。

   测试代码：

   ```java
   @Test
   public void testSelectByStep(){
       try (SqlSession sqlSession = SqlSessionUtil.openSession()) {
           ClazzMapper clazzMapper = sqlSession.getMapper(ClazzMapper.class);
           Clazz clazz = clazzMapper.selectStep1(1);
           System.out.println(clazz);
       }
   }
   ```

   结果：

   ```tex
   Created connection 1129869771.
   Setting autocommit to false on JDBC Connection [com.mysql.cj.jdbc.ConnectionImpl@435871cb]
   ==>  Preparing: select cid, cname from t_clazz where cid = ?
   ==> Parameters: 1(Integer)
   <==    Columns: cid, cname
   <==        Row: 1, TES
   <==      Total: 1
   ==>  Preparing: select sid, sname from t_student where cid = ?
   ==> Parameters: 1(Integer)
   <==    Columns: sid, sname
   <==        Row: 1, 369
   <==        Row: 2, jacklove
   <==        Row: 8, tian
   <==        Row: 9, crame
   <==        Row: 10, zhuo
   <==      Total: 5
   Clazz(cid=1, cname=TES, students=[Student(sid=1, sname=369, clazz=null), Student(sid=2, sname=jacklove, clazz=null), Student(sid=8, sname=tian, clazz=null), Student(sid=9, sname=crame, clazz=null), Student(sid=10, sname=zhuo, clazz=null)])
   Resetting autocommit to true on JDBC Connection [com.mysql.cj.jdbc.ConnectionImpl@435871cb]
   Closing JDBC Connection [com.mysql.cj.jdbc.ConnectionImpl@435871cb]
   Returned connection 1129869771 to pool.
   ```

------

