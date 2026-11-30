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

## 学习建议

1. **按顺序学习** — 课程由浅入深，建议从 Lesson 01 开始
2. **动手实践** — 每个示例都可以直接运行，修改参数观察变化
3. **理解注释** — 代码中有详细的中文注释，帮助理解每个知识点
4. **举一反三** — 尝试修改示例代码，实现自己的想法

## License

MIT
