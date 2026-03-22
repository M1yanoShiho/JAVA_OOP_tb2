# Week 1: Introduction and Orientation — Java & OOP 深度笔记

---

## 🎯 1. 核心理论深挖 (Lecture & Slides 深度解析)

### 1.1 这门课是什么，不是什么

**课程名称**：Object Oriented Programming with Java (COMSM0086)

**重要警告**：
- 这门课**不只是"Coding"**（即实现一个给定的规格）
- 这门课**不是TB1编程课的翻版**（只是换了一门语言）
- 它从更宏观的"Development"视角切入：涵盖 Analysis（分析）、Specification（规格）、Design（设计）、Testing（测试）、Maintenance（维护）等全流程
- 它同时使用"Software Tools"和"Software Engineering"单元的工具与实践

**核心目标**：让你从一个"Programmer"成长为一个"Developer"。这是本质上的身份转变。

---

### 1.2 Java 语言本质

**Java 是什么**：一门非常流行的编程语言，广泛用于：
- 大型服务器
- 桌面应用
- 移动设备
- 嵌入式处理器等

**Java ≠ JavaScript**：两者除了名字相似和一些共同语法外，几乎没有任何关系。不要混淆。

**Java 与 C 的相似之处**：语法风格类似（大括号、分号、if/for/while等）。

**Java 与 C 的关键区别**：

| 特性 | C | Java |
|------|---|------|
| 指针 | 有显式指针（`*` 和 `&`） | 无显式指针 |
| 内存管理 | 手动（`malloc`/`free`） | 自动（垃圾回收） |
| 崩溃方式 | Segmentation Fault | 抛出 Exceptions（异常） |
| 面向对象 | 不支持 OO | 内建 OO 支持 |
| 平台独立性 | 低（需分平台编译） | 高（Write Once, Run Anywhere） |

---

### 1.3 Java 的执行模型："Write Once, Run Anywhere"

这是 Java 最核心的设计哲学之一，理解它需要对比 C 语言的执行模型：

**C 的执行流程（理论上）**：
```
源代码 → 编译器 → [OSX可执行文件 | Linux可执行文件 | Win可执行文件]
```
问题：C 的一份源码实际上需要**针对不同平台分别维护和编译**，因为不同平台有不同的系统调用和二进制格式。

**Java 的执行流程（理论与实践统一）**：
```
Java 源代码 (.java)
        ↓
   Java 编译器 (javac)
        ↓
   Java 字节码 (.class) ← 跨平台的中间格式
        ↓           ↓           ↓
   JVM(OSX)    JVM(Linux)  JVM(Windows)
        ↓           ↓           ↓
      OSX         Linux      Windows
```

**关键概念——字节码（Bytecode）**：
- 是编译后的中间产物，介于源代码和原生二进制可执行文件之间
- 它**不是**特定平台的机器码
- 同一份字节码可在任何安装了JVM的平台上运行

**关键概念——JVM（Java Virtual Machine）**：
- 是一个标准化的"虚拟机"
- 负责在运行时解释/执行字节码
- 它将底层操作系统的具体细节抽象掉，对上层 Java 程序提供统一接口

**关键概念——JIT（Just-In-Time）编译器**：
- 几乎所有现代 JVM 都使用 JIT 编译器
- 工作原理：在**运行时**，JIT 将字节码编译为当前平台的原生机器码，"及时"供 CPU 执行
- 效果：大幅弥补了解释执行的性能损耗，使 Java 的性能与 C 的差距现在**相当微小（fairly marginal）**

> **结论**：Java 并非纯粹的解释型语言，JIT 的存在使其性能接近编译型语言。

---

### 1.4 编程范式：过程式 vs 面向对象

**过程式/命令式（Procedural/Imperative）**——C 的方式：
- 思路是"先做这个，再做那个"（"do this and then do that"）
- 核心范式是**功能分解（Functional Decomposition）**
- 程序结构像一棵树：主函数不断向下委托给子函数，子函数再委托给更小的函数
- **问题**：随着规模增大，程序变得"单体式"（monolithic，又大又可怕）且"脆弱"（brittle，难以长期演化）

**面向对象（Object Oriented）**——Java 的预期方式：
- 程序被写成一组**去中心化的、相互协作的小模块**
- 每个模块（Object/对象）负责管理自己的内部数据
- 各模块互相**协作（Collaborate）**来完成目标，而非层层下放
- 可以很好地**扩展到大型项目**
- 在**大型团队**中效果更好（前提是做得正确）

> **核心区别的比喻**：C 是"领导层层汇报"的树状结构（委托）；Java OOP 是"各部门平等协作"的网状结构（协作）。这个区别看似微妙，但影响极大！

---

### 1.5 什么是 Classes（类）和 Objects（对象）

**CLASS（类）**：
- 是划分源代码的**模块（module）**
- 通常一个文件对应一个类（1-1 mapping）
- 类名约定以**大写字母开头**（e.g., `Counter`, `HelloWorld`）
- 可以把类理解为一个**模板（template）或饼干切割器（cookie cutter）**，用来创建对象

**OBJECT（对象）**：
- 是在**运行时**划分程序的结构
- 每个对象封装（encloses）自己的**状态（state）和数据（data）**
- 对象是类的**实例（instance）**
- 从类"实例化"（instantiate）出来的活的对象

**一句话总结**：类存在于源代码（编译时），对象存在于运行的程序（运行时）。

---

### 1.6 OOP 的四大核心特性（高层预告）

本周只是高层介绍，后续各周会深入展开：

| 特性 | 简述 |
|------|------|
| **Abstraction（抽象）** | 内部实现可以很复杂，但对外提供简单的接口 |
| **Encapsulation（封装）** | 内部工作细节被锁起来，外部看不到 |
| **Inheritance（继承）** | 类的层次结构，子类共享父类的行为 |
| **Polymorphism（多态）** | 相似的类可以被统一对待 |

---

### 1.7 类的结构：Attributes（属性）与 Methods（方法）

**Attributes（属性/字段）**：
- 类内部的数据字段
- 对整个类内部**全局可见**（所有方法都能访问）
- 但**不对整个程序全局**（这正是封装的意义！）

```java
class Counter {
    int count;  // 这就是一个 attribute
}
```

**Methods（方法）**：
- 类中定义的函数
- **附属于（attached to）**特定的类
- 调用时必须**通过某个具体实例**来调用（即"调用在某个对象上"）

```java
class Counter {
    int count;

    void increment() {
        count++;  // 方法可以直接访问同类的 attribute
    }
}
// 使用时：
Counter carCounter;
carCounter.increment();  // 在 carCounter 这个实例上调用方法
```

**方法 vs 函数的本质区别**：

| | C 函数 | Java 方法 |
|-|--------|----------|
| 归属 | 浮动的（floating around），独立存在 | 绑定到特定对象 |
| 调用方式 | `printf("Hello");`（直接调用） | `out.print("Hello");`（通过对象调用） |
| 调用语境 | 相同函数，全局一个 | 同名操作，效果取决于调用的是哪个对象 |

> **深刻含义**：`out.print("Hello")`、`serial.print("Hello")`、`file.print("Hello")` 调用了"同名方法"，但因为作用在不同对象上，行为完全不同（分别输出到控制台、串口、文件）。

---

### 1.8 构造方法（Constructor Methods）

**是什么**：专门用来创建类的实例（对象）的特殊方法。

**语法特征**：
- 方法名与类名**完全相同**
- **没有返回类型**（不写 void，也不写其他类型）
- 通常用 `public` 修饰

```java
class Counter {
    int count;

    public Counter() {       // 无参构造器
        count = 0;
    }
}

// 创建对象：
Counter myCounter = new Counter();
```

**关键字 `new`**：用于在堆内存中分配空间并调用构造方法，返回新建的对象引用。

---

### 1.9 方法重载（Overloading）

**是什么**：在同一个类中定义**多个同名方法**，但参数列表不同。

**以构造方法为例**：

```java
// 无参构造器（使用默认值）
public Counter() {
    count = 0;
}

// 有参构造器（使用传入值）
public Counter(int startValue) {
    count = startValue;
}
```

**工作原理**：Java 编译器根据调用时传入的参数类型和数量，自动判断调用哪个版本的方法。

**重载不仅限于构造方法**：普通方法同样可以重载。

---

### 1.10 Java 的数据类型系统

Java 的类型系统分两大类：

**原始类型（Primitive Types）**：
- 是简单数据，与 C 语言中的基础类型相同
- 包括：`int`、`char`、`boolean`、`float`、`double`、`long`、`short`、`byte`
- 直接存储值，不是对象

**类类型（Class Types）**：
- Java 中除原始类型外，**一切皆为类**
- 包括 `String`、数组的包装类、标准库中的所有类等

**数组（Array）**：
- Java 提供数组，类似 C
- 数组元素可以是原始类型，也可以是类类型（对象）

---

## 💻 2. 核心代码剖析 (Workbook 实践复盘)

### 实践任务 1：Hello World

**目标**：在 IntelliJ 中创建并运行第一个 Java 程序，掌握 Java 程序的最小结构。

**核心代码实现**：

```java
class HelloWorld
{
    public static void main(String[] args)
    {
        System.out.println("Hello World!");
    }
}
```

**关键点拆解**：

| 代码片段 | 解释 |
|---------|------|
| `class HelloWorld` | 声明一个名为 HelloWorld 的类（类名首字母大写） |
| `public` | 访问修饰符，表示此方法对外公开可见 |
| `static` | 静态方法，属于类本身而非某个实例（后续深入讲解） |
| `void` | 返回类型为空，表示该方法不返回任何值 |
| `main` | **程序入口方法**，JVM 从这里开始执行 |
| `String[] args` | 命令行参数，是一个 String 类型的数组 |
| `System.out.println(...)` | 向控制台输出一行文字并换行 |

**预期输出**：
```
Hello World!

Process finished with exit code 0
```

**在 IntelliJ 中创建 HelloWorld 的步骤**：
1. 点击"New Project"，选择 Java 项目类型
2. 在项目视图中找到 `src/main/java` 文件夹
3. 右键 → `New > Java Class`，命名为 `HelloWorld`
4. 粘贴代码，点击 Run 按钮（绿色三角）或 `main` 方法左侧的运行图标

---

### 实践任务 2：构建 Counter 类

**目标**：理解属性、方法、构造方法、重载的完整组合用法。

**核心代码实现**：

```java
class Counter
{
    // Attribute（属性）：对类内部全局可见
    int count;

    // 无参构造方法：默认从0开始计数
    public Counter() {
        count = 0;
    }

    // 有参构造方法（Overloading 重载）：从指定值开始计数
    public Counter(int startValue) {
        count = startValue;
    }

    // 方法：将计数加1
    void increment() {
        count++;
    }
}
```

**使用示例**：

```java
// 使用无参构造器创建对象（count 从0开始）
Counter myCounter = new Counter();

// 使用有参构造器创建对象（count 从10开始）
Counter carCounter = new Counter(10);

// 调用方法（在特定实例上调用，不是像 C 那样直接调用函数）
myCounter.increment();   // myCounter.count 变为 1
carCounter.increment();  // carCounter.count 变为 11
// 两个对象互相独立，各自维护自己的 count
```

**关键点**：
- `new Counter()` 调用无参构造器
- `new Counter(10)` 调用有参构造器（重载的版本）
- 两个 Counter 对象互相独立，各自有自己的 `count` 字段——这正是封装的体现

---

### 实践任务 3：使用 Maven 命令行构建项目

**目标**：掌握从命令行编译和运行 Java 项目（Maven 构建系统）。

**为什么需要命令行构建**：期末作业会在命令行环境下测试，IntelliJ 只是开发时的便利工具。

**核心命令**：

```bash
# Linux/OSX：
./mvnw clean compile   # 清理旧文件并重新编译
./mvnw exec:java       # 运行 main 方法

# Windows：
mvnw clean compile
mvnw exec:java
```

**命令拆解**：
- `clean`：删除所有之前生成的文件（确保全新构建）
- `compile`：编译所有 `.java` 文件，生成 `.class` 字节码
- `exec:java`：执行项目中指定的 `main` 方法

**成功输出示例**：
```
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 42 s
[INFO] Finished at: 2026-01-01T00:00:00Z
[INFO] ------------------------------------------------------------------------
```

**项目结构**：Maven 项目以 `pom.xml` 文件为根，在该文件所在目录下执行 mvnw 命令。

---

## 🔍 3. 核心 API 与语法字典

- `System.out.println(String s)`：向标准输出（控制台）打印一行文字，末尾自动换行。`System` 是系统类，`out` 是其中代表标准输出流的静态对象，`println` 是其方法。
- `System.out.print(String s)`：打印文字但**不换行**。
- `new ClassName()`：创建一个 ClassName 类的新对象实例，调用对应的构造方法。返回该对象的引用。
- `public`：访问修饰符，表示该方法/字段对所有类公开可见。
- `static`：静态修饰符，表示该成员属于类本身而非某个实例。`main` 方法必须是 `static` 的，因为 JVM 启动时还没有任何对象实例。
- `void`：返回类型，表示该方法执行完毕后不返回任何值。
- `int`：整数原始类型，32位有符号整数，范围约 -21亿 到 +21亿。
- `String[]`：String 类型的数组。`main` 方法的参数 `String[] args` 接收命令行传入的参数列表。
- `class`：关键字，用于声明一个类。
- `./mvnw clean compile`：Maven Wrapper 命令，清理并重新编译项目。
- `./mvnw exec:java`：Maven 命令，执行项目的 main 方法。
- `pom.xml`：Maven 项目的核心配置文件（Project Object Model），定义依赖、构建规则等。

---

## ⚠️ 4. 魔鬼细节与避坑指南

- **类名与文件名必须一致**：在 Java 中，`public` 类的类名必须与其所在的 `.java` 文件名完全相同（包括大小写），否则编译报错。例如 `class HelloWorld` 必须存在于 `HelloWorld.java` 文件中。

- **构造方法无返回类型**：这是初学者极易犯的错误。如果你写了 `void Counter() {...}`，这不是构造方法，而是一个普通的名为 `Counter` 的方法。真正的构造方法什么返回类型都不写，连 `void` 也不写。

- **`static` 的含义**：`main` 方法是 `static` 的。这意味着你不需要先创建 HelloWorld 的对象就能调用它。但在 `static` 方法中，你无法直接访问非 `static` 的属性或方法（因为此时对象还不存在）。这个坑后面会遇到，先记住。

- **Java 不是 JavaScript**：两者几乎没有关系。遇到"Java Script"相关的搜索结果或教程，对 Java 学习没有帮助，勿混淆。

- **Android Java 不同**：幻灯片明确指出，Android 版的 Java 与标准 Java **非常不同（VERY different）**。本课所学是标准 Java，不适用于 Android 开发。

- **对象间数据完全独立**：两个 `Counter` 对象各自拥有独立的 `count` 字段，修改一个不会影响另一个。这是对象封装性的直接体现，但初学者常误以为"同类的对象共享数据"。

- **`new` 关键字不可省略**：创建对象必须使用 `new`。`Counter c = Counter();` 会编译报错，必须写 `Counter c = new Counter();`。

- **Lab 前需预习 Workbook**：课程采用"三明治"结构——自学→Lab→自学。去 Lab 之前必须已经打开过 Workbook，不能把 Lab 当作第一次接触材料的时机。

- **Java 最低版本要求**：本课程要求 **至少 Java 17**。使用过低版本会导致部分语法不可用或行为不同。

- **Maven 首次运行很慢**：第一次执行 `mvnw compile` 时，Maven 需要从网络下载项目依赖，可能需要较长时间。这是正常现象，不是卡死。

- **BUILD FAILURE 的处理顺序**：先在 IntelliJ 内确认代码无红色报错并能成功运行，再回到命令行。命令行 `BUILD FAILURE` 通常是代码本身有问题，而非构建工具的问题。

---

## 📋 附录：本课程结构速览

| 组成部分 | 时间/地点 | 内容 |
|---------|----------|------|
| 每周 Workbook（自学） | 课前自学 | 理论任务 + 编程练习，"问题导向"学习 |
| 每周 Practical Briefing（讲解） | 周一 10:00, MBV 2.11 | 讲解 Workbook 要点、关键概念和工具 |
| 每周 Practical Lab（实验课） | 约周一 11:00 起，约2小时 | 一对一辅助，解决问题 |
| 每周 Theory Lecture（理论讲座） | 周四 12:00, Chemistry LT2 | 深入（Java/OOP底层细节）+ 宽广（软件开发全景） |

**评估方式**：
- 3周实践大作业（从第10周开始）：占 **70%**
- 期末笔试（暑期考试周）：占 **30%**
