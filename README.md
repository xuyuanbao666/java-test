# Java 学习练习代码

从零开始系统学习 Java 编程，涵盖基础语法、面向对象、高级特性和实际应用。

## 课程目录

### 基础语法

| 课程 | 文件 | 内容 |
|------|------|------|
| Lesson 01 | [变量与数据类型](src/Lesson01_Variables.java) | int、double、char、boolean、String 等基本数据类型 |
| Lesson 02 | [运算符](src/Lesson02_Operators.java) | 算术、比较、逻辑、赋值运算符 |
| Lesson 03 | [条件判断](src/Lesson03_IfElse.java) | if-else、switch-case 语句 |
| Lesson 04 | [循环结构](src/Lesson04_Loop.java) | for、while、do-while、break、continue |
| Lesson 05 | [数组](src/Lesson05_Array.java) | 一维数组、二维数组、Arrays 工具类 |
| Lesson 06 | [方法](src/Lesson06_Method.java) | 方法定义、参数传递、返回值、重载 |

### 面向对象编程

| 课程 | 文件 | 内容 |
|------|------|------|
| Lesson 07 | [类与对象](src/Lesson07_ClassAndObject.java) | 类的定义、对象创建、构造方法 |
| Lesson 08 | [封装](src/Lesson08_Encapsulation.java) | 访问修饰符、getter/setter、JavaBean |
| Lesson 09 | [继承](src/Lesson09_Inheritance.java) | extends、super、方法重写 |
| Lesson 10 | [多态](src/Lesson10_Polymorphism.java) | 向上转型、向下转型、动态绑定 |
| Lesson 11 | [接口](src/Lesson11_Interface.java) | interface、implements、默认方法 |
| Lesson 12 | [抽象类](src/Lesson12_AbstractClass.java) | abstract、模板方法模式 |

### 高级特性

| 课程 | 文件 | 内容 |
|------|------|------|
| Lesson 13 | [常用类](src/Lesson13_CommonClasses.java) | String、包装类、Math、Date、BigDecimal |
| Lesson 14 | [异常处理](src/Lesson14_Exception.java) | try-catch-finally、自定义异常 |
| Lesson 15 | [文件 I/O](src/Lesson15_FileIO.java) | File、字节流、字符流、缓冲流 |
| Lesson 16 | [集合框架](src/Lesson16_Collection.java) | List、Set、Map、Collections 工具类 |
| Lesson 17 | [泛型](src/Lesson17_Generic.java) | 泛型类、泛型方法、通配符 |
| Lesson 18 | [多线程](src/Lesson18_Multithreading.java) | Thread、Runnable、同步、线程池 |

### 实际应用

| 课程 | 文件 | 内容 |
|------|------|------|
| Lesson 19 | [网络编程](src/Lesson19_Network.java) | Socket、TCP/UDP、HTTP 请求 |
| Lesson 20 | [JDBC](src/Lesson20_JDBC.java) | 数据库连接、CRUD 操作、PreparedStatement |
| Lesson 21 | [构建工具](src/Lesson21_BuildTools.java) | Maven、Gradle 项目管理 |

### 综合示例

| 文件 | 内容 |
|------|------|
| [App.java](src/App.java) | 综合应用示例 |

## 运行环境

- **JDK**: 17（与 CI 一致；部分课程使用 Java 文本块，不能用 JDK 8 编译）
- **IDE**: VS Code (with Java Extension Pack)

## 快速开始

```bash
# 编译
mkdir -p build/classes
javac -encoding UTF-8 -d build/classes src/*.java

# 运行
java -cp build/classes Lesson01_Variables
```

## 21 个自测练习

先阅读对应示例，再在独立文件中实现练习。下表给出验收条件，便于将结果写成断言。第 20、21 课需要自行准备测试数据库和构建工具。

| 课次 | 动手任务 | 验收条件 |
| --- | --- | --- |
| [01](src/Lesson01_Variables.java) | 用 int 记录 125 分钟，换算成小时和分钟 | 2 小时 5 分 |
| [02](src/Lesson02_Operators.java) | 用整数除法和浮点除法分别计算 7 除以 2 | 3 和 3.5 |
| [03](src/Lesson03_IfElse.java) | 实现含边界的及格判断，测试 59 和 60 | 不及格、及格 |
| [04](src/Lesson04_Loop.java) | 用循环累加 1 到 100 内的偶数 | 2550 |
| [05](src/Lesson05_Array.java) | 找出数组 [-7, -2, -8] 的最大值 | -2 |
| [06](src/Lesson06_Method.java) | 重载 area，分别求边长 4 的正方形和 3×5 矩形面积 | 16 和 15 |
| [07](src/Lesson07_ClassAndObject.java) | 创建两本不同的 Book，只改第一本的标题 | 第二本的标题保持原值 |
| [08](src/Lesson08_Encapsulation.java) | 给余额写校验，余额 20 时尝试取出 30 | 操作失败，余额仍为 20 |
| [09](src/Lesson09_Inheritance.java) | 让子类复用父类的 name 属性并添加年级 | 打印“小林，三年级” |
| [10](src/Lesson10_Polymorphism.java) | 用同一父类引用依次调用猫和狗的发声方法 | 依次输出“喵”“汪” |
| [11](src/Lesson11_Interface.java) | 实现 Discount 接口，用整数分计算八折 | 原价 1000 分，应付 800 分 |
| [12](src/Lesson12_AbstractClass.java) | 给抽象 Shape 实现一个底 6 高 4 的三角形子类 | 面积为 12 |
| [13](src/Lesson13_CommonClasses.java) | 用 StringBuilder 反转字符串 Java17 | 71avaJ |
| [14](src/Lesson14_Exception.java) | 解析 42、x、0，捕获非法数字后继续 | 两个有效数，和为 42 |
| [15](src/Lesson15_FileIO.java) | 用 UTF-8 在临时文件写入两行中文再读回 | 恰好两行，文本一致，最后删除临时文件 |
| [16](src/Lesson16_Collection.java) | 用 Map 统计 a、b、a 出现次数 | a 为 2 次，b 为 1 次 |
| [17](src/Lesson17_Generic.java) | 写泛型方法返回非空列表的首项，分别传字符串和整数 | 结果保留各自类型，无强制转换 |
| [18](src/Lesson18_Multithreading.java) | 两个线程各对同一个 AtomicInteger 加 1000 次，再 join | 多次执行结果均为 2000 |
| [19](src/Lesson19_Network.java) | 仅在本机回环地址启动回声服务，端口由系统分配 | 发送 ping，收到 ping，关闭连接后退出 |
| [20](src/Lesson20_JDBC.java) | 在测试数据库中用参数化查询按主键查记录 | 存在的主键返回一条，不存在时返回零条 |
| [21](src/Lesson21_BuildTools.java) | 在独立练习目录用 Maven 或 Gradle 编译同一个 Hello 类 | 清理后重新构建成功，运行输出 Hello |

## 学习建议

1. **按顺序学习** — 课程由浅入深，建议从 Lesson 01 开始
2. **动手实践** — 每个示例都可以直接运行，修改参数观察变化
3. **理解注释** — 代码中有详细的中文注释，帮助理解每个知识点
4. **举一反三** — 尝试修改示例代码，实现自己的想法

## License

MIT
