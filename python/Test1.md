# Python

Python是**吉多·范罗苏姆（Guido van Rossum）**在1989年圣诞节期间，为了打发无聊的圣诞节而创建的解释型语言（类似JS）。它虽没有C/C++那种编译型语言的执行速度，但由于它的**优雅、明确、简单**、学习成本极低、且能做的事情多，因此在开发者及非开发者间被广泛使用。如今，Python广泛使用在**web开发、自动化测试、AI、大数据..**等多个领域。当然Python也有缺点，比如：运行速度慢、代码无法加密、内存消耗大等。

目前Python在AI领域被广泛使用。原因是：

1. Python提供了简洁直观的开发体验。开发者可以使用Python来快速的实现自己的想法，调试和维护也更简单。精力可以更专注在算法和逻辑上，而不是语言细节上。

2. Python有丰富强大的框架生态。几乎你能想到的功能，都已经有人帮你封装好了，用起来特别方便。

3. Python可以与底层语言高效协作。有很多AI框架表面上是Python，其实底层是用C、C++实现的。矩阵运算、GPU加速的部分，是由底层的高性能代码来实现的。这涉及了 Python 的**扩展机制**。一句话来说就是：**Python 解释器本身就是用 C 写的，它提供了一套 C API，让 C/C++ 代码能"注册"成 Python 可直接调用的对象**。

   Python更像是一个指挥员，负责写流程来调用这些高性能的代码。

4. Python的社区非常活跃。各个领域，科学家、工程师，很多非计算机专业的工作者，他们不需要很熟悉计算机底层，直接通过Python就可以完成自己的工作。因此各个领域中，基于Python的工具包和解决方案层出不穷。

5. 并且随着业内大厂的推动，很多头部大厂所研发的AI框架会第一时间支持Python。从学术实验，到工业领域的机器学习，都是大量使用Python来编写代码了。

Python本身提供了非常完善的基础代码库，覆盖了网络、文件、GUI、数据库、文本等大量内容。除此之外Python还有大量的第三方库及文档资料供开发者使用。

**Python源代码以`.py`结尾，运行它需要下载Python的解释器**。当我们从官网下载了对应平台的解释器安装后，你会得到Python解释器（它是负责运行Python程序的）、一个命令行交互环境、一个简单的集成开发环境（IDE）、以及一些Python文档。

Windows系统中通过在命令行执行`py/python`即可进入Python提供的交互环境中执行Python代码了。或者用`py/python 文件名`来解释执行Python源程序。（Mac/Linux系统是`python3`命令）

目前，Python有两个主要版本，一个是2.x版，一个是3.x版，这两个版本是不兼容的。由于3.x版越来越普及，我们的教程将以最新的Python 3.x版本为基础。请确保你的电脑上安装的Python版本是最新的3.x，这样，你才能无痛学习这个教程。

由于**整个Python语言从规范到解释器都是开源的**，所以理论上，只要水平够高，任何人都可以编写Python解释器来执行Python代码（当然难度很大）。事实上，确实存在多种Python解释器：

- **CPython**（官方）：当我们从[Python官方网站](https://www.python.org/)下载并安装好Python 3.x后，我们就直接获得了一个官方版本的解释器：CPython。这个解释器是用C语言开发的，所以叫CPython。在命令行下运行`python`就是启动官方的CPython解释器。CPython是使用最广的Python解释器，教程的所有代码也都在CPython下执行。

- **IPython**：IPython是基于CPython的一个交互式解释器，也就是说，IPython只是在交互方式上有所增强，但是执行Python代码的功能和CPython是完全一样的。CPython用`>>>`作为提示符，而IPython用`In [序号]:`作为提示符。

- **PyPy**：PyPy是另一个Python解释器，它的目标是执行速度。PyPy采用[JIT技术](http://en.wikipedia.org/wiki/Just-in-time_compilation)，对Python代码进行动态编译（注意不是解释），所以可以显著提高Python代码的执行速度。虽然绝大部分Python代码都可以在PyPy下运行，但是PyPy和CPython是有一些不同的，这就导致相同的Python代码在两种解释器下执行可能会有不同的结果。如果你的代码要放到PyPy下执行，就需要了解[PyPy和CPython的不同点](http://pypy.readthedocs.org/en/latest/cpython_differences.html)。

- **Jython**：Jython是运行在Java平台上的Python解释器，它可以把Python代码编译成Java字节码，放在JVM（Java虚拟机）上执行。

- **IronPython**：IronPython和Jython类似，只不过IronPython是运行在微软.Net平台上的Python解释器，可以直接把Python代码编译成.Net的字节码（C#语言）。

  > 虽然Python的解释器很多，但使用最广泛的还是CPython。如果要和Java或.Net平台交互，最好的办法不是用Jython或IronPython，而是通过网络调用来交互，确保各程序之间的独立性。

**Python交互模式**：在命令行模式下敲命令`python`，就看到类似如下的一堆文本输出，然后就进入到Python交互模式，它的提示符是`>>>`。在Python交互模式下输入`exit()`并回车，就退出了Python交互模式，并回到命令行模式。这个模式类似JS在F12控制台中执行JS代码，它是用于调试Python代码的。

**第1个Python程序**：

```python
#!/usr/bin/env python3
# coding: utf-8

name = input('please enter your name: ') # 全局函数input()可以提示并等待用户输入，返回值是输入的字符串，参数是输入前方的提示信息
print('Hello', name)  # print()函数可以接受多个字符串，默认用空格“ ”隔开，并且结束符为\n
'''
please enter your name: 张三
Hello 张三
'''
```

> - 第1行注释是为了告诉Linux/MacOS系统，这是一个Python可执行程序，Windows系统会忽略这个注释；
> - 第2行注释是为了告诉Python解释器，按照UTF-8编码读取Python源码。

注意：Python3/Go/Node使用UTF8编码来读取源文件，因此文件名可以是中文。但Python2不行，它使用ASCII编码。

## Python的基础语法

- Python**区分大小写**。

- Python中的**标识符**必须是字母、数字、下划线的组合，且不能以数字开头。（Python3虽然能用中文字符，但不推荐）

  > 注意：标识符不要与内置函数重名。否则会覆盖掉当前作用域中、同名的内置函数。

- **注释**：以`#`开头的语句是Python中的单行注释。Python中没有多行注释。

  > - 通常我们会在py文件首行写`#coding=utf-8`，这是py源文件的“编码声明”，用于明确告诉 Python 解释器：这个 `.py` 源文件是使用 `UTF-8` 编码保存的。
  > - 它必须放在py文件的**第一行或第二行**。如果第一行是 `#!/usr/bin/python`（Shebang），那么编码声明就放在第二行。
  > - Python 3（现代版本）中默认就是 UTF-8，因此这行声明**通常是可以省略的**。而Python 2（旧版本）默认是 ASCII。

- Python是**动态类型语言**（不同与Java），定义变量时不用指定类型，类型随意。如：`name=1`，name变量指向了字面量值`1`的引用地址。

  > Python中没有常量，我们一般会用**全大写的变量来表示常量**。但是其本质还是普通变量，仍然可以被修改。

- Python 要求：`+` 两边的类型必须兼容。如果你写 `"5" + 5`，Python 会直接抛出 `TypeError`，因为它不会自动把整数转成字符串。你必须显式转换 `"5" + str(5)` 才能得到 `"55"`。

- Py中的字符串是依次比较它们每个字符的Unicode码点（不是UTF-16码元）。

- Python中的逻辑运算符不是`&、|、!`，而是用`and、or、not`。它们同样具有短路能力，也会进行自动类型转换。并且当`and`左边为“真”，则直接返回右边的值；左边为“假”则直接返回左边的值。`or`和`and`正好反过来。这点和JS是一样的。

- Python中，`/`做除法时，结果总是浮点数（和JS中一样）。而`//`才是正常的取整除法（和Java一样）。

  > 和JS一样，`**`是指数运算符。
  >
  > 和Java一样，py中的`==`是严格相等。

- Python一般是**一行一条语句**，**语句后的分号`;`可加可不加**。但如果一行中有多条语句，则必须用分号`;`隔开。

- Python中，当某个语句以冒号`:`结尾时，其后缩进的语句被视为代码块。（按照约定俗成的惯例，应始终使用*4个空格*的缩进）

  > 缩进的坏处就是“复制－粘贴”功能失效了，这是最坑爹的地方。当你重构Python代码时，粘贴过去的代码必须重新检查缩进是否正确，因为这会影响执行。此外，IDE很难像格式Java代码那样格式化Python代码。

- if、while、for in语句：

  ```python
  # if、elif、else与之后的语句之间一定要有分隔符（空格），最后语句结束要加冒号:
  if name == 'zc':
  		print('zc')
  elif name == 'ls':
  		print('ls')
  else:
  		print('no one')
  ```

  注意：`if`、`elif`、`else`与之后的语句之间一定要有分隔符（空格），最后语句结束要加冒号`:`

  Python中只有2种循环：`for in`和`while`。其中`for in`只能用于**可迭代对象**（list、tuple、字符串、dict、set..）。

  while循环：

  ```python
  n = 0
  while n <= 10:
  		print('n=', n)
  		n += 1
  ```

  for in循环：

  ```python
  for s in 'abcdef'
  		print(s)
  ```

  > Python 只有 `for...in`，没有 Java 那种传统的“三段式”普通 for 循环（`for(初始化; 条件; 更新)`）。
  >
  > 因为 Python 的设计哲学是“用迭代器遍历可迭代对象”，`for` 语句的语法固定为：
  >
  > ```python
  > for 变量 in 可迭代对象:
  >    		循环体
  > ```
  >
  > 它不提供初始化、条件判断、步进更新这三个独立部分。Java/C 里 `for(int i=0; i<n; i++)` 那种写法，在 Python 里要靠 `range()` 模拟：
  >
  > ```python
  > # 等价于 Java: for(int i=0; i<10; i++)
  > for i in range(10):
  >    		print(i)          # 0..9
  > 
  > # 等价于 for(int i=2; i<10; i+=3)
  > for i in range(2, 10, 3):
  >    		print(i)          # 2, 5, 8
  > 
  > # 等价于 for(int i=10; i>0; i--)
  > for i in range(10, 0, -1):
  >    		print(i)
  > ```
  >
  > `range(start, stop, step)` 生成一个惰性的整数序列，`for` 遍历它，就得到了索引循环。
  >
  > Java 里有时 for 的条件和更新很复杂（比如 `for(; p!=null; p=p.next)`）。Python 对应做法是 **`while` 循环**：
  >
  > ```python
  > p = head
  > while p is not None:
  >    		print(p.val)
  >    		p = p.next
  > ```

- Python中可以用`%`来格式化字符串：（`%s`是格式化符号，类似C语言）

  ```python
  print('Hello, %s' % 'world')  # %s表示用字符串替换，%d表示用整数替换，有几个%?占位符，后面就按序跟几个值。如果只有一个%?，括号可以省略
  print('Hi, %s, you have $%d.' % ('Michael', 1000000))
  ```

- **Python中没有`switch`语句，只有`match`语句**。match语句中依次用`case xxx`匹配，并且可以在最后（且仅能在最后）加一个`case _`表示匹配“任意值”。match*没有case穿透*：

  ```python
  match 值: # 值还可以是list列表
      case x if x == 'A': # 表示将值赋给x，若x<10成立时匹配
          print('score is A.')
      case 'B':
          print('score is B.')
      case 'C'|'D'|'E':
          print('score is C.')
      case _: # _表示匹配到其他任何情况
          print('score is ???.')
  ```

- pass语句：`pass`语句就是一个普通的Python语句，但它什么也不做。因此`pass`语句通常被作为占位符，比如现在还没想好怎么写函数的代码，就可以先放一个`pass`，让代码能跑起来。

- 定义在函数内部的变量是局部变量，定义在函数外部的、模块级别（文件顶层）的变量是全局变量（这点和JS类似），在整个模块内都可以访问。

  > 由于py定义变量不需要写任何关键字，因此在函数内部去修改全局变量，事实上会创建一个同名的局部变量：
  >
  > ```python
  > count = 0
  > def bad():
  >    		count = 1       # 这不是修改全局，而是新建了局部变量 count
  >    		print(count)    # 1
  > bad()
  > print(count)        # 0，全局没变
  > ```
  >
  > 如果函数内**只读取**全局变量，没问题：
  >
  > ```python
  > count = 0
  > def read():
  >    		print(count)    # 0，正常读取全局
  > read()
  > ```
  >
  > 但一旦在函数内对同名变量**赋值**，Python 就把整个函数内的该名字视为局部变量，即使在赋值前读取也会报错：
  >
  > ```python
  > count = 0
  > def problem():
  >    		print(count)    # UnboundLocalError！
  >    		count = 1       # 因为这里有赋值，count 被视为局部变量
  > problem()
  > ```
  >
  > 要在函数内部**修改**全局变量，必须用 `global` 进行声明：
  >
  > ```python
  > count = 0
  > def increment():
  >    		global count    # 声明 count 是全局的
  >    		count += 1      # 修改全局变量
  > increment()
  > print(count)        # 1
  > ```
  >
  > 注意：`global` 只影响**赋值/修改**行为，读取本来就不需要它。
  >
  > `nonlocal`关键字用于在内层函数中修改**外层函数**（Enclosing）的变量，而不是全局变量。
  >
  > ```python
  > def outer():
  >    		x = 10
  >    		def inner():
  >    				nonlocal x
  >    				x += 1
  >    				print(x)    # 11
  >    		inner()
  >    		print(x)        # 11，外层变量被修改了
  > outer()
  > ```
  >
  > `nonlocal` 不能用于全局变量，`global` 也不能用于外层函数变量，二者作用范围不同。

## 数据的类型（字面量）

- 整数：不带小数点的数。

  > 为了可读性，Python允许在数值中间以`_`分隔，如：`10_000`和`10000`、`0xa1_c4`和`0xa1c4`是完全一样的。

- 浮点数：带小数点的数。

  > **Python中的整数和浮点数都没有长度限制（取决于宿主机的处理能力），但是超出一定范围就直接表示为`inf`无限大**。

- 字符串：以单引号`'`、`"`、`'''`、`"""`括起来的任意文本，都是py中的合法字符串。

  不同的是，3个单/双引号的字符串中可以进行换行。单/双引号的字符串要想换行，必须在引号外面加上圆括号`('x\nx')`。

  由于py中没有多行注释，因此我们可以用字符串常量作为一个单独的语句，来当作**多行注释**使用。

  > 一个单独的、写在`.py`文件头部的、用3个双引号（`"""`）括起来的字符串常量，会被识别成**docstring**（文档字符串）。文档字符串的主要作用是：对当前py文件进行一些说明。

  > - 多行字符串：Python允许用`'''...'''`的格式来表示包含多行内容的字符串（Java15之后也有这个特性）。通常会用它去定义一个未被使用的字符串，来当作多行注释使用。
  >
  > - Python中，字符串前加r字符串前缀符（`r''`）表示：`''`内部的字符串不转义。
  >
  > - Python中，字符串可以乘上一个数n，表示将该字符串复制n份并拼接起来。
  >
  > - Python中，字符串可以使用`[]`索引的方式来获取某个字符（类似JS）。
  >
  > - 对于单个字符的编码，Python提供了`ord()`函数获取字符的整数表示，`chr()`函数把编码转换为对应的字符：
  >
  >   ```python
  >   ord('中')  # 20013
  >   chr(25991)  # '文'
  >   ```
  >
  > - 另一种格式化字符串的方法是使用字符串的`format()`方法，它会用传入的参数依次替换字符串内的占位符`{0}`、`{1}`……，不过这种方式写起来比`%`符要麻烦得多：
  >
  >   ```python
  >   print('Hello, {0}, 成绩提升了 {1:.1f}%'.format('小明', 17.125))  # Hello, 小明, 成绩提升了17.1%
  >   ```
  >
  > - 字符串拼接（f-string）：（f也是一个字符串前缀符）
  >
  >   ```python
  >   r = 2.5
  >   s = 3.14 * r ** 2
  >   print(f'The area of a circle with radius {r} is {s:.2f}')  # The area of a circle with radius 2.5 is 19.62
  >   # 上述代码中，{r}被变量r的值替换，{s:.2f}被变量s的值替换
  >   ```

- 布尔值：`True/False`，底层是用`1`和`0`来实现的。

- 空值：`None`，表示空值、无值、无意义，类型是NoneType。它不能参与数学运算，也不能与字符串进行拼接。

- 列表（list）：Python中没有数组，只有list列表。列表就像JS中的数组，是可变、有序的存储序列，里面可以存放不同类型的数据：`classmates = ['Michael', 123, True]`。通过`len()`函数可以获取列表的长度。还可以通过负号`classmates[-n]`来获取列表中倒数第n个元素。

- 元组（tuple）：元组和列表的区别是，**元组一旦初始化元素就不可变了**（浅层次）。因此在定义一个tuple元组时，元组内的每个元素都必须确定下来。定义元组：`myTuple = (1, True, 'hello')`。

  > **注意**：只有1个元素的tuple定义时后面必须加一个逗号`,`来消除歧义：`t = (1,)`。定义空的元组：`t = ()`。

- 字典（dict）：Python内置了字典`dict`的支持，全称dictionary，对应Java中的map，使用键-值（K-V）存储数据，具有极快的查找速度。定义dick：

  ```python
  d = {'Michael': 95, 'Bob': 75, 'Tracy': 85}
  d['Michael']  # 95
  d['Adam'] = 67  # 字典中添加元素
  ```

  > - 字典的key必须是**不可变值**。在Python中，字符串、整数等都是不可变的，因此，可以放心地作为key。而list就不能作为key。
  > - 可以用`in`操作符判断字典中是否包含某个K，语法：`K in 字典`，返回布尔值。
  > - 或者用字典身上的get方法，若key不存在，返回`None`或自己指定的值：`d.get('Thomas', '不存在')`
  > - 从字典中删除某个元素：`d.pop(K)`。

- set：set类似Java中的set集合，无序不可重复、无下标，只存储Key。如：`s = {'a', Ture, 123}`。

  > - 往set中添加元素：`s.add(元素)`，删除元素：`s.remove(元素)`
  > - 2个set之间可以用`&、|`符做集合的交并集运算。

- 字节序列：Python对`bytes`类型（字节序列）的数据用带`b`前缀的字符串表示，如：`x = b'ABC'`，其中每个字符占1字节。

  > 字符串和字节序列分别有`'abc'.encode('utf-8')`和`b'abc'.decode('ascii')`方法可以编码和解码。

## 函数

- ##### 定义函数：

  使用`def`关键字定义一个函数。语法格式：

  ```python
  def 函数名(形参1, 形参2, ...):
  		函数体
  ```

  调用函数：`函数名(实参)`。如：

  ```python
  def my_abs(x):
      if x >= 0: # 注意：缩进前一定要有冒号:
          return x
      else:
          return -x
  print(my_abs(-99)) # 
  ```

  注意：

  - Python中的函数必须**先定义后使用**。
  - 调用函数时，实参必须和形参完全一一对应，**不能多传或者少传参数**。这点和Java是一致的。
  - 如果一个函数没有`return`，执行完毕后默认返回一个`None`，也就是默认有一个`return None`。因此`return None`可以简写为`return`或干脆不写。
  - Python的函数可以返回多个值：`return x,y`，但实际上，Python会自动**将这多个值包装为`tuple`元组**。
  - Python中的函数名其实就是指向一个函数对象的引用，因此完全可以把函数名赋给一个变量（Python是非强制类型语言），相当于给这个函数起了一个*别名*：`a = abs; a(-1) #输出1`

- ##### 函数的参数：

  Python的函数定义非常简单，但灵活度却非常大。除了正常定义的必选参数（形参）外，还可以使用**默认参数、可变参数、关键字参数、命名关键字参数**。这使函数定义出来的接口不但能处理复杂的参数，还可以简化调用者的代码。

  - **默认参数**：定义函数时，通过 `形参名=值` 的形式，为参数指定一个默认值。此时这个形参就变成了*可选参数（可传可不传）*。

    ```python
    def greet(name, gender, age, height=180):
    		print(name, gender, age, height)
    ```

    注意：默认参数必须放在必选参数后面。这点毋庸置疑，所有语言都是如此。

    Python中定义默认参数时，形参必须指向一个*不可变的值*！（因为**默认参数存在副作用**）

  - **关键字参数**：调用函数时，通过 `形参名=值` 的形式传递实参。但是注意：位置参数必须在关键字参数之前。

    ```python
    def greet(name, gender, age, height):
    		print(name, gender, age, height)
    greet('zc', '男', height=173, age=18) # 关键字参数的等号=左右两边建议不加空格
    ```

    注意：关键字参数也不能随便传，名字多传、少传、或者重复传都会报错。

  - **可变参数**：定义函数时，在形参名前加`*`，此时该参数变为一个可变参数。它允许你传入0个或任意个参数，这些可变参数在函数调用时自动组装为一个*元组*（tuple）。

    ```python
    def greet(*args):
    		print(args)
    greet('zc', 18) # ('zc', 18)
    ```

    传参时可以用`*`号把值（list/tuple）中的所有元素作为可变参数传进去：（展开传值）

    ```python
    strs = ['sfd', 'zdsf']
    greet(*strs) # 相当于greet(strs[0], strs[1])
    ```

  - **可变关键字参数**：定义函数时，在形参名前加`**`，可以接收任意数量（0-n个）的关键字参数，并在函数调用时自动组装为一个*字典*（`dict`）。如：

    ```python
    def person(name, age, **kw):
        print('name:', name, 'age:', age, 'other:', kw)
    person('Michael', 30)
    # name: Michael age: 30 other: {}
    person('Adam', 45, gender='M', job='Engineer')
    # name: Adam age: 45 other: {'gender': 'M', 'job': 'Engineer'}
    ```

    > 类似可变参数，关键字参数也可以直接传一个`dict`字典：
    >
    > ```python
    > extra = {'city': 'Beijing', 'job': 'Engineer'}
    > person('Jack', 24, **extra)
    > ```
    >
    > `**extra`表示把`extra`这个字典中所有K-V用关键字参数传入到函数的`**kw`参数中。

  - **命名关键字参数**：如果要限制关键字参数的名字，就可以用命名关键字参数，例如，只接收`city`和`job`作为关键字参数。这种方式定义的函数如下：

    ```python
    def person(name, age, *, city, job):
        print(name, age, city, job)
    ```

    > - 传命名关键字参数时必须指定实参名：`person('Jack', 24, job='Engineer')`。
    >
    > - 和关键字参数不同，命名关键字参数需要一个特殊分隔符`*`，`*`后面的参数被视为命名关键字参数。
    >
    > - 如果函数定义中已经有了一个可变参数，后面跟着的命名关键字参数就不再需要一个特殊分隔符`*`了：
    >
    >   ```python
    >   def person(name, age, *args, city, job):
    >       print(name, age, args, city, job)
    >   ```
    >
    > - 命名关键字参数可以继续指定默认值：
    >
    >   ```python
    >   def person(name, age, *, city='Beijing', job):
    >       print(name, age, city, job)
    >   ```

  ###### 以上几种形式的函数参数可以任意组合使用。但是注意，参数定义的顺序必须是：必选参数、默认参数、可变参数、可变关键字参数、命名关键字参数、关键字参数。

  限制函数传参。具体规则：`/`前面只能用位置参数，`*`后面只能用关键字参数。如果两者同时使用，`/`必须放在`*`前面。

- ##### Python内置了很多有用的全局函数，我们可以直接使用：

  > `type()`：获取值的类型。
  >
  > `isXxx()`：判断值的类型。[内置函数](https://docs.python.org/zh-cn/3.15/builtins/functions.html)
  >
  > [Python中的模块](https://docs.python.org/zh-cn/3.15/py-modindex.html)

  - ###### 内置的类型转换函数有：

    ```python
    int(12.34)  # 12
    float('12.34')  # 12.34
    str(100)  # '100'
    bool(0)  # False
    set([1,1,2,3])  # {1,2,3}
    ```

  - 进制转换函数：

    ```python
    bin(25) # '0b11001' 十进制转为二进制字符串
    oct(540) # '0o1034' 十进制转为八进制字符串
    hex(463) # '0x1cf' 十进制转为十六进制字符串
    # 其他进制转为十进制数字
    int('0b11001', 2) # 25
    int('0o1034', 8) # 540
    int('0x1cf', 16) # 463
    ```

- 模块中提供的函数：

## 高级用法

- 切片操作符（`:`）：它可以取list、tuple、字符串的一部分，`students[0:3]`表示取容器中下标在[0,3)范围内的元素。

  > - `:`前的索引默认是0：`arr[:3]`，`:`后的索引默认是最大的索引：`arr[-1:]`。复制：`arr[:]`
  > - 前10个元素，每两个取一个：`arr[:10:2]`。

- 列表生成式：

- 生成器：

- 迭代器：

