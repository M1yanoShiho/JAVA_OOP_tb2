# Week 9: Polymorphism and Double Dispatch（多态与双重分派）

## 🎯 1. 核心理论深挖 (Lecture & Slides 深度解析)

---

### 1.1 回顾：单分派（Single Dispatch）是什么？

Java 中最常见的多态是**单分派（Single Dispatch）**：运行时根据**调用者（receiver）对象**的实际类型，动态决定调用哪个版本的方法。

```java
Mammal mammal = new Dog();   // 编译时类型：Mammal；运行时类型：Dog
mammal.makeNoise();          // 运行时解析为 Dog.makeNoise()，而非 Mammal.makeNoise()
```

- **"Single"** 的含义：分派仅依赖**一个**类型——即接收方（receiver）的运行时类型。
- 方法的**参数类型**在 Java 中是**静态解析**的（编译期确定），不参与运行时分派。

---

### 1.2 问题引入：为什么需要双重分派（Double Dispatch）？

考虑一个场景：两个对象之间的**交互行为取决于双方的实际类型**。

```
(mammal1 & mammal2).makeNoise()
```

交互结果不仅取决于 `mammal1` 的类型，还取决于 `mammal2` 的类型。例如：
- `Dog` 遇到 `Dog` → 互相吠叫
- `Dog` 遇到 `Cat` → 追逐
- `Cat` 遇到 `Cat` → 互相忽视

**典型应用场景：**
- **游戏碰撞检测（Collision Detection）**：子弹打到墙 vs 子弹打到玩家 vs 玩家踩到弹簧，不同组合产生不同效果。
- **石头剪刀布（Rock-Paper-Scissors）**：胜负取决于双方出的手势组合。
- **机器人交互（Robot greeting）**：TranslationRobot 遇到 CarrierRobot 与 CarrierRobot 遇到 CarrierRobot 的行为不同。

Java **原生不支持**双重分派——参数类型是静态解析的，因此需要用编程技巧模拟。

---

### 1.3 方案一：大型 Switch 语句（The Big Switch）

最直观的解决方案：给每个类型加一个枚举字段（type tag），然后用 `switch` 枚举所有组合：

```java
enum MammalType { DOG, CAT, RABBIT }

class Mammal {
    MammalType type;
}

void handleInteraction(Mammal a, Mammal b) {
    switch (a.type) {
        case DOG:
            switch (b.type) {
                case DOG: // dog vs dog 的逻辑
                case CAT: // dog vs cat 的逻辑
                // ...
            }
        case CAT:
            // ...
    }
}
```

**优点：**
- 代码执行路径清晰，**易于单步调试**（debug 时 step through 简单直观）。

**缺点（讲义原话）：**
- **新增/删除类型是大工程**，编译器**不会**帮助验证你是否更新了所有 switch 分支——遗漏是静默的 bug。
- 需要为所有类型维护一个 **type 字段**（类型标签），违背了"用类型系统表达类型"的 OO 原则。
- **Switch 语句倾向于蔓延和复制**（switch statements tend to grow and show up as code replication throughout the project）：随着功能增加，switch 语句会在代码库各处重复出现，形成维护噩梦。

---

### 1.4 方案二：函数指针 / 分派表（Dispatch Table / Function Pointer Table）

将行为封装进一张二维查找表（矩阵），以两个对象的类型作为键，查找对应的处理逻辑：

```
        | DOG        | CAT        | RABBIT     |
--------|------------|------------|------------|
DOG     | handler_DD | handler_DC | handler_DR |
CAT     | handler_CD | handler_CC | handler_CR |
RABBIT  | handler_RD | handler_RC | handler_RR |
```

**优点：**
- **表与代码解耦**：行为逻辑集中在表中，表的修改对调用方代码的影响较小（相比 switch 语句侵入全局的情况）。
- 可运行时动态修改表内容（热插拔行为）。

**缺点（讲义原话）：**
- **调试极其痛苦**：函数指针调用时无法直接 step into，调试器常常无法正确跳转到目标实现。
- **仍然需要 type 字段**：本质上还是依赖外部的类型标签，没有彻底解决 OO 类型系统与 dispatch 的整合问题。

---

### 1.5 方案三（正确方案）：Java 中的双重分派 —— 利用单分派递归模拟

这是本节课的**核心解决方案**。关键洞察：

> Java 只支持单分派（receiver 的运行时类型动态解析），但**参数类型是静态的**。
> 解法：将"静态的参数"变成"动态的 receiver"，即再做一次方法调用，把参数对象变成新的 receiver。

**两步分派过程（以 Robot 示例为例）：**

1. **第1次分派（1st dispatch）**：在 receiver 上动态分派
   `c3po.greet(c4po)` → JVM 查看 `c3po` 的运行时类型是 `TranslationRobot`，调用 `TranslationRobot.greet(AbstractRobot other)`

2. **第2次分派（2nd dispatch）**：在原来的参数对象上动态分派
   在 `greet(AbstractRobot other)` 内部，调用 `other.greet(this)` → JVM 查看 `other`（即 `c4po`）的运行时类型是 `TranslationRobot`，调用 `TranslationRobot.greet(TranslationRobot other)` → **两个类型都动态解析了！**

---

### 1.6 完整 Robot 示例代码解析

这是讲义中给出的完整双重分派示范代码，有三个类层次。

**设计结构：**

```
AbstractRobot（抽象基类）
├── TranslationRobot（翻译机器人）
└── CarrierRobot（搬运机器人）
```

**`AbstractRobot.java`（抽象基类）：**

```java
abstract class AbstractRobot extends Robot {
    // 关键：声明三个重载版本的 greet()
    // greet(AbstractRobot) 是"第一轮接招"方法，必须重写为 other.greet(this)
    abstract void greet(AbstractRobot other);
    // 下面两个是"第二轮特化"方法，针对具体类型
    abstract void greet(TranslationRobot other);
    abstract void greet(CarrierRobot other);
}
```

**`TranslationRobot.java`：**

```java
public class TranslationRobot extends AbstractRobot {

    // 第1次分派落在这里（当 receiver 是 TranslationRobot，参数是 AbstractRobot 时）
    // 立刻做第2次分派：other.greet(this) — 把 this（已知类型 TranslationRobot）作为参数
    void greet(AbstractRobot other) {
        other.greet(this);   // ← 核心：this 的静态类型是 TranslationRobot，触发重载决议
    }

    // 第2次分派落点：TranslationRobot 遇到 TranslationRobot
    void greet(TranslationRobot other) {
        talk("'Hello from a TranslationRobot to another.'");
    }

    // 第2次分派落点：TranslationRobot 遇到 CarrierRobot（注意：消息文字与 Carrier 视角相反）
    void greet(CarrierRobot other) {
        talk("'Hello from a CarrierRobot to a TranslationRobot.'");
    }
}
```

**`CarrierRobot.java`：**

```java
class CarrierRobot extends AbstractRobot {

    // 第1次分派落在这里（当 receiver 是 CarrierRobot，参数是 AbstractRobot 时）
    void greet(AbstractRobot other) {
        other.greet(this);   // ← 核心：this 的静态类型是 CarrierRobot
    }

    // 第2次分派落点：CarrierRobot 遇到 TranslationRobot
    void greet(TranslationRobot other) {
        talk("'Hello from a TranslationRobot to a CarrierRobot.'");
    }

    // 第2次分派落点：CarrierRobot 遇到 CarrierRobot
    void greet(CarrierRobot other) {
        talk("'Hello from a CarrierRobot to another.'");
    }
}
```

**`DispatchWorld.java`（main 方法，演示4次调用）：**

```java
class DispatchWorld {
    public static void main(String[] args) {
        AbstractRobot c3po = new TranslationRobot("e");
        AbstractRobot c4po = new TranslationRobot("o");
        AbstractRobot c5po = new CarrierRobot();
        AbstractRobot c6po = new CarrierRobot();

        c3po.greet(c4po);  // Translation vs Translation
        c5po.greet(c4po);  // Carrier vs Translation
        c4po.greet(c5po);  // Translation vs Carrier
        c5po.greet(c6po);  // Carrier vs Carrier
    }
}
```

---

### 1.7 双重分派调用链追踪（以 `c5po.greet(c4po)` 为例）

```
c5po.greet(c4po)
│
│ 第1次分派：c5po 的运行时类型是 CarrierRobot
│ 参数 c4po 的编译时类型是 AbstractRobot
│ → 调用 CarrierRobot.greet(AbstractRobot other)
│
└─→ other.greet(this)
    │
    │ 第2次分派：other（即c4po）的运行时类型是 TranslationRobot
    │ this 的静态类型是 CarrierRobot（在 CarrierRobot 类内部，this 类型已知）
    │ → 调用 TranslationRobot.greet(CarrierRobot other)
    │
    └─→ talk("'Hello from a TranslationRobot to a CarrierRobot.'")
```

关键理解：`other.greet(this)` 中，`this` 的**静态类型**（编译期类型）在子类方法中已经确定为具体子类类型（`CarrierRobot`），这触发了正确的重载决议。

---

### 1.8 为什么朴素重载（Naive Overloading）不工作？

讲义第10-11页特别指出了一个常见误解：仅仅用重载来解决双重分派**不会生效**。

```java
// 错误尝试：
class MammalInteraction {
    void interact(Dog a, Dog b)    { /* dog vs dog */ }
    void interact(Dog a, Cat b)    { /* dog vs cat */ }
    void interact(Cat a, Dog b)    { /* cat vs dog */ }
    // ...
}

Mammal m1 = new Dog();
Mammal m2 = new Cat();
interact(m1, m2);  // ❌ 无法正确分派！
```

**原因**：Java 的方法重载（overloading）是**编译期（静态）**解析的——编译器根据参数的**声明类型**（`Mammal`）选择重载版本，而不是运行时类型（`Dog`/`Cat`）。所以无论运行时实际类型是什么，编译器只会调用 `interact(Mammal, Mammal)` 版本（如果存在）或报错。

> **核心规律**：Java 中，**动态分派只发生在 receiver（`.`之前）**；参数类型的解析永远是静态的。

---

### 1.9 OO 双重分派方案的优缺点评价（讲义第13页）

**优点：**
- **许多错误在编译期就能捕获**：如果新增了一个子类但忘记实现某个 `greet()` 重载，编译器会报错（因为抽象类要求实现所有抽象方法）——这是相比 Big Switch 的巨大优势。
- **彻底避免了 switch 语句的问题**：没有全局 switch，没有 type 字段，逻辑分散在各子类中，遵循 OCP（开闭原则）——对扩展开放，只需新增子类。

**缺点（讲义原话）：**
- **难以理解**，尤其对不熟悉 Visitor 设计模式的人：代码跳转路径反直觉，新手读代码时很难追踪执行流程。
- **这是一个面向对象的方案，却违反了许多面向对象的理念**：
  - **破坏封装（breaks encapsulation）**：一个方法调用横跨了多个类型，各类之间形成紧耦合（每个子类都需要知道所有其他子类的存在——`greet(TranslationRobot)`, `greet(CarrierRobot)` 都要在 `AbstractRobot` 中声明）。
  - 新增第三种机器人类型（如 `SentinelRobot`）时，需要在**所有**现有子类中添加新的重载方法，违反了 OCP 的精神。

---

### 1.10 与 Visitor 设计模式的关系

双重分派正是 **Visitor 设计模式（访问者模式）**的底层实现机制：

| Visitor 模式角色 | 对应 Robot 示例 |
|---|---|
| `Element`（被访问的元素）| `AbstractRobot` |
| `ConcreteElement` | `TranslationRobot`, `CarrierRobot` |
| `Visitor`（访问者接口） | 同为 `AbstractRobot`（这是对称的双重分派） |
| `accept(Visitor v)` | `greet(AbstractRobot other)` |
| `visit(ConcreteElement e)` | `greet(TranslationRobot)`, `greet(CarrierRobot)` |

在标准 Visitor 模式中：
- `element.accept(visitor)` 是第1次分派（在 element 上）
- 在 `accept()` 内调用 `visitor.visit(this)` 是第2次分派（在 visitor 上）

Robot 示例是一个**对称**的双重分派（两个对象角色相同），Visitor 通常是**非对称**的（element 和 visitor 是不同类型层次）。

---

## 💻 2. 核心代码剖析 (Workbook 实践复盘)

---

### 实践任务 1：实现完整的 Robot 双重分派系统

**目标**：将讲义中的 Robot 示例完整实现，理解两次分派的代码跳转路径。

**核心代码实现：**

```java
// AbstractRobot.java — 基础抽象类，声明所有 greet 重载
abstract class AbstractRobot {
    protected String name;

    public AbstractRobot(String name) {
        this.name = name;
    }

    protected void talk(String message) {
        System.out.println(name + " says: " + message);
    }

    // 第1次分派的"接球"方法：参数是基类类型
    // 子类实现：必须调用 other.greet(this) 触发第2次分派
    abstract void greet(AbstractRobot other);

    // 第2次分派的"落地"方法：参数是具体子类类型（在子类中重写）
    abstract void greet(TranslationRobot other);
    abstract void greet(CarrierRobot other);
}

// TranslationRobot.java
public class TranslationRobot extends AbstractRobot {
    private String suffix;

    public TranslationRobot(String suffix) {
        super("TranslationRobot-" + suffix);
        this.suffix = suffix;
    }

    @Override
    void greet(AbstractRobot other) {
        // 1st dispatch 落点：this 是 TranslationRobot，other 类型未知
        // 将 other 变为 receiver，this（已知是 TranslationRobot）变为参数 → 触发 2nd dispatch
        other.greet(this);
    }

    @Override
    void greet(TranslationRobot other) {
        // 2nd dispatch 落点：两个都是 TranslationRobot
        talk("'Hello from a TranslationRobot to another TranslationRobot.'");
    }

    @Override
    void greet(CarrierRobot other) {
        // 2nd dispatch 落点：自己是 TranslationRobot，对方是 CarrierRobot
        // 注意：这里 "this" 是 TranslationRobot，"other" 是 CarrierRobot
        talk("'Hello from a CarrierRobot to a TranslationRobot.'");
    }
}

// CarrierRobot.java
class CarrierRobot extends AbstractRobot {

    public CarrierRobot() {
        super("CarrierRobot");
    }

    @Override
    void greet(AbstractRobot other) {
        // 1st dispatch 落点：this 是 CarrierRobot，other 类型未知
        other.greet(this);   // this 的静态类型是 CarrierRobot，触发 2nd dispatch
    }

    @Override
    void greet(TranslationRobot other) {
        // 2nd dispatch 落点：自己是 CarrierRobot，对方是 TranslationRobot
        talk("'Hello from a TranslationRobot to a CarrierRobot.'");
    }

    @Override
    void greet(CarrierRobot other) {
        // 2nd dispatch 落点：两个都是 CarrierRobot
        talk("'Hello from a CarrierRobot to another CarrierRobot.'");
    }
}

// DispatchWorld.java
class DispatchWorld {
    public static void main(String[] args) {
        AbstractRobot c3po = new TranslationRobot("e");   // TranslationRobot
        AbstractRobot c4po = new TranslationRobot("o");   // TranslationRobot
        AbstractRobot c5po = new CarrierRobot();           // CarrierRobot
        AbstractRobot c6po = new CarrierRobot();           // CarrierRobot

        // 所有变量编译期类型均为 AbstractRobot，但运行时类型不同
        c3po.greet(c4po);  // T.greet(AbstractRobot) → c4po.greet(c3po作为T) → T.greet(T)
        c5po.greet(c4po);  // C.greet(AbstractRobot) → c4po.greet(c5po作为C) → T.greet(C)
        c4po.greet(c5po);  // T.greet(AbstractRobot) → c5po.greet(c4po作为T) → C.greet(T)
        c5po.greet(c6po);  // C.greet(AbstractRobot) → c6po.greet(c5po作为C) → C.greet(C)
    }
}
```

**关键点拆解：**
- 所有四个变量的**编译期类型都是 `AbstractRobot`**，这是双重分派的前提——如果变量声明为具体类型，重载就能直接在编译期解析，根本不需要双重分派。
- `other.greet(this)` 中，`this` 在子类方法体内的**静态类型就是该子类**（`TranslationRobot` 或 `CarrierRobot`），所以这一行触发的是重载决议（静态分派），而非动态分派。恰恰是这个静态类型的确定触发了正确的第2次分派。

---

### 实践任务 2：石头剪刀布（Rock-Paper-Scissors）双重分派实现

**目标**：用双重分派实现石头剪刀布的胜负判断，无需 if-else 链。

**核心代码实现：**

```java
// Shape.java — 抽象手势
abstract class Shape {
    // 第1次分派接口
    abstract String versus(Shape other);
    // 第2次分派接口（各具体类需实现）
    abstract String versusRock(Rock other);
    abstract String versusScissors(Scissors other);
    abstract String versusPaper(Paper other);
}

class Rock extends Shape {
    @Override
    public String versus(Shape other) {
        return other.versusRock(this);   // 把自己（Rock）作为参数传过去
    }
    @Override public String versusRock(Rock other)       { return "Draw";  }
    @Override public String versusScissors(Scissors other){ return "Lose"; }  // 被剪刀剪 → 剪刀赢
    @Override public String versusPaper(Paper other)     { return "Win";   }  // 压纸 → 石头赢
}

class Scissors extends Shape {
    @Override
    public String versus(Shape other) {
        return other.versusScissors(this);
    }
    @Override public String versusRock(Rock other)        { return "Win";  }  // 被石头压 → 石头赢（但视角是scissors）
    @Override public String versusScissors(Scissors other){ return "Draw"; }
    @Override public String versusPaper(Paper other)      { return "Lose"; }
}

class Paper extends Shape {
    @Override
    public String versus(Shape other) {
        return other.versusPaper(this);
    }
    @Override public String versusRock(Rock other)        { return "Lose"; }
    @Override public String versusScissors(Scissors other){ return "Win";  }
    @Override public String versusPaper(Paper other)      { return "Draw"; }
}

// 使用示例
Shape player1 = new Rock();
Shape player2 = new Scissors();
// player1.versus(player2) → paper2.versusRock(rock) → "Lose"（从paper视角：被rock压败）
System.out.println(player1.versus(player2));  // 从 player1 视角：Win（Rock 赢 Scissors）
```

**关键点拆解：**
- `versusXxx()` 方法的**返回值视角**要统一定义：是"调用方赢/输"还是"参数方赢/输"，必须保持一致。
- 3种手势 × 3种手势 = 9种组合，全部在编译期由类型系统约束，无法遗漏（任何遗漏都会导致编译报错，因为抽象方法未实现）。

---

### 实践任务 3：碰撞检测（Collision Detection）双重分派

**目标**：游戏中不同类型的游戏对象（玩家、墙、子弹、弹簧）碰撞时产生不同效果。

**核心代码实现：**

```java
// GameObject.java
abstract class GameObject {
    abstract void collideWith(GameObject other);   // 1st dispatch 接口
    abstract void collideWithPlayer(Player other); // 2nd dispatch 接口
    abstract void collideWithWall(Wall other);
    abstract void collideWithBullet(Bullet other);
}

class Player extends GameObject {
    @Override
    void collideWith(GameObject other) {
        other.collideWithPlayer(this);   // 触发 2nd dispatch，this 类型确定为 Player
    }

    @Override void collideWithPlayer(Player other) {
        System.out.println("Player bumps into Player — push apart");
    }

    @Override void collideWithWall(Wall other) {
        System.out.println("Player hits Wall — stop moving");
    }

    @Override void collideWithBullet(Bullet other) {
        System.out.println("Player hit by Bullet — lose health");
    }
}

class Bullet extends GameObject {
    @Override
    void collideWith(GameObject other) {
        other.collideWithBullet(this);
    }

    @Override void collideWithPlayer(Player other) {
        System.out.println("Bullet hits Player — bullet disappears, player loses health");
    }

    @Override void collideWithWall(Wall other) {
        System.out.println("Bullet hits Wall — bullet disappears");
    }

    @Override void collideWithBullet(Bullet other) {
        System.out.println("Bullet hits Bullet — both disappear");
    }
}

// Wall 类类似，省略...
```

---

## 🔍 3. 核心 API 与语法字典

| 概念/语法/方法 | 所在位置 | 作用说明 |
|---|---|---|
| **单分派（Single Dispatch）** | JVM 运行时 | 根据 receiver（`.` 前对象）的运行时类型动态选择方法；Java 默认多态机制 |
| **双重分派（Double Dispatch）** | 设计技巧 | 方法选择依赖**两个**对象的运行时类型；Java 不原生支持，需编码模拟 |
| **方法重载（Overloading）** | Java 编译期 | 同名方法按参数**声明类型**（静态）选择；**不参与运行时分派**，无法实现双重分派 |
| **方法覆盖（Overriding）** | JVM 运行时 | 子类覆盖父类方法，运行时根据 receiver 实际类型动态选择；单分派的实现机制 |
| `abstract void greet(AbstractRobot other)` | 抽象基类 | 第1次分派的"接球"方法；实现体固定为 `other.greet(this)` |
| `abstract void greet(TranslationRobot other)` | 抽象基类 | 第2次分派的"落地"方法；参数是具体子类类型，由重载静态解析 |
| `other.greet(this)` | 子类实现体 | 双重分派的核心一行：将参数对象变为新的 receiver，`this` 提供静态具体类型 |
| **Big Switch** | 实现模式 | 用 type 枚举字段 + switch 语句枚举所有类型组合；简单但难以维护 |
| **Dispatch Table** | 实现模式 | 用二维查找表（函数指针矩阵）映射类型组合到行为；表与代码解耦但调试困难 |
| **Visitor Pattern（访问者模式）** | GoF 设计模式 | 双重分派的标准化应用；`accept(visitor)` + `visitor.visit(this)` 两步分派 |
| `accept(Visitor v)` | Visitor 模式 | 对应双重分派的第1次分派方法（在 Element 上） |
| `visit(ConcreteElement e)` | Visitor 模式 | 对应双重分派的第2次分派落点（在 Visitor 上，参数为具体类型） |
| **Static type（静态类型）** | Java 编译期 | 变量声明时的类型，用于重载决议（Overloading Resolution）；不随运行时改变 |
| **Dynamic type（动态类型）** | Java 运行时 | 对象在堆上的实际类型，用于虚方法分派（Overriding）；由实例化时确定 |
| **开闭原则（OCP）** | 设计原则 | 对扩展开放，对修改关闭；Big Switch 违反此原则，OO 双重分派更符合但不完全遵守 |
| **单一职责原则（SRP）** | 设计原则 | 双重分派将交互行为分散到各子类中，可能导致职责模糊 |

---

## ⚠️ 4. 魔鬼细节与避坑指南

- **细节 1：Java 重载是编译期静态决议，永远不要指望它实现运行时双重分派**
  这是本节课最核心的认知。`overload(Dog a, Cat b)` 和 `overload(Mammal a, Mammal b)` 中，如果调用时变量是 `Mammal` 类型，编译器**永远**选择 `overload(Mammal, Mammal)`，无论运行时实际是什么子类。记住：重载（Overloading）≠ 多态（Polymorphism），前者静态，后者动态。

- **细节 2：双重分派的第1次分派方法体内，`this` 的静态类型已经确定**
  在 `CarrierRobot.greet(AbstractRobot other)` 方法体内，`this` 的静态类型是 `CarrierRobot`（不是 `AbstractRobot`）。因此 `other.greet(this)` 中的 `this` 参数触发的是**重载决议**（选择 `greet(CarrierRobot)`），而非动态分派。这是整个机制能工作的关键——两次分派，一次动态（overriding），一次静态（overloading），合力实现了双重分派。

- **细节 3：新增类型时，所有现有类都需要修改**
  如果在 Robot 示例中新增 `SentinelRobot`，需要：
  1. 在 `AbstractRobot` 中新增 `abstract void greet(SentinelRobot other)`
  2. 在 `TranslationRobot` 和 `CarrierRobot` 中都实现该方法
  3. 在 `SentinelRobot` 中实现所有三个 `greet(TranslationRobot)`, `greet(CarrierRobot)`, `greet(SentinelRobot)`
  这是双重分派方案最大的维护成本：**N 种类型需要 N² 个方法**（组合爆炸）。

- **细节 4：不要混淆"第1次分派的参数类型"必须是基类**
  第1次分派方法（如 `greet(AbstractRobot other)`）的参数**必须是最顶层的基类/接口类型**，这样任何子类对象都能传入并触发分派。如果声明为具体类型（如 `greet(TranslationRobot other)`），那只是普通重载，第1次分派就已经是静态决议了。

- **细节 5：Big Switch 中类型枚举字段（type tag）违反 OO 原则**
  在面向对象中，"对象的类型"应该由对象自身的类（class）来表达，而不是由额外的枚举字段。手动维护 type 字段：1）可能与实际运行时类型不同步（出现矛盾状态）；2）新增类型时容易忘记更新；3）使用 `instanceof` 或 type switch 表明设计可能有问题。

- **细节 6：双重分派破坏封装是内在缺陷，不可消除**
  OO 双重分派要求每个子类都"认识"所有其他子类（因为要声明 `greet(OtherConcreteType)` 方法），这是不可避免的耦合。随着类型数量增加，这种耦合急剧加重。如果类型数量超过3-4种，应认真考虑是否有更合适的架构（如策略模式、责任链、或者接受 Big Switch 的简单性）。

- **细节 7：分派表（Dispatch Table）调试困难的实质**
  函数指针（在 Java 中用 `Map<Pair<Class, Class>, BiFunction<A, B, Result>>` 实现）调用时，调试器无法在编译时知道实际调用的是哪个函数体，Step Into 会跳转到 `Map.get()` 的 JDK 内部实现，而非业务逻辑。这在生产调试时极其痛苦。

- **细节 8：Visitor 模式与双重分派的非对称性**
  Robot 示例是**对称**双重分派（两个对象是同一类型层次，互相调用 `greet`）。标准 Visitor 模式是**非对称**的：`Element` 类层次和 `Visitor` 类层次相互独立，通过 `accept/visit` 两步跨越两个类型层次。理解这个区别有助于在实际项目中正确识别何时用 Visitor。

- **细节 9：多重分派（Multiple Dispatch）是双重分派的推广**
  如果行为依赖三个或更多对象的类型，则需要多重分派（Triple/Multiple Dispatch）。Java 仍然不原生支持，只能继续"嵌套递归调用"：第1次分派 → 第2次分派 → 第3次分派……复杂度随之急剧上升，此时通常更建议重新审视设计。
