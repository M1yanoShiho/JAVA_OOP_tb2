# Week 10: Polymorphism and Visitor Pattern（多态与访问者模式）

## 🎯 1. 核心理论深挖 (Lecture & Slides 深度解析)

---

### 1.1 引言：多态的价值（讲义引用）

> "Polymorphism is very useful for practical programming because it allows the uniform manipulation of objects of different, but related sub-classes using methods of a common super-class."
> —— Jürgen Winkler

多态的本质：用**父类/接口类型**统一操作不同子类对象，调用同一接口但在运行时执行各自的实现。这是本周 Visitor 模式的基础。

---

### 1.2 回顾：抽象类（Abstract Classes）

- `abstract` 关键字加在类上：**阻止该类被实例化**（概念性类，如 `Mammal`、`Shape`、`AbstractRobot`，在现实中没有直接对应的"纯实例"）。
- `abstract` 关键字加在方法上：**只有声明，没有实现**；所有非抽象子类**必须**实现所有抽象方法。
- 含有一个或多个抽象方法的类，**必须**被声明为 `abstract`（否则编译报错）。

```java
abstract class AbstractRobot extends Robot {
    // 抽象方法：有声明，无方法体
    abstract void greet(AbstractRobot other);
    abstract void greet(TranslationRobot other);
    abstract void greet(CarrierRobot other);
}
// new AbstractRobot() → ❌ 编译报错，不可实例化
```

**抽象类 vs 接口的核心区别**：抽象类可以有字段、构造器和有实现的普通方法；接口（传统上）只有抽象方法和常量（Java 8 起接口可有 `default` 方法）。

---

### 1.3 回顾：子类 = 子类型（Sub-class = Sub-type）

讲义明确定义：

> **SUB-CLASS = SUB-TYPE with INHERITANCE + POLYMORPHISM**

- **继承（Inheritance）**：子类从父类自动获得所有字段和方法（`extends` 关键字）。
- **多态（Polymorphism）**：子类对象可以在任何需要父类类型的地方使用（Liskov 替换原则的体现）。

```java
// 父类类型的引用可以指向子类对象
AbstractRobot c3po = new TranslationRobot("e");  // ✅ 合法
// c3po 的编译期类型：AbstractRobot；运行时类型：TranslationRobot
```

---

### 1.4 回顾：双重分派（Double Dispatch）

Java 原生只支持**单分派**（方法选择仅基于 receiver 的运行时类型）。双重分派技巧：

1. **第1次分派**：在 receiver 上动态分派 → 调用 `receiver.greet(AbstractRobot other)`（子类重写版本）
2. **第2次分派**：在方法体内调用 `other.greet(this)` → `this` 的静态类型已确定为具体子类，触发正确重载

核心规律：**Java 中动态分派只发生在 receiver（`.` 之前）；参数类型的解析永远是静态（编译期）的。** 双重分派通过将参数对象变为新的 receiver 来绕过这一限制。

---

### 1.5 Visitor 模式的动机：如何在不修改数据结构的前提下新增操作？

**核心问题**：假设已有一套稳定的对象结构（如二叉树 `Fork`/`Leaf`），现在需要添加各种新操作（求和、求积、打印、序列化……）。如果把每个操作都加进 `Tree` 类，会导致：
- 类变得臃肿（违反 SRP 单一职责原则）
- 每次新增操作都要修改已有类（违反 OCP 开闭原则）

**Visitor 模式的解决方案（讲义原话）**：

> The Visitor Pattern facilitates the **addition of new operations to existing object structures without modifying those structures**.
> A visitor class is created that implements all of the appropriate specializations.
> The visitor takes the instance reference as input, and implements the goal through **double dispatch**.

**关键设计思想**：将"操作"从"数据结构"中彻底分离，封装进独立的 Visitor 对象。

---

### 1.6 Visitor 模式的 UML 结构（参与者全解析）

讲义第11页展示了完整的 UML 类图，包含5类参与者：

```
Client ──────────────────────────────────────────────────────────────
   │                                                                  │
   │ association（直接引用）                                           │
   ▼                                                                  ▼
Element（abstract）                                           Visitor（abstract/interface）
  void accept(Visitor)                                          void visit(ConcreteElement1)
      ▲                                                          void visit(ConcreteElement2)
      │ inheritance（继承）                                           ▲            ▲
  ┌───┴───┐                                                      ┌────┘            └────┐
ConcreteElement1   ConcreteElement2                       ConcreteVisitorA     ConcreteVisitorB
void accept(Visitor) void accept(Visitor)                void visit(CE1)      void visit(CE1)
                                                         void visit(CE2)      void visit(CE2)
      │
      │ composition（组合）
      ▼
   可包含多个子 Element
```

**各角色职责：**

| 角色 | 中文名 | 职责 |
|------|-------|------|
| `Element`（抽象） | 元素接口 | 声明 `accept(Visitor)` 方法，使元素能被访问 |
| `ConcreteElement` | 具体元素 | 实现 `accept(v) { v.visit(this); }`，将自身传给 visitor |
| `Visitor`（抽象） | 访问者接口 | 为每种 ConcreteElement 声明一个 `visit()` 重载方法 |
| `ConcreteVisitor` | 具体访问者 | 实现每个 `visit()` 方法，封装一个具体操作 |
| `Client` | 客户端 | 创建对象结构和 visitor，并触发遍历（`element.accept(visitor)`）|

---

### 1.7 核心示例：二叉树（Binary Tree）访问者

这是讲义中最完整的代码示例，贯穿第15-19页。

**场景设定**：
- 数据结构：二叉树，节点只有两种类型：`Fork`（有左右子树）和 `Leaf`（有整数值）
- 需求：对同一棵树执行不同操作（求所有叶节点之和、求积）
- 约束：**操作定义不能修改 `Tree`、`Fork`、`Leaf` 类**

**树的结构（讲义示例）：**
```
      Fork(n12, l3)
     /            \
Fork(l1, l2)     Leaf(3)
  /      \
Leaf(1)  Leaf(2)
```

#### Element 侧：Tree 类层次

```java
// Tree.java — 抽象父类（Element 角色）
abstract class Tree {
    // 所有树节点必须能接受访问者
    abstract void accept(Visitor v);
}

// Leaf.java — 叶节点（ConcreteElement1）
class Leaf extends Tree {
    int value;

    Leaf(int value) {
        this.value = value;
    }

    @Override
    void accept(Visitor v) {
        v.visit(this);   // 第2次分派：this 静态类型是 Leaf → 调用 v.visit(Leaf)
    }
}

// Fork.java — 分叉节点（ConcreteElement2）
class Fork extends Tree {
    Tree l;   // 左子树
    Tree r;   // 右子树

    Fork(Tree l, Tree r) {
        this.l = l;
        this.r = r;
    }

    @Override
    void accept(Visitor v) {
        v.visit(this);   // 第2次分派：this 静态类型是 Fork → 调用 v.visit(Fork)
    }
}
```

**关键设计决策**：`accept()` 内部只做一件事：`v.visit(this)`。注意 `this` 的静态类型在子类方法体内就是该具体子类（`Leaf` 或 `Fork`），这触发了正确的 `visit()` 重载选择。

#### Visitor 侧：Visitor 类层次

```java
// Visitor.java — 抽象访问者（Visitor 角色）
abstract class Visitor {
    // 为每种具体 Element 类型声明一个 visit() 重载
    abstract void visit(Fork t);
    abstract void visit(Leaf t);
}

// SumVisitor.java — 求和访问者（ConcreteVisitorA）
class SumVisitor extends Visitor {
    int total;   // 存储结果（状态由 visitor 持有）

    @Override
    void visit(Fork fork) {
        // Fork 节点：不持有值，递归访问两个子树
        fork.l.accept(this);   // 第1次分派：根据 l 的运行时类型选择 accept()
        fork.r.accept(this);   // 第1次分派：根据 r 的运行时类型选择 accept()
    }

    @Override
    void visit(Leaf leaf) {
        // Leaf 节点：累加值
        total += leaf.value;
    }
}

// ProdVisitor.java — 求积访问者（ConcreteVisitorB）
class ProdVisitor extends Visitor {
    int total = 1;   // 初始值为 1（乘法单位元）

    @Override
    void visit(Fork fork) {
        fork.l.accept(this);
        fork.r.accept(this);
    }

    @Override
    void visit(Leaf leaf) {
        total *= leaf.value;
    }
}
```

#### Client：VisitorWorld

```java
class VisitorWorld {
    public static void main(String[] args) {
        // 构建对象结构
        Tree l1 = new Leaf(1);
        Tree l2 = new Leaf(2);
        Tree l3 = new Leaf(3);
        Tree n12 = new Fork(l1, l2);
        Tree tree = new Fork(n12, l3);

        // 创建不同的访问者，对同一棵树执行不同操作
        SumVisitor sumV = new SumVisitor();
        ProdVisitor prodV = new ProdVisitor();

        tree.accept(sumV);    // 求和：1+2+3=6
        tree.accept(prodV);   // 求积：1×2×3=6（此例凑巧相同）

        System.out.println("sum: " + sumV.total + " prod: " + prodV.total);
        // 输出：sum: 6 prod: 6
    }
}
```

---

### 1.8 完整的双重分派调用追踪（`tree.accept(sumV)` 展开）

以 `tree`（运行时类型 `Fork`）调用 `accept(sumV)` 为例：

```
tree.accept(sumV)
│
│ #1 第1次分派：tree 的运行时类型是 Fork
│ → 调用 Fork.accept(Visitor v)
│
└─→ v.visit(this)   // this = fork n12root, 静态类型 Fork
    │
    │ #2 第2次分派：v 的运行时类型是 SumVisitor；参数 this 静态类型 Fork
    │ → 调用 SumVisitor.visit(Fork fork)
    │
    └─→ fork.l.accept(this)    // l = Fork(l1,l2)
    │   └─→ SumVisitor.visit(Fork fork)  → 继续递归
    │       └─→ fork.l.accept(this)  // l1 = Leaf(1)
    │           └─→ SumVisitor.visit(Leaf leaf) → total += 1  (total=1)
    │       └─→ fork.r.accept(this)  // l2 = Leaf(2)
    │           └─→ SumVisitor.visit(Leaf leaf) → total += 2  (total=3)
    └─→ fork.r.accept(this)    // r = Leaf(3)
        └─→ SumVisitor.visit(Leaf leaf) → total += 3  (total=6)

最终：sumV.total = 6  ✅
```

**讲义注释（第17页）的4个步骤：**
1. `#1` 向树对象发送 accept 消息 → **动态分派到具体树类型**
2. `#2` 具体树的 accept 方法转发 → **动态分派到具体 visitor 的 visit 方法**
3. `#3` visitor 处理 visit 调用（执行操作逻辑）
4. `#4` 遍历结束后从 visitor 对象的属性（如 `total`）中读取结果

---

### 1.9 Visitor 模式的核心价值：解耦操作与数据结构

讲义第18-19页特别强调：

**灵活性（FLEXIBLE）**：
- 可以定义无数个不同的 `Visitor` 子类（`SumVisitor`、`ProdVisitor`、`PrintVisitor`、`SerializeVisitor`……）
- 每个 Visitor 提供不同的操作
- **无需改动 `Tree`、`Fork`、`Leaf` 的任何代码**

**整洁性（NEAT）**：
- 对树执行任意操作只需一种统一调用方式：`tree.accept(someVisitor)`

**解耦（DECOUPLING）**：
- 操作（Visitor）**不需要知道**数据结构如何实现或如何遍历，只需知道如何 visit 各节点类型
- 数据结构（Tree 类层次）**不需要知道**有哪些操作在它上面执行，两者可**独立开发**

---

### 1.10 真实世界示例：信用卡返现（Cashback Offers）

讲义第13-14页的现实案例：一家银行提供3种信用卡（Bronze/Silver/Gold），有3种商家（Fuel/Tesco/Cycle Republic），返现比例各不相同：

| 商家 / 卡种 | Bronze (免费) | Silver (£250) | Gold (£500) |
|---|---|---|---|
| Fuel（燃油） | 1% | 2% | 3% |
| Tesco（超市） | 0.5% | 1% | 2.5% |
| Cycle Republic（单车）| 0% | 1% | 5% |

**Visitor 模式映射：**
- **Element 层次（被访问者）**：`Shop`（抽象）→ `FuelShop`、`TescoShop`、`CycleRepublicShop`（具体商家）
- **Visitor 层次（访问者）**：`Card`（抽象）→ `BronzeCard`、`SilverCard`、`GoldCard`（具体卡种）
- **`accept(Card card)` 在 Shop 侧**；**`visit(FuelShop)`, `visit(TescoShop)`, `visit(CycleRepublicShop)` 在 Card 侧**
- 每种具体 `Card` 在各 `visit()` 方法中硬编码自己的返现比例
- 新增卡种：只需增加新的 `Card` 子类，不修改任何 `Shop` 类

---

### 1.11 实用 Java 特性一：可变参数（Variadic Arguments）

讲义第23页介绍了 `...` 语法（本周新引入的 Java 语言特性）。

**定义**：方法可以接受**不定数量**的参数（indefinite arity，零个或多个），用 `Type... paramName` 声明。参数在方法体内以**数组**形式访问。

```java
class Robot {
    void talk(String phrase) {
        // 处理单个 String 参数
        if (powerLevel >= 1.0f) {
            System.out.println(name + " says " + phrase);
            powerLevel -= 1.0f;
        } else {
            System.out.println(name + " is too weak to talk.");
        }
    }

    // 重载：接受一个必需参数 + 任意个额外参数
    void talk(String first, String... strings) {
        this.talk(first);               // 处理第一个
        for (String string : strings) { // strings 是 String 数组
            this.talk(string);
        }
    }
}
```

**调用示例：**
```java
Robot c3po = new Robot("C3PO");
c3po.charge(10);
c3po.talk("'A single hello, Java!'");            // 调用单参数版本
c3po.talk("'Hello again, Java.'",
          "'Hey again!'",
          "'Still talking!'");                    // 调用可变参数版本，strings 长度为2
```

**关键规则：**
- `...` 参数必须是**方法参数列表中最后一个**参数。
- 一个方法最多只能有**一个** `...` 参数。
- 调用者可以传 0 个、1 个或多个该类型的参数，也可以直接传一个该类型的数组。
- 方法体内 `strings` 等同于 `String[] strings`，用 for-each 遍历即可。

---

### 1.12 实用 Java 特性二：枚举类（Enum Classes）

讲义第24页以 OXO 游戏的 `Side` 为例介绍枚举。

**定义**：`enum` 替代 `class` 关键字声明枚举类。类体的**第一条语句**必须是该枚举类型的所有常量（实例）的固定列表。

```java
public enum Side {
    NOUGHT("O"), CROSS("X");   // 固定常量列表，调用了下方的构造器

    String symbol;

    // 构造器（package-private）：每个常量被声明时自动调用
    Side(String symbol) {
        this.symbol = symbol;
    }

    // 实例方法：枚举常量也是对象，可以有方法
    public String symbol() {
        return symbol;
    }

    // 实用方法：返回另一方
    public Side other() {
        return this == NOUGHT ? CROSS : NOUGHT;
    }
}
```

**使用示例：**
```java
Side sideA = Side.NOUGHT;
Side sideB = Side.CROSS;
Side sideC = Side.CROSS;

System.out.println(sideA == sideB);         // false（不同常量）
System.out.println(sideC == sideB);         // true（同一常量，可用 ==）
System.out.println(sideA.symbol());         // O
System.out.println(sideB.symbol());         // X
System.out.println(sideA.other().symbol()); // X（NOUGHT 的 other 是 CROSS）
```

**枚举的核心特性：**
1. **单例保证**：每个枚举常量在 JVM 中只有一个实例，永远不会重复创建 → 可以用 `==` 比较（而不是 `.equals()`）。
2. **枚举常量就是对象**：可以有字段、构造器、方法，与普通类相比只是实例固定。
3. **自动继承 `java.lang.Enum`**：免费获得 `name()`、`ordinal()`、`values()`、`valueOf()` 等方法。
4. **类型安全**：替代 `int` 常量（`public static final int NOUGHT = 0`）的安全方案，避免非法值传入。

---

## 💻 2. 核心代码剖析 (Workbook 实践复盘)

---

### 实践任务 1：实现完整的二叉树 Visitor 系统（核心代码）

**目标**：从零构建讲义中的 Tree + Visitor + SumVisitor + ProdVisitor 全套代码，并理解两次分派的跳转路径。

**完整可运行代码：**

```java
// ==================== Element 侧 ====================

abstract class Tree {
    abstract void accept(Visitor v);
}

class Leaf extends Tree {
    int value;

    Leaf(int value) {
        this.value = value;
    }

    @Override
    void accept(Visitor v) {
        // 第2次分派触发点：
        // this 的静态类型在这里就是 Leaf（不是 Tree）
        // 编译器选择 v.visit(Leaf) 而非 v.visit(Fork)
        v.visit(this);
    }
}

class Fork extends Tree {
    Tree l;
    Tree r;

    Fork(Tree l, Tree r) {
        this.l = l;
        this.r = r;
    }

    @Override
    void accept(Visitor v) {
        // 第2次分派触发点：this 静态类型是 Fork → 选择 v.visit(Fork)
        v.visit(this);
        // 注意：Fork 的 accept 不负责递归！递归在 Visitor.visit(Fork) 中完成
    }
}

// ==================== Visitor 侧 ====================

abstract class Visitor {
    abstract void visit(Fork t);
    abstract void visit(Leaf t);
}

class SumVisitor extends Visitor {
    int total = 0;

    @Override
    void visit(Fork fork) {
        // Visitor 负责"如何遍历"：向左右子树递归发送 accept
        fork.l.accept(this);   // 第1次分派（动态）：l 的运行时类型决定调用哪个 accept
        fork.r.accept(this);
    }

    @Override
    void visit(Leaf leaf) {
        total += leaf.value;
    }
}

class ProdVisitor extends Visitor {
    int total = 1;   // 乘法单位元

    @Override
    void visit(Fork fork) {
        fork.l.accept(this);
        fork.r.accept(this);
    }

    @Override
    void visit(Leaf leaf) {
        total *= leaf.value;
    }
}

// ==================== 新增操作：MaxVisitor（无需修改 Tree 类！）====================

class MaxVisitor extends Visitor {
    int max = Integer.MIN_VALUE;

    @Override
    void visit(Fork fork) {
        fork.l.accept(this);
        fork.r.accept(this);
    }

    @Override
    void visit(Leaf leaf) {
        if (leaf.value > max) max = leaf.value;
    }
}

// ==================== Client ====================

class VisitorWorld {
    public static void main(String[] args) {
        Tree l1 = new Leaf(1);
        Tree l2 = new Leaf(2);
        Tree l3 = new Leaf(3);
        Tree n12 = new Fork(l1, l2);
        Tree tree = new Fork(n12, l3);

        SumVisitor sumV = new SumVisitor();
        ProdVisitor prodV = new ProdVisitor();
        MaxVisitor maxV = new MaxVisitor();

        tree.accept(sumV);
        tree.accept(prodV);
        tree.accept(maxV);

        System.out.println("sum: " + sumV.total);    // 6
        System.out.println("prod: " + prodV.total);  // 6
        System.out.println("max: " + maxV.max);      // 3
    }
}
```

**关键点拆解：**
- **Tree 类层次的 `accept` 方法极为简单**：每个具体类只做 `v.visit(this)` 一行，绝不负责递归。递归的责任完全在 Visitor 的 `visit(Fork)` 中（通过 `fork.l.accept(this)` 和 `fork.r.accept(this)`）。
- 新增 `MaxVisitor` **完全不需要触碰 Tree、Fork、Leaf 的代码**，这正是 Visitor 模式的核心价值。

---

### 实践任务 2：信用卡返现 Visitor 实现

**目标**：将讲义第13-14页的返现表格映射为 Visitor 模式实现。

```java
// ==================== Element 侧：商家 ====================

abstract class Shop {
    abstract void accept(Card card);  // 接受信用卡访问（返现计算）
    abstract String name();
}

class FuelShop extends Shop {
    private double amount;
    FuelShop(double amount) { this.amount = amount; }

    @Override
    public void accept(Card card) {
        card.visit(this);   // this 静态类型 FuelShop → 触发正确的 visit 重载
    }

    public double amount() { return amount; }

    @Override
    public String name() { return "Fuel"; }
}

class TescoShop extends Shop {
    private double amount;
    TescoShop(double amount) { this.amount = amount; }

    @Override
    public void accept(Card card) { card.visit(this); }

    public double amount() { return amount; }

    @Override
    public String name() { return "Tesco"; }
}

class CycleRepublicShop extends Shop {
    private double amount;
    CycleRepublicShop(double amount) { this.amount = amount; }

    @Override
    public void accept(Card card) { card.visit(this); }

    public double amount() { return amount; }

    @Override
    public String name() { return "Cycle Republic"; }
}

// ==================== Visitor 侧：信用卡 ====================

abstract class Card {
    protected double cashback = 0.0;   // 累积返现金额

    abstract void visit(FuelShop shop);
    abstract void visit(TescoShop shop);
    abstract void visit(CycleRepublicShop shop);

    public double getCashback() { return cashback; }
}

class BronzeCard extends Card {  // 免费卡
    @Override public void visit(FuelShop shop)          { cashback += shop.amount() * 0.01; }
    @Override public void visit(TescoShop shop)         { cashback += shop.amount() * 0.005; }
    @Override public void visit(CycleRepublicShop shop) { /* 0% */ }
}

class SilverCard extends Card {  // £250/年
    @Override public void visit(FuelShop shop)          { cashback += shop.amount() * 0.02; }
    @Override public void visit(TescoShop shop)         { cashback += shop.amount() * 0.01; }
    @Override public void visit(CycleRepublicShop shop) { cashback += shop.amount() * 0.01; }
}

class GoldCard extends Card {    // £500/年
    @Override public void visit(FuelShop shop)          { cashback += shop.amount() * 0.03; }
    @Override public void visit(TescoShop shop)         { cashback += shop.amount() * 0.025; }
    @Override public void visit(CycleRepublicShop shop) { cashback += shop.amount() * 0.05; }
}

// ==================== Client ====================

class CashbackWorld {
    public static void main(String[] args) {
        // 一个月的消费记录
        List<Shop> purchases = List.of(
            new FuelShop(100.0),         // 加油 £100
            new TescoShop(200.0),        // Tesco 购物 £200
            new CycleRepublicShop(50.0)  // 买单车配件 £50
        );

        BronzeCard bronze = new BronzeCard();
        GoldCard gold = new GoldCard();

        for (Shop shop : purchases) {
            shop.accept(bronze);
            shop.accept(gold);
        }

        System.out.printf("Bronze cashback: £%.2f%n", bronze.getCashback());
        // 100*0.01 + 200*0.005 + 0 = 1 + 1 = £2.00
        System.out.printf("Gold cashback: £%.2f%n", gold.getCashback());
        // 100*0.03 + 200*0.025 + 50*0.05 = 3 + 5 + 2.5 = £10.50
    }
}
```

---

### 实践任务 3：可变参数方法的实现与调用

**目标**：理解 `String...` 语法，实现一个可接受任意数量字符串的工具方法。

```java
class StringUtils {

    // 普通方法：拼接两个字符串
    static String join(String a, String b) {
        return a + b;
    }

    // 可变参数：拼接任意数量字符串，以 separator 分隔
    static String join(String separator, String... parts) {
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < parts.length; i++) {
            if (i > 0) sb.append(separator);
            sb.append(parts[i]);
        }
        return sb.toString();
    }

    public static void main(String[] args) {
        System.out.println(join(", ", "a", "b", "c"));         // a, b, c
        System.out.println(join("-", "2025", "01", "01"));     // 2025-01-01
        System.out.println(join(", "));                         // （空字符串，0个 parts）

        // 也可以传入一个 String 数组
        String[] words = {"Hello", "World"};
        System.out.println(join(" ", words));                   // Hello World
    }
}
```

**关键点拆解：**
- `parts.length` 可以为 0（调用时不传任何可变参数）。
- 可变参数本质是语法糖：编译器将多个参数打包成数组传入，方法体内 `parts` 就是 `String[]`。
- 当最后一个参数已经是数组时，可以直接传数组给可变参数方法（如 `join(" ", words)`）。

---

### 实践任务 4：枚举类在 OXO 游戏中的应用

**目标**：用 `enum` 替代 `String`/`int` 常量表示游戏双方，获得类型安全和单例语义。

```java
public enum Side {
    NOUGHT("O"), CROSS("X");

    private final String symbol;

    // 私有构造器（enum 构造器隐式 private，不能 new）
    Side(String symbol) {
        this.symbol = symbol;
    }

    public String symbol() {
        return symbol;
    }

    // 优雅的"切换玩家"逻辑，无需 if-else
    public Side other() {
        return this == NOUGHT ? CROSS : NOUGHT;
    }
}

// 在游戏控制器中使用
class OXOController {
    private Side currentPlayer = Side.NOUGHT;   // 初始玩家

    public void switchPlayer() {
        currentPlayer = currentPlayer.other();   // 简洁切换
    }

    public boolean hasWon(Side player) {
        // 用 == 比较 enum 常量（比 .equals() 更直接）
        if (player == Side.NOUGHT) { /* 检查 O 是否赢 */ }
        return false;
    }
}
```

**`Side.values()` 和 `Side.valueOf()` 的额外能力：**
```java
for (Side s : Side.values()) {
    System.out.println(s.name() + " -> " + s.symbol()); // NOUGHT -> O, CROSS -> X
}
Side fromString = Side.valueOf("NOUGHT");   // 从字符串还原枚举常量
System.out.println(fromString == Side.NOUGHT);   // true
```

---

## 🔍 3. 核心 API 与语法字典

| 方法/类/语法/概念 | 所在包/位置 | 作用说明 |
|---|---|---|
| `abstract class ClassName` | Java 语法 | 声明抽象类；不可实例化；可含抽象方法和普通方法 |
| `abstract ReturnType methodName()` | Java 语法 | 声明抽象方法；无方法体；子类**必须**全部实现 |
| `void accept(Visitor v)` | Element 接口 | Visitor 模式的门——被访问对象通过此方法接受 visitor |
| `v.visit(this)` | ConcreteElement 内部 | 双重分派的第2次分派触发点；`this` 的静态类型确定重载选择 |
| `void visit(ConcreteElement e)` | Visitor 接口 | 为每种具体 Element 类型声明的操作入口 |
| `element.accept(visitor)` | Client 代码 | 触发完整的 Visitor 遍历；第1次分派在此发生 |
| `fork.l.accept(this)` | ConcreteVisitor.visit(Fork) 内 | 递归遍历子结构的标准写法；遍历逻辑在 Visitor 侧 |
| `Type... paramName` | Java 语法（Varargs） | 可变参数声明；参数以数组形式传入方法体；必须是最后一个参数 |
| `params.length` | Varargs 方法体内 | 获取传入的可变参数数量（可为0）|
| `enum EnumName { A, B; }` | Java 语法 | 声明枚举类；A、B 是该类型的唯一实例（常量） |
| `EnumName.CONSTANT` | Java 语法 | 访问枚举常量（等同于该类型的唯一实例）|
| `enumA == enumB` | Java 运算符 | 枚举常量的比较应用 `==`（单例保证，等同于 `.equals()`）|
| `Side.values()` | `java.lang.Enum` | 返回枚举类型所有常量的数组（按声明顺序）|
| `Side.valueOf(String name)` | `java.lang.Enum` | 根据名称字符串返回对应枚举常量；名称不匹配抛 `IllegalArgumentException` |
| `enum.name()` | `java.lang.Enum` | 返回枚举常量的声明名称字符串（如 `"NOUGHT"`）|
| `enum.ordinal()` | `java.lang.Enum` | 返回枚举常量的声明顺序下标（从0开始），不推荐在业务逻辑中使用 |
| `Integer.MIN_VALUE` | `java.lang.Integer` | int 类型的最小值（-2^31），用于初始化"最大值"变量 |
| `List.of(...)` | `java.util.List` (Java 9+) | 创建不可变列表；可变参数接受任意数量元素 |

---

## ⚠️ 4. 魔鬼细节与避坑指南

- **细节 1：`accept()` 方法体内只做 `v.visit(this)` 一行——绝不递归**
  `Fork.accept(Visitor v)` 只调用 `v.visit(this)` 就结束了，**不递归**访问子树。这是初学者最常见的误解。递归的责任在 `SumVisitor.visit(Fork fork)` 中（通过 `fork.l.accept(this)` 和 `fork.r.accept(this)`）。这种设计使得"遍历策略"完全由 Visitor 控制：可以做深度优先、广度优先、只访问左子树等，而无需修改 Tree 类。

- **细节 2：`v.visit(this)` 的类型静态性是整个模式的关键**
  在 `Leaf.accept()` 方法体内，`this` 的静态类型就是 `Leaf`。即使通过 `Tree` 类型的引用调用 `accept()`，进入 `Leaf.accept()` 方法后，编译器在编译该方法时已经确定 `this` 是 `Leaf`，因此 `v.visit(this)` 会选择 `visit(Leaf)` 重载——这是编译期确定的重载选择，是 Visitor 模式能工作的根本原因。

- **细节 3：新增 ConcreteElement 类型时，必须修改所有 Visitor**
  Visitor 模式对"新增操作"友好（只需加新 Visitor 子类），但对"新增元素类型"不友好——若在 Tree 层次中新增 `DoubleLeaf` 类，所有现有的 Visitor 子类都必须新增 `visit(DoubleLeaf)` 方法，并在 `Visitor` 抽象类中声明。这是 Visitor 模式的固有权衡，适用于"元素类型稳定、操作频繁变化"的场景。

- **细节 4：枚举常量用 `==` 比较，不要用 `.equals()`**
  由于枚举常量是单例（`Side.NOUGHT` 在 JVM 中只存在一个实例），`==` 是正确且推荐的比较方式。`.equals()` 也能工作（`Enum.equals()` 底层就是 `==`），但 `==` 更直接且对空指针安全（`null == Side.NOUGHT` 返回 false，而 `null.equals(...)` 抛 NPE）。

- **细节 5：可变参数 `...` 必须是最后一个参数，且每个方法只能有一个**
  `void method(String... a, int b)` → 编译错误。`void method(String... a, int... b)` → 编译错误。正确：`void method(int b, String... a)`——固定参数在前，可变参数在后。

- **细节 6：可变参数方法与数组参数方法的歧义**
  `void method(String[] arr)` 和 `void method(String... arr)` 在**方法体内**完全等价（参数都是 `String[]`）。区别在于调用方：前者调用时必须传数组；后者调用时既可以传数组也可以传多个独立字符串。两个方法不能同时存在（签名相同，编译报错）。

- **细节 7：枚举构造器隐式 `private`，不允许 `public` 或 `protected`**
  枚举常量只能在枚举类型内部声明，不允许外部 `new Side("O")`。构造器写 `public` 会导致编译错误。

- **细节 8：不要在枚举的 `ordinal()` 上建立业务逻辑**
  `ordinal()` 返回的是声明顺序下标（`NOUGHT=0`, `CROSS=1`），如果将来调整常量声明顺序，`ordinal()` 值会变化，导致依赖它的代码静默出错。应使用自定义字段（如 `symbol`）存储枚举的业务含义。

- **细节 9：Visitor 的结果通常存储在 Visitor 对象的字段中，而不是方法返回值**
  讲义中 `SumVisitor.total` 是 `int` 字段，遍历结束后从外部读取。若需要 `visit()` 方法有返回值（如泛型 `Visitor<T>`），需要将 `Visitor` 改为泛型接口。Java 标准库的 `javax.lang.model` 等使用了返回值版本的 Visitor，但需要额外的 `Void` 或泛型处理。

- **细节 10：Visitor 模式打破了封装——权衡清楚再用**
  Visitor 要读取 ConcreteElement 的内部数据（如 `leaf.value`、`fork.l`、`fork.r`），这些字段在实例中是包访问或公开的。如果数据结构需要严格封装（字段完全 `private` 无访问器），Visitor 模式无法工作。这是使用前需评估的设计约束。
