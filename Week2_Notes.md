# Week 2: Key Object-Oriented Language Constructs (COMSM0086)

> 主讲：Dr Simon Lock & Dr Sion Hannuna | 课程代号：COMSM0086

---

## 🎯 1. 核心理论深挖 (Lecture & Slides 深度解析)

---

### 1.1 类（Class）的本质

**Class 的定义**：Class 是 Java 源代码的一个"模块"（module of source code）。在入门阶段可将其理解为 C 语言中 `struct` 的"高级版"——它不仅能存储数据，还能定义行为。

**Class 与文件的关系**：
- 强烈建议（且通常强制）Class 名称与文件名保持 1-1 映射。
- 例：`Counter` 类必须保存在 `Counter.java` 文件中。
- 这是 Java 编译器在 `public` 类上强制执行的规则。

**Class 的两层含义**（编译期 vs 运行期）：
- **编译期**：Class 是你编写的源代码，是一个"模板"或"蓝图"，描述某种类型的 Object 应该长什么样。
- **运行期**：程序运行时，依据 Class 创建出一个个具体存活的 Object（实例）。

**命名约定**：Class 名首字母大写，使用驼峰命名（UpperCamelCase）。例：`String`、`RallyCar`、`FlyingRobot`、`WarmBloodedAnimal`。

```java
// 最简单的 Class 骨架
class Counter {
    // 代码写在这里
}
```

---

### 1.2 对象与实例（Objects and Instances）

**Object 的定义**：Object 是 Class 在运行期的一个具体存活实体。一个 Class 可以产生多个 Object，每个 Object 拥有自己独立的数据。

**"实例化"（Instantiation）**：从 Class 创建出 Object 的过程称为"实例化"。Object 也被称为 Class 的"实例"（instance）。

- Classes = 你写的源代码（编译期存在）
- Objects = 程序运行时在内存中活着的动态实体（运行期存在）

**命名约定**：Object/实例变量名首字母小写，使用驼峰命名（lowerCamelCase）。例：`colour`、`carCounter`、`termTimeAddress`、`fluffyBunny`。

---

### 1.3 Java 类型系统（Java Types）

Java 的类型分两大阵营，理解二者的区别是基础：

| 类型 | 示例 | 特点 |
|------|------|------|
| **Primitive（原始类型）** | `int`, `char`, `boolean`, `float`, `double`, `long`, `short`, `byte` | 纯粹的简单数据，和 C 语言中一样，全部小写 |
| **Class 类型（引用类型）** | `String`, `Counter`, `Triangle`, 任何你定义的类 | 既有数据（属性）又有行为（方法），首字母大写 |

**关键结论**：Java 中绝大多数数据类型都是 Class。只有少数 Primitive 类型是例外。**Everything else in Java is a Class!**

**数组（Array）**：Java 也有数组（和 C 一样），数组可以存储 Primitives，也可以存储 Class 类型。数组是"同质的"（homogenous）：所有元素必须是同一类型（粗略如此，多态时会有例外）。

---

### 1.4 属性（Attributes / Fields）

**定义**：Class 的数据字段称为"Attributes"（属性），也叫"Fields"（字段）或"Instance Variables"（实例变量）。

**作用域特性**：
- 属性对整个 Class 内部都是可见的（class-global）。
- **但绝不是整个程序的全局变量**——这正是"封装"（Encapsulation）的核心思想体现。

```java
class Counter {
    int count = 0;   // 这是一个 Attribute（属性）
}
```

每个 `Counter` 对象创建后，都会拥有自己独立的 `count` 变量，互不干扰。

---

### 1.5 方法（Methods）与函数（Functions）的区别

**方法的定义**：Methods 是"附着（attached）在某个特定 Class/Object 上的函数"。

**与 C 函数的本质区别**：
- **C 语言**中，函数在命名空间中"自由漂浮"（floating around），调用时直接写函数名：`printf("Hello");`
- **Java 中**，方法必须被调用在一个具体的 Object **上**：`out.print("Hello");`、`file.print("Hello");`、`serial.print("Hello");`

同样是"打印"这个动作，调用在不同 Object 上，结果完全不同——打印到控制台、打印到文件、打印到串口。这就是方法相比函数最根本的不同。

**命名约定**：方法名首字母小写，驼峰命名（lowerCamelCase）。例：`draw`、`incrementCounter`、`getAddress`。注意：**Java 不使用下划线**（这不是 Python）。

```java
class Counter {
    int count = 0;

    void increment() {    // 这是一个方法（Method）
        count++;
    }
}

// 调用方式：必须在某个具体的 Object 上调用
Counter carCounter = new Counter();
carCounter.increment();   // 调用 carCounter 这个对象上的 increment 方法
```

---

### 1.6 构造方法（Constructor Methods）

**定义**：Constructor 是用于**创建和初始化 Class 的实例（Object）**的特殊方法。

**三大特征**（必须牢记）：
1. **方法名与 Class 名完全相同**（包括大小写）。
2. **没有返回类型**（连 `void` 都不写）。
3. 通常声明为 `public`，使其可以从任何地方调用。

```java
class Counter {
    int count;

    public Counter() {    // 无参构造方法：默认 count 从 0 开始
        count = 0;
    }
}

// 实例化：使用 new 关键字触发构造方法
Counter myCounter = new Counter();
```

---

### 1.7 方法重载（Overloading）

**定义**：在同一个 Class 中，提供多个**同名但参数不同**的方法，称为"重载"（Overloading）。

**为什么需要重载**：有时我们希望用默认方式创建对象，有时又希望传入初始值。Java 允许定义多个构造器来满足不同的初始化需求。

```java
class Counter {
    int count;

    // 重载版本 1：无参，从 0 开始
    public Counter() {
        count = 0;
    }

    // 重载版本 2：有参，从指定值开始
    public Counter(int startValue) {
        count = startValue;
    }
}

Counter myCounter  = new Counter();      // count = 0
Counter carCounter = new Counter(10);    // count = 10
```

**关键**：重载不仅限于构造方法，普通方法也可以重载（同名、不同参数列表）。

---

### 1.8 String 类——一个完整的 Class 示例

`String` 是 Java 标准库中最常用的 Class，完美诠释了 Class 的设计理念。

**内部结构**（Abstraction & Encapsulation 的体现）：
- 内部有某种字符数组用于存储字符序列（你不需要关心具体实现）。
- 对外暴露一组操作文本的方法。

**常用方法**：
- `length()` — 返回字符串的字符数量
- `charAt(int index)` — 返回指定位置的字符
- `contains(CharSequence s)` — 判断是否包含某个子序列
- `toLowerCase()` — 转换为全小写版本
- `substring(int begin, int end)` — 截取 `[begin, end)` 范围的子字符串（含 begin，不含 end）

**创建 String 对象的两种方式**：

```java
// 标准方式（显式调用构造方法）
String firstUnit  = new String("COMSM0103");
String secondUnit = new String("COMSM0204");

// 简写方式（仅 String 类享有此特权，因为太常用了）
String thirdUnit = "COMSM0305";
```

**方法调用示例**：

```java
String unitCode = new String("COMSM0103");
String unitName = "OOP with Java";

// 对 unitCode 调用 substring，与 unitName 无关
// "COMSM0103" 的索引：C=0, O=1, M=2, S=3, M=4, 0=5, 1=6, 0=7, 3=8
// substring(5, 7) → 取索引 5 和 6 的字符 → "01"
System.out.println(unitCode.substring(5, 7));  // 输出: 01
```

**核心要点**：每个 Object 的方法只操作**自己**的数据。`unitCode.length()` 告诉你的是 `unitCode` 的长度，而不是 `unitName` 的长度。这就是封装的意义。

---

### 1.9 继承（Inheritance）

**定义**：继承允许我们**重用并扩展**已有的代码。通过 `extends` 关键字，子类（child class / subclass）获得父类（parent class / superclass）的所有属性和方法，同时可以添加自己的新内容。

**为什么需要继承**：想象 `String` 类只能存纯文本，但我们想要带样式（粗体、斜体、下划线）的字符串。与其重头写一个新类，不如在 `String` 基础上"扩展"。

```java
// StyledString 继承自 String，获得 String 的全部方法，再额外添加样式方法
class StyledString extends String {

    void setUnderlined(boolean underline) {
        // 下划线样式的实现代码
    }

    void setItalics(boolean italic) {
        // 斜体样式的实现代码
    }
}
```

**继承的收益**：只写了 `setUnderlined` 和 `setItalics` 两个新方法，但 `StyledString` 自动"免费"获得了 `String` 的全部方法：`length()`、`charAt()`、`contains()`、`toLowerCase()`、`substring()`……**All for free!**

**使用示例**：

```java
public static void main(String args[]) {
    StyledString message = new StyledString("Hello");
    message.setUnderlined(true);   // StyledString 自己的新方法
    message.setItalics(true);      // StyledString 自己的新方法
    System.out.println(message);   // 继承自 String 的输出能力（调用 toString）
}
```

**关键术语**：
- **超类（Superclass）/ 父类（Parent class）**：被继承的类，如 `String`。
- **子类（Subclass）/ 孩子类（Child class）**：继承的类，如 `StyledString`。
- Java 中只支持**单继承**（一个子类只能有一个直接父类）。

---

### 1.10 方法覆盖（Overriding）

**定义**：子类中定义一个与父类**方法名和参数列表完全相同**的方法，用新版本**替换**父类的版本，称为"覆盖"（Overriding）。

> "Method in child class overrides the method of parent"

**与重载（Overloading）的区别（极易混淆！）**：

| 对比项 | Overloading（重载） | Overriding（覆盖/重写） |
|--------|---------------------|------------------------|
| 发生位置 | 同一个 Class 内 | 父类与子类之间 |
| 方法名 | 相同 | 相同 |
| 参数列表 | **不同** | **完全相同** |
| 返回类型 | 可以不同 | 必须兼容 |
| 目的 | 提供多种调用方式 | 在子类中改变父类行为 |

**`super` 关键字**：在覆盖的方法中，可以用 `super.方法名()` 调用父类的原始实现，然后在其基础上叠加子类的新逻辑（称为"方法链式调用" Method Chaining）：

```java
// StyledString 中覆盖 toString() 方法
public String toString() {
    // 先调用父类 String 的 toString() 获得原始文本
    String text = super.toString();

    // 然后在子类中叠加样式（ANSI 转义码，此课程不要求掌握）
    if (isUnderlined) text = "\033[4m" + text + "\033[0m";
    if (isItalics)    text = "\033[3m" + text + "\033[0m";

    return text;
}
```

---

### 1.11 多态（Polymorphism）

**定义**：Polymorphism（多态）意为"多种形态"。它允许我们编写一个通用方法，该方法可以操作某个类**及其所有子类**的对象，而无需为每种子类单独写一个方法。

**问题场景**：如果你有一个拼写检查方法，你不知道传进来的 String 是普通 `String`、`StyledString` 还是 `ColourString`——难道要写三个方法？

**解决方案**：不需要！只需写一个以父类为参数类型的通用方法：

```java
// 这个方法可以接受 String 及其所有子类的对象
public String correctSpelling(String text) {
    // 拼写检查逻辑...
}
```

然后可以传入 `String`、`StyledString`、`ColourString` 中的任何一种——它们都是 `String` 的子类，都符合"is-a String"的关系。

**类继承层级示例（Shape 层级）**：

```
Shape
├── TwoDimensionalShape
│   ├── Circle
│   ├── Square
│   └── Triangle
└── ThreeDimensionalShape
    ├── Sphere
    ├── Cube
    └── Tetrahedron
```

如果你写 `public void render(TwoDimensionalShape shape)`，这个方法就能渲染 `Circle`、`Square` 和 `Triangle`——而无需为每种形状单独写渲染方法。

---

### 1.12 封装（Encapsulation）

**定义**：封装在"抽象"的基础上更进一步——内部实现不仅"不需要理解"，而且**根本无法从外部访问或修改**。内部细节被锁在对象的"黑盒子"里。

**抽象 vs 封装的层次关系**：
- **抽象（Abstraction）**：只关注对象"能做什么"（purpose），不关心"怎么做到的"（implementation）。比如开车只需知道"油门加速、刹车减速"，不用懂发动机原理。
- **封装（Encapsulation）**：不仅不需要了解内部，而且内部被密封保护——**无法被外界看到、访问或修改**。

**封装的好处**：
1. **健壮性（Robustness）**：没有人能意外（或恶意）干扰对象的内部工作。
2. **可维护性（Maintainability）**：只要接口（方法签名）不变，对象内部实现可以随时升级替换，而不影响任何调用它的代码。
3. **团队协作（Team Development）**：团队成员可以并行开发不同对象，互不依赖。

**危险的直接访问（反面示例）**：

```java
// ❌ 如果 Java 像 C 一样允许直接访问字段，这样写非常危险！
myString.isUnderlined = true;
myString.isItalics     = true;
// 问题：我们不知道对象内部如何使用这些字段，直接修改可能破坏对象的内部一致性
```

**DVD 收藏类比**：想象你有一个 DVD 收藏室，朋友可以通过"前台"借出 DVD（你记录下是谁借了哪张盘）。但如果允许任何人随意走进去自己拿，就会乱套——你完全不知道哪张盘在哪里了。封装就是那道门和那个"前台"。

---

### 1.13 访问修饰符（Access Modifiers）

Java 提供三种访问级别关键字来精确控制谁能访问什么：

| 修饰符 | 对属性的意义 | 对方法的意义 |
|--------|-------------|-------------|
| `public` | 任何地方都能访问（通常是坏实践！) | 任何地方都能调用 |
| `private` | 只有定义它的 Class 内部可访问 | 只有定义它的 Class 内部可调用 |
| `protected` | 该 Class 及其任何子类可访问（也包括同一 package 的类） | 该 Class 及其任何子类可调用 |
| （无修饰符） | "半保护"（package-private），现阶段不要深入 | 同左 |

**实践建议（来自讲义）**：现阶段只用 `public` 或 `private`，别去碰无修饰符的情况。
- **属性**：通常应为 `private`（阻止外部直接修改）。
- **构造方法和对外接口方法**：通常应为 `public`。
- **内部辅助方法**：应为 `private`。

---

### 1.14 访问器与修改器方法（Getters & Setters）

**动机**：当属性被声明为 `private` 后，外部代码无法直接读写它。但有时外部确实需要访问内部数据，怎么办？答案是提供受控的"窗口"——Getter 和 Setter 方法。

**Getter（访问器 / Accessor）**：允许外部**读取**私有属性值。
**Setter（修改器 / Mutator）**：允许外部**修改**私有属性值，但可以在内部加入验证逻辑保证数据合法性。

**Polygon 类示例（来自大学讲义）**：

```java
class Polygon {
    Position[] points;   // 顶点坐标数组
    int noSides;         // 边数

    // 构造方法：初始化时同时设置两个相关字段
    Polygon(Position[] points) {
        this.points = points;          // this 指向当前对象自身
        noSides = points.length;       // 维护不变量：边数 = 顶点数
    }

    // Getter：只是把内部属性传递出去（Getter 绝对不应有副作用！）
    Position[] getPoints() {
        return points;
    }

    // Setter：修改 points 的同时，必须同步更新 noSides，维护内部一致性
    void setPoints(Position[] points) {
        this.points = points;
        noSides = points.length;       // 关键！确保不变量成立
    }
}
```

**关键设计原则（来自讲义）**：
- Setter 的价值在于**维护不变量（invariants）**。在此例中，不变量是 `points.length == noSides`。如果允许外部直接写 `polygon.noSides = 5`，就会破坏这个不变量。
- 不是每个私有属性都需要 Setter。**在决定暴露 Setter 之前，先想清楚这个修改权限是否真的必要。**
- `noSides` 就是一个不该被外部直接设置的例子（它应由 `points` 数组自动推导出来）。

**Getter 命名约定**：
- 返回非 boolean 值：`getXxx()`，例：`getPoints()`、`getColour()`
- 返回 boolean 值：`getXxx()` 或 `isXxx()`，例：`getUnderlined()` 或 `isUnderlined()`

---

### 1.15 枚举类型（Enumerated Types / Enums）

**定义**：Enum 是一种特殊的类，用于声明一组**预定义的有名常量值**。

**Java Enum 比 C Enum 强大得多**：Java 的 enum 是真正的类，可以声明字段和方法。

**基础用法**：

```java
// 声明一个简单的 enum
public enum FoodGroup {
    CANDY, CANDYCANES, CANDYCORNS, SYRUP;
}
```

**在 Class 中使用 Enum**：

```java
public class PoisonDetector {
    private final FoodGroup edible;

    private PoisonDetector(Food food) {
        if (food.isSweet()) {
            if (food.isPeppermint() && food.isStripey()) {
                edible = FoodGroup.CANDYCANES;
            } else if (food.isLiquid()) {
                edible = FoodGroup.SYRUP;
            } else if (food.looksLikeCorn()) {
                edible = FoodGroup.CANDYCORNS;
            } else {
                edible = FoodGroup.CANDY;
            }
        } else {
            edible = FoodGroup.DONOTEAT;   // ✅ 正确做法：用枚举值表示"无效/错误"状态
            // ❌ 错误做法：edible = NULL;  // 永远不要用 null 作为枚举字段的默认值！
        }
    }

    public FoodGroup canIEatIt() {
        return edible;
    }
}
```

**黄金法则：永远不要给 Enum 字段赋 `null`！**
正确做法是在 Enum 中添加一个默认/错误值（如 `DONOTEAT`、`UNKNOWN`、`NONE`），用它代替 `null`。这样可以避免后续的 `NullPointerException`。

---

## 💻 2. 核心代码剖析 (Workbook 实践复盘)

---

### 实践任务 1：Triangle 类 — 构造方法 + 属性 + 方法

**目标**：在 `Shapes` 项目中创建 `Triangle` 类，含三条边的属性、构造方法、求最长边方法以及 `toString` 方法。

**核心代码实现**：

```java
class Triangle {
    // ① 属性（Attributes）：存储三条边的长度，private 保证封装性
    private int sideA;
    private int sideB;
    private int sideC;

    // ② 构造方法（Constructor）：参数名与属性名相同时，用 this 区分
    public Triangle(int sideA, int sideB, int sideC) {
        this.sideA = sideA;
        this.sideB = sideB;
        this.sideC = sideC;
    }

    // ③ getLongestSide 方法：返回三边中最长的那条
    public int getLongestSide() {
        int longest = sideA;              // 先假设 sideA 最长
        if (sideB > longest) longest = sideB;
        if (sideC > longest) longest = sideC;
        return longest;
    }

    // ④ toString 方法：覆盖父类的 toString，返回可读的描述字符串
    public String toString() {
        return "This is a Triangle with sides of length " + sideA + ", " + sideB + ", " + sideC;
    }
}
```

**main 方法中的调用**：

```java
Triangle testTriangle = new Triangle(5, 7, 9);
int longestSide = testTriangle.getLongestSide();
System.out.println("The longest side of the triangle is " + longestSide);
// 输出: The longest side of the triangle is 9

// String 拼接：Java 用 + 运算符连接字符串，甚至可以连接不同类型（如 String + int）
System.out.println("Info: " + testTriangle);
// 当把 Object 传给 println 时，Java 自动调用它的 toString() 方法
```

**关键点拆解**：
- `this.sideA = sideA` — 当构造方法参数名与属性名相同时，`this.sideA` 指对象自身的属性，而裸的 `sideA` 指方法参数。`this` 是指向当前对象自身的引用。
- `toString()` 的返回类型是 `String`，并用 `+` 实现字符串拼接。Java 的 `+` 会自动将 `int` 等 Primitive 类型转换为 `String` 进行拼接。

---

### 实践任务 2：继承 — Triangle 加入 Shape 层级

**目标**：使用 `extends` 关键字将 `Triangle` 纳入 `TwoDimensionalShape` 的继承体系，并通过多态演示"用父类型变量持有子类对象"。

**核心代码实现**：

```java
// TwoDimensionalShape 是父类（由模板项目提供）
// Triangle 通过 extends 关键字继承它
class Triangle extends TwoDimensionalShape {
    private int sideA;
    private int sideB;
    private int sideC;

    public Triangle(int sideA, int sideB, int sideC) {
        this.sideA = sideA;
        this.sideB = sideB;
        this.sideC = sideC;
    }

    public int getLongestSide() { /* ... */ }

    @Override  // 好习惯：加上 @Override 注解，让编译器帮你确认这真的是覆盖
    public String toString() {
        return "This is a Triangle with sides of length " + sideA + ", " + sideB + ", " + sideC;
    }
}
```

**多态演示**：

```java
// 多态：用父类型变量 TwoDimensionalShape 持有不同子类对象
TwoDimensionalShape shape;

shape = new Circle(5);
System.out.println(shape);    // 调用 Circle 的 toString()

shape = new Rectangle(4, 6);
System.out.println(shape);    // 调用 Rectangle 的 toString()

shape = new Triangle(3, 4, 5);
System.out.println(shape);    // 调用 Triangle 的 toString()
// → "This is a Triangle with sides of length 3, 4, 5"
```

**关键点拆解**：
- 变量 `shape` 的**声明类型**是 `TwoDimensionalShape`，但实际持有的对象可以是任何子类。
- 调用 `println(shape)` 时，Java 会调用**实际对象**（`Triangle`、`Circle` 等）的 `toString()`，而不是父类的版本。这就是**运行时多态**（Runtime Polymorphism）。

---

### 实践任务 3：封装 + Getter/Setter — 为形状添加颜色

**目标**：在 `TwoDimensionalShape` 父类中添加 `colour` 私有属性，通过 Getter/Setter 方法控制访问，并在 `Triangle.toString()` 中包含颜色信息。

**核心代码实现**：

```java
// Colour 枚举（由模板项目提供）
// 使用方式：
Colour firstColour  = Colour.RED;
Colour secondColour = Colour.YELLOW;
Colour thirdColour  = Colour.WHITE;

// TwoDimensionalShape 添加 colour 属性与 Getter/Setter
class TwoDimensionalShape {
    private Colour colour;   // ✅ private：外部不能直接修改，必须通过方法

    // Setter（Mutator）
    public void setColour(Colour colour) {
        this.colour = colour;
    }

    // Getter（Accessor）
    public Colour getColour() {
        return colour;
    }

    // 父类的 toString 可以包含颜色，子类用 super.toString() 调用
    public String toString() {
        return "Colour: " + colour;
    }
}

// Triangle 的 toString 利用继承链包含颜色（Method Chaining）
class Triangle extends TwoDimensionalShape {
    private int sideA, sideB, sideC;

    // ...（构造方法同前）

    @Override
    public String toString() {
        // 利用 super.toString() 调用父类的颜色信息，再拼接自己的边长信息
        return "This is a " + getColour() + " Triangle with sides of length "
               + sideA + ", " + sideB + ", " + sideC;
        // 例：This is a BLUE Triangle with sides of length 4, 5, 7
    }
}
```

**在 main 中使用**：

```java
Triangle t = new Triangle(4, 5, 7);
t.setColour(Colour.BLUE);
System.out.println(t);
// 输出: This is a BLUE Triangle with sides of length 4, 5, 7
```

**关键点拆解**：
- 在 `toString()` 中调用 `getColour()` 而不是直接访问 `colour`，因为 `colour` 是父类的 `private` 字段，子类也无权直接访问（只有 `protected` 或 `public` 才可以）。
- 最优设计：将颜色信息放在**父类** `TwoDimensionalShape` 的 `toString()` 里，子类通过 `super.toString()` 复用，避免在每个子类中重复写颜色逻辑。

---

### 实践任务 4：枚举类型 — TriangleVariant 自动分类

**目标**：在 `Triangle` 构造方法中，根据三边长度自动推断三角形类型，使用 `TriangleVariant` 枚举存储结果。

**核心代码实现**：

```java
// TriangleVariant 枚举（由模板项目提供）
public enum TriangleVariant {
    EQUILATERAL,    // 等边三角形：三边相等
    ISOSCELES,      // 等腰三角形：有且仅有两边相等
    SCALENE,        // 不等边三角形：三边互不相等
    RIGHT,          // 直角三角形：满足勾股定理
    OBTUSE,         // 钝角三角形
    ILLEGAL         // 非法三角形：不满足三角形不等式
    // 不要用 null 表示未知状态，应添加此类默认值！
}

class Triangle extends TwoDimensionalShape {
    private int sideA, sideB, sideC;
    private TriangleVariant variant;    // 存储三角形类型的私有属性

    public Triangle(int sideA, int sideB, int sideC) {
        this.sideA = sideA;
        this.sideB = sideB;
        this.sideC = sideC;
        this.variant = determineVariant();  // 构造时自动推断类型
    }

    private TriangleVariant determineVariant() {
        // ① 首先检查是否是非法三角形（最优先！任两边之和 > 第三边）
        if (sideA + sideB <= sideC ||
            sideA + sideC <= sideB ||
            sideB + sideC <= sideA) {
            return TriangleVariant.ILLEGAL;
        }

        // ② 检查等边（三边完全相等）
        if (sideA == sideB && sideB == sideC) {
            return TriangleVariant.EQUILATERAL;
        }

        // ③ 检查等腰（有且仅有两边相等）
        if (sideA == sideB || sideB == sideC || sideA == sideC) {
            return TriangleVariant.ISOSCELES;
        }

        // ④ 检查直角（勾股定理，需要找出最长边）
        int[] sides = {sideA, sideB, sideC};
        // 排序找出最大边（最简单方式）
        int max = getLongestSide();
        int sumOfSquares = sideA * sideA + sideB * sideB + sideC * sideC;
        // a² + b² + c² = 2 * max² 等价于非最长两边平方和 = 最长边平方
        // 更直接的判断：
        if (max == sideA && sideB * sideB + sideC * sideC == sideA * sideA) return TriangleVariant.RIGHT;
        if (max == sideB && sideA * sideA + sideC * sideC == sideB * sideB) return TriangleVariant.RIGHT;
        if (max == sideC && sideA * sideA + sideB * sideB == sideC * sideC) return TriangleVariant.RIGHT;

        // ⑤ 最后兜底：不等边三角形
        return TriangleVariant.SCALENE;
    }

    // Getter：让外部能查询三角形类型
    public TriangleVariant getVariant() {
        return variant;
    }
}
```

**检测顺序极其重要**（先特殊后一般）：
1. `ILLEGAL`（先排除非法，否则后续逻辑会误判）
2. `EQUILATERAL`（等边是等腰的特例，要先检测，否则等边会被错判为等腰）
3. `ISOSCELES`
4. `RIGHT`
5. `SCALENE`（兜底）

---

### 实践任务 5：JUnit 自动化测试 + Maven 命令行测试

**目标**：使用 JUnit 测试框架对 `Triangle` 的各种边界情况进行自动化验证；掌握 Maven 命令行运行测试。

**JUnit 测试文件放置路径**：`src/test/java/edu/uob/TriangleTests.java`

**测试运行方式**：
```bash
# Linux / macOS
./mvnw clean test

# Windows
mvnw clean test
```

**Maven 成功输出示例**：
```
[INFO] Tests run: 9, Failures: 0, Errors: 0, Skipped: 0
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
```

**Maven 失败输出示例**：
```
[ERROR] Tests run: ?, Failures: ?, Errors: ?, Skipped: ?
[INFO] ------------------------------------------------------------------------
[INFO] BUILD FAILURE
```

**关键点拆解**：
- IntelliJ 中可点击测试方法名左侧的绿色"▶"按钮单独运行某条测试。
- 测试通过时几乎没有文字输出（只有绿色对钩）；测试失败时才会详细报告哪里出错。
- `clean` 阶段会删除上次编译产物，`test` 阶段编译并运行所有测试。

---

## 🔍 3. 核心 API 与语法字典

| 关键字 / 语法 / 方法 | 说明与使用条件 |
|----------------------|----------------|
| `class ClassName { }` | 声明一个新的类，类名首字母大写 |
| `extends ParentClass` | 声明继承关系，子类获得父类全部 `public`/`protected` 成员 |
| `new ClassName(args)` | 实例化对象，触发对应的构造方法 |
| `this` | 在方法/构造方法内部，指向当前对象自身。常用于区分同名的参数和属性 |
| `super.method()` | 在子类中调用父类的同名方法（常用于 Override 中"链式"保留父类逻辑） |
| `public` | 访问修饰符：任何地方均可访问 |
| `private` | 访问修饰符：只有本 Class 内部可访问。属性默认应为 private |
| `protected` | 访问修饰符：本 Class 及其子类（和同 package 类）可访问 |
| `@Override` | 注解：标注某方法是在覆盖父类方法，编译器会验证，建议养成习惯 |
| `enum EnumName { A, B, C }` | 声明枚举类型，其中 A/B/C 是枚举常量 |
| `EnumName.VALUE` | 访问枚举常量的方式，如 `Colour.RED`、`FoodGroup.CANDY` |
| `void` | 方法返回类型声明：表示方法不返回任何值 |
| `str.length()` | `String` 方法：返回字符串字符数（`int`） |
| `str.charAt(int i)` | `String` 方法：返回索引 `i` 处的字符（`char`，索引从 0 开始） |
| `str.contains(CharSequence s)` | `String` 方法：判断是否包含子序列，返回 `boolean` |
| `str.toLowerCase()` | `String` 方法：返回全小写版本（**原字符串不变**，返回新 String） |
| `str.substring(int begin, int end)` | `String` 方法：截取 `[begin, end)` 子串（含 begin，不含 end） |
| `str1 + str2` | 字符串拼接运算符。可与任意类型拼接，Java 自动调用另一方的 `toString()` |
| `System.out.println(obj)` | 打印对象时，Java 自动调用 `obj.toString()` 获取可打印字符串 |
| `mvnw clean compile` | Maven：清理并重新编译项目（Windows 省略 `./`） |
| `mvnw clean test` | Maven：清理、编译并运行所有 JUnit 测试 |
| `mvnw exec:java` | Maven：编译后运行项目的 `main` 方法 |

---

## ⚠️ 4. 魔鬼细节与避坑指南

---

**细节 1：`substring(begin, end)` 是"左闭右开"区间**
`"COMSM0103".substring(5, 7)` 提取的是索引 5 和 6 的字符（`0` 和 `1`），**不包含**索引 7。结果是 `"01"`，不是 3 个字符。初学者常误认为第二个参数是"长度"或"包含末尾"。

---

**细节 2：构造方法没有返回类型——连 `void` 都不写**
这是构造方法与普通方法最根本的语法区别。如果你写了 `void Counter() {...}`，这就不是构造方法，而是一个恰好名字叫 `Counter` 的普通 `void` 方法，永远不会被 `new` 触发。

---

**细节 3：Overloading（重载）vs Overriding（覆盖）千万别混淆**
- 重载：**同一 Class 内**，方法名相同，**参数不同**。
- 覆盖：**父子 Class 之间**，方法名相同，**参数完全相同**，子类版本替换父类版本。
考试高频混淆点，务必分清！

---

**细节 4：private 属性子类也不能直接访问**
`private` 是最严格的访问级别。即使 `Triangle extends TwoDimensionalShape`，`Triangle` 的方法也无法直接写 `this.colour`（如果 `colour` 在父类中是 `private`）。只能通过父类提供的 `getColour()` 方法访问。如果子类需要直接访问，应将属性改为 `protected`。

---

**细节 5：枚举字段永远不要赋 null**
对枚举类型的字段赋 `null` 是常见的反模式。当你后续调用 `variant.toString()` 或 `switch(variant)` 时，会抛出 `NullPointerException`。正确做法是在枚举中加入一个 `UNKNOWN`/`ILLEGAL`/`NONE` 等默认值，用它代替 `null`。

---

**细节 6：三角形判断的顺序陷阱**
等边三角形（三边相等）同时也满足等腰三角形（两边相等）的条件！如果在代码中先检测等腰，等边三角形就会被错误地归类为等腰。**必须先检测更特殊、更严格的情况（Equilateral），再检测更宽泛的情况（Isosceles）。**

---

**细节 7：非法三角形的判断必须最先检查**
如果三边 `a=1, b=2, c=100`，虽然三边都不相等（像不等边），但根本构不成三角形（`1+2 < 100`）。如果不先排除非法情况，这组值就会被错分到 `SCALENE`。**判断非法（两边之和必须大于第三边）必须是第一步。**

---

**细节 8：`+` 字符串拼接时的类型转换**
`"The answer is " + 42` 是合法的，Java 会把 `42` (int) 转为 `"42"` (String) 再拼接。但 `1 + 2 + " items"` 的结果是 `"3 items"`（先算 `1+2=3`，再转 String），而 `"items: " + 1 + 2` 的结果是 `"items: 12"`（从左到右，先拼接字符串）。**运算顺序影响结果！**

---

**细节 9：`this` 关键字消除参数与属性的歧义**
当构造方法或 Setter 的参数名与属性名相同时（如 `void setColour(Colour colour)`），方法体内裸写 `colour` 指的是参数，而 `this.colour` 指的是对象属性。不用 `this` 的话，赋值 `colour = colour` 相当于将参数赋给参数自身，属性值根本没变。

---

**细节 10：没有指定访问修饰符时的"package-private"陷阱**
如果属性或方法不加任何修饰符（`public`/`private`/`protected`），Java 默认为"package-private"（包内可见）——同一 package 的所有类都能访问。这个行为对初学者来说出乎意料，**现阶段应始终明确写 `public` 或 `private`**，不要依赖默认行为。

---

**细节 11：溢出（Overflow）问题——int 的上限**
在 Task 7 的测试中，最后一组测试涉及"溢出"。`int` 的最大值约为 21 亿（`Integer.MAX_VALUE = 2,147,483,647`）。若三角形的边长非常大（如各自接近 int 最大值），计算 `sideA * sideA` 时会发生整数溢出，导致结果变成负数，进而使判断逻辑出错。解决方案：将边长转换为 `long` 再做乘法运算：`(long)sideA * sideA`。

---

*本笔记覆盖 Week 2 全套资料（`02-Key-Language-Constructs.pdf` 主讲稿、所有 segment slides、大学讲义 Getters/Setters 深度讲解、Enums 讲解，以及 Workbook README.md 全部 8 个任务）。*
