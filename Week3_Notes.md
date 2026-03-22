# Week 3: Abstract Classes, Interfaces, Deadly Diamond, Static Elements & Arrays

## 🎯 1. 核心理论深挖 (Lecture & Slides 深度解析)

---

### 1.1 抽象类 (Abstract Classes)

**是什么**：用 `abstract` 关键字修饰的类，是"纯概念性"的类，**不允许被实例化**。它存在的意义是为子类提供一个强制实现合同，同时共享公共逻辑。

**为什么需要**：以 `Shape` 为例，"形状"这个概念本身没有具体实例，你只能拥有一个具体的圆形或三角形，而不能拥有一个纯粹的"形状"。因此，把 `Shape` 或 `TwoDimensionalShape` 声明为 `abstract` 在语义上是正确的，并且能防止意外实例化。

**核心语法规则**：
- 用 `abstract` 关键字修饰类：`abstract class AbstractRobot extends Robot { ... }`
- 抽象类**可以**包含具体方法（有实现体）和抽象方法（无实现体）
- **只要类中包含一个或多个抽象方法，该类本身就必须声明为 `abstract`**（编译器强制）
- 任何非抽象子类（concrete subclass）**必须实现父类中的所有抽象方法**，否则该子类也必须声明为 `abstract`

**抽象方法 (Abstract Methods)**：
- 用 `abstract` 修饰，有方法签名，但**没有方法体（没有 `{...}` 花括号）**
- 以分号结尾：`abstract void greet(AbstractRobot other);`
- 抽象方法在类中声明了一个"契约"，强制子类提供具体的实现

```java
// 示例：来自 AbstractRobot.java
abstract class AbstractRobot extends Robot {
    abstract void greet(AbstractRobot other);      // 无方法体，仅声明
    abstract void greet(TranslationRobot other);   // 三个重载版本均为抽象
    abstract void greet(CarrierRobot other);
}
// new AbstractRobot(...); ← 编译错误！不允许实例化抽象类
```

**设计原理**：所有形状都"有"面积和周长计算，但圆形、矩形、三角形的计算公式完全不同，因此在 `TwoDimensionalShape` 中无法写出通用的有意义实现，只能声明为 `abstract`，由子类各自实现。

---

### 1.2 多态的深层机制 — 单动态派发 (Single Dynamic Dispatch)

**核心原理**：当通过一个引用变量调用一个被覆写的方法时，JVM 在**运行时**（而非编译时）根据该引用所指向的**对象的实际类型**来决定调用哪个版本的方法。这就是"动态方法派发"（Dynamic Method Dispatch）。

**关键区分 — 静态 vs 动态**：
- **方法调用的接收者（receiver）**：动态决定——由对象的实际类型决定
- **方法调用的参数（parameters）**：静态决定——由参数在声明时的引用类型决定（即使参数是引用，也是静态处理）

```java
// 多态数组中的动态派发示例
public class Runner {
    public static void main(String[] args) {
        Mammal mDolphin = new Dolphin();  // 引用类型 Mammal，实际对象 Dolphin
        Mammal mDog     = new Dog();      // 引用类型 Mammal，实际对象 Dog
        Mammal mLion    = new Lion();     // 引用类型 Mammal，实际对象 Lion

        mDolphin.makeNoise();   // 运行时派发 → 调用 Dolphin.makeNoise()
        mDog.makeNoise();       // 运行时派发 → 调用 Dog.makeNoise()
        mLion.makeNoise();      // 运行时派发 → 调用 Lion.makeNoise()
        mLion.stateAttributes(); // 调用从 Mammal 继承的具体方法（非抽象）

        // 多态数组：一个 Mammal 数组可以存放任意子类对象
        Mammal[] mArray = new Mammal[3];
        mArray[0] = mDolphin;
        mArray[1] = mDog;
        mArray[2] = mArray[0];  // 两个槽位指向同一个 Dolphin 对象

        mArray[0].makeNoise();  // → Dolphin.makeNoise()
        mArray[1].makeNoise();  // → Dog.makeNoise()
        mArray[2].makeNoise();  // → Dolphin.makeNoise()（与 mArray[0] 相同对象）
    }
}
```

**为什么参数是"静态"的**：这是 Java 只支持"单"动态派发的含义。派发的选择只基于调用方法的那个对象（receiver），而不同时基于参数的实际类型。多重派发（基于多个参数类型）需要用 Visitor 模式等设计模式实现。

---

### 1.3 接口 (Interfaces)

**是什么**：接口是一种引用类型，存储在 `.java` 文件中，可以看作是一组**纯抽象方法**的集合。接口描述的是一个类**能做什么**（行为契约），而不是该类**是什么**（继承关系）。

**核心特性**：
1. **不能实例化**：`new Pet()` ← 编译错误；接口没有构造器
2. **隐式抽象**：接口中声明的方法即使不写 `abstract` 关键字，也是隐式 `abstract` 的
3. **多实现**：一个类可以同时实现多个接口（`implements A, B, C`）；一个接口可以继承（`extends`）多个接口
4. **除抽象方法外**，接口还可以包含：常量（`public static final` 字段）、`default` 方法（有实现体）、`static` 方法、嵌套类型；但实现只能存在于 `static` 和 `default` 方法中

```java
// 接口定义
interface Pet {
    void cuddle();     // 隐式 abstract，无实现体
    void makeNoise();  // 隐式 abstract
}

// 抽象类定义
abstract class Animal {
    abstract void makeNoise();  // 显式 abstract
}

// Dog 类：从一个类继承，同时实现一个接口
class Dog extends Animal implements Pet {
    @Override
    public void cuddle() {       // 来自 Pet 接口
        System.out.println("Smelly cuddle!");
    }

    @Override
    public void makeNoise() {    // 来自 Animal 抽象类（同时满足接口要求）
        System.out.println("Woof!");
    }
}
```

**为什么接口不存在方法名冲突（name clash）问题**：因为接口中没有方法实现，只有声明。如果两个接口都声明了同名方法，子类只需实现一次即可同时满足两者的契约，不存在"该调用哪个实现"的歧义。

**关键用途 — `instanceof` 检查**：
```java
TwoDimensionalShape shape = new Triangle(3, 4, 5);

// 检查对象是否实现了某接口（也可检查是否是某类的实例）
if (shape instanceof MultiVariantShape) {
    System.out.println("This shape has multiple variants");
} else {
    System.out.println("This shape has only one variant");
}
```

**接口 vs 抽象类 对比**：

| 特性 | 抽象类 | 接口 |
|---|---|---|
| 实例化 | 不能 | 不能 |
| 继承/实现 | 单继承（`extends`） | 多实现（`implements`） |
| 方法实现 | 可有具体方法 | 只有 `default`/`static` 方法可有实现 |
| 字段 | 可有普通实例字段 | 只有 `public static final` 常量 |
| 构造器 | 可有 | 不可有 |
| 用途 | "is-a" 关系，共享代码 | 描述行为契约 |

---

### 1.4 致命菱形问题 (Deadly Diamond of Death, DDD)

**问题描述**：假设 `Lion` 和 `Tiger` 都继承自 `Animal`（并各自覆写了 `makeNoise()`），现在创建 `Liger` 类同时继承 `Lion` 和 `Tiger`。当 `Liger` 调用 `super.makeNoise()` 时，JVM 无法确定应该调用 `Lion` 的版本还是 `Tiger` 的版本，产生**二义性（ambiguity）**。

```
        Animal (abstract makeNoise())
       /      \
    Lion        Tiger
  makeNoise()  makeNoise()
       \      /
        Liger
     super.makeNoise() ← 致命！调用谁的？
```

**Java 的解决方案**：Java **完全禁止多重继承**（`class Liger extends Lion, Tiger` ← 编译错误），一个类只能继承**一个**父类。

**替代方案 1 — has-a 关系（组合）**：Liger 可以持有一个 Lion 和一个 Tiger 的引用（组合，而非继承），来同时拥有两者的功能，但这改变了类型关系（Liger 不再 "is-a" Lion）。

**替代方案 2 — 接口**：Java 允许一个类继承一个父类的同时实现多个接口。接口没有实现体，因此不存在二义性。这是 Java 解决"将一个类与多个概念关联"需求的官方机制。

```java
// 正确做法：单继承 + 多接口实现
class Cat extends Animal implements Pet {
    @Override
    public void makeNoise() { System.out.println("Meow!"); }
    @Override
    public void cuddle()    { System.out.println("Purr..."); }
}
```

---

### 1.5 静态元素 (Static Elements / Class Elements)

**核心定义**：`static` 关键字修饰的元素属于**类本身**，而非任何具体的对象实例。类的所有实例共享同一份静态元素。

**讲师警告（重要！）**：过度使用 `static` 是在"伪装成 C 程序员"。如果你把所有方法和属性都声明为 `static`，你就完全脱离了面向对象的轨道（讲义称之为 "Staying in C-World"）。只在有充分理由时（如计数器、工具方法、工厂方法）才使用 `static`。

**静态属性 (Static Fields / Class Variables)**：
- 一个静态变量，整个类只有**一个副本**，被所有实例共享
- 典型用途：计数器（如追踪共创建了多少个 Triangle 对象）
- 访问方式：通过类名访问 `ClassName.staticField`（而不是对象名）

```java
class StyledString extends String {
    static int populationSize = 0;  // 类变量：所有实例共享，只有一份

    public StyledString(String text) {
        super(text);
        StyledString.populationSize++;  // 通过类名访问，每次创建对象时递增
    }

    public int getPopulationSize() {
        return StyledString.populationSize;
    }
}
```

**静态方法 (Static Methods / Class Methods)**：
- 属于类，可以在没有实例的情况下调用：`Math.random()`、`Integer.parseInt()`
- **限制**：静态方法**不能**访问非静态（实例）字段，也**不能**直接调用非静态方法（因为没有 `this` 指针）
- 静态方法**可以**访问静态字段和调用其他静态方法

**静态代码块 (Static Block)**：
- 语法：`static { /* 初始化代码 */ }`
- 用于初始化静态字段（因为构造器是实例方法，不能初始化静态字段）
- 在**类加载时**执行，早于 `main` 方法，此时所有静态属性被分配内存

```java
class CWorld {
    static int x;
    static int y;

    // 静态初始化块：在 main 之前执行
    static { x = 0; y = 10; }

    static int fib(int n) {  // 静态方法
        switch (n) {
            case 0: return 1;
            case 1: return 1;
            default: return fib(n - 1) + fib(n - 2);
        }
    }

    public static void main(String[] args) {
        for (int i = x; i < y; i++) {
            System.out.println(fib(i));
        }
    }
}
```

**实例变量 vs 类变量 对比**：

| | 实例变量 (Instance Variable) | 类变量 (Class Variable / Static) |
|---|---|---|
| 关键字 | 无 | `static` |
| 内存 | 每个对象一份 | 整个类只有一份 |
| 访问 | 通过对象引用 | 通过类名 |
| 生命周期 | 对象生命周期 | 程序运行期间 |
| 典型用途 | 对象状态 | 共享计数器、常量 |

---

### 1.6 Java 数组 (Arrays)

**核心认知：Java 数组本身是对象**，不是 C 中的裸内存块。数组变量是一个指向堆上数组对象的引用。

**两阶段创建**：
1. **创建数组对象**（分配 N 个引用槽位，全部初始化为 `null`）：`Robot[] robotsA = new Robot[3];`
2. **初始化各槽位**（分别创建或赋值）：`robotsA[0] = new Robot("C3PO");`

```java
public class RobotArrays {
    public static void main(String[] args) {
        // 第一步：创建一个能容纳 3 个 Robot 引用的数组
        // 此时 robotsA[0], [1], [2] 均为 null
        Robot[] robotsA = new Robot[3];

        System.out.println(robotsA[0]);  // 输出 null ← 危险！对 null 调用方法会 NullPointerException

        // 第二步：逐个初始化
        robotsA[0] = new Robot("C3PO");
        robotsA[1] = new Robot("C4PO");
        robotsA[2] = robotsA[0];  // 两个槽位指向同一对象（共享引用，非拷贝）

        // 紧凑初始化语法：声明时直接用 {...} 列出元素
        Robot[] robotsB = {
            new Robot("C5PO"),
            robotsA[0],   // 这里 robotsB[1] 和 robotsA[0] 指向同一个 C3PO 对象
            robotsA[1]
        };

        System.out.println(robotsB.length);  // 数组长度：3（注意是 .length 属性，不是方法！）

        // 增强 for 循环（for-each）
        for (Robot robot : robotsB) {        // robot 是对当前元素对象的引用，非槽位地址
            System.out.println(robot.name);
        }
    }
}
```

**for-each 循环的本质**：`for (Robot robot : robotsB)` 中，`robot` 是对数组中每个**对象**的引用，而不是对数组槽位本身的引用（数组槽位不是对象）。这意味着通过 `robot` 修改对象的字段会影响原始对象，但将 `robot` 重新赋值（`robot = new Robot(...)`）不会改变数组中的内容。

**多态数组（Polymorphic Arrays）**：父类型数组可以存放任意子类对象，结合动态派发非常强大：
```java
// 创建一个能存放 100 个 TwoDimensionalShape 的数组
TwoDimensionalShape[] shapes = new TwoDimensionalShape[100];

// 填入不同类型的形状
for (int i = 0; i < shapes.length; i++) {
    double r = Math.random();
    if (r < 0.33) shapes[i] = new Circle(5);
    else if (r < 0.66) shapes[i] = new Rectangle(3, 4);
    else shapes[i] = new Triangle(3, 4, 5);
}

// 遍历并调用方法 → 动态派发
int triangleCount = 0;
for (TwoDimensionalShape shape : shapes) {
    System.out.println(shape);  // 调用实际类型的 toString()
    if (shape instanceof Triangle) triangleCount++;
}
System.out.println("Triangles: " + triangleCount);
```

---

### 1.7 类型转换 — 向下转型 (Casting / Down-casting)

**向上转型（Upcasting）**：自动发生，子类对象赋值给父类引用，安全无风险：
```java
TwoDimensionalShape shape = new Triangle(3, 4, 5);  // 自动向上转型
```

**向下转型（Down-casting / Narrowing-cast）**：将父类引用强制转换为子类类型，需要显式语法：
```java
TwoDimensionalShape[] shapes = new TwoDimensionalShape[100];
// ...
TwoDimensionalShape firstShape = shapes[0];
Triangle firstTriangle = (Triangle) firstShape;  // 向下转型
TriangleVariant variant = firstTriangle.getVariant();
```

**风险：ClassCastException**：如果 `firstShape` 实际指向的不是 `Triangle` 对象（而是 `Circle`），运行时会抛出 `ClassCastException`。**正确做法**：先用 `instanceof` 检查再转型：
```java
if (shapes[0] instanceof Triangle) {
    Triangle t = (Triangle) shapes[0];
    System.out.println(t.getVariant());
}
```

---

## 💻 2. 核心代码剖析 (Workbook 实践复盘)

---

### 实践任务 1：为 Triangle 实现抽象方法（Task 2）

**目标**：实现 `TwoDimensionalShape` 中声明的两个抽象方法 `calculateArea()` 和 `calculatePerimeterLength()`，利用海伦公式计算三角形面积。

```java
class Triangle extends TwoDimensionalShape implements MultiVariantShape {
    private int sideA, sideB, sideC;

    public Triangle(int sideA, int sideB, int sideC) {
        this.sideA = sideA;
        this.sideB = sideB;
        this.sideC = sideC;
    }

    // 覆写抽象方法：计算周长（简单，三边相加）
    @Override
    public double calculatePerimeterLength() {
        return sideA + sideB + sideC;
    }

    // 覆写抽象方法：使用海伦公式计算面积
    // 海伦公式：S = sqrt(s*(s-a)*(s-b)*(s-c))，其中 s = (a+b+c)/2
    @Override
    public double calculateArea() {
        double s = (sideA + sideB + sideC) / 2.0;  // 半周长，注意用 2.0 保证浮点除法
        return Math.sqrt(s * (s - sideA) * (s - sideB) * (s - sideC));
    }

    // 来自上周：实现 getVariant()
    @Override
    public TriangleVariant getVariant() {
        return determineVariant();
    }
}
```

**关键点拆解**：
- `Math.sqrt()` 是 `Math` 类的静态方法（`static`），无需实例化即可调用
- 半周长计算必须用 `2.0` 而非 `2`，否则整数除法会截断小数部分
- 这两个方法必须用 `@Override` 标注，编译器会验证父类中确实有这个抽象方法

---

### 实践任务 2：实现 MultiVariantShape 接口（Task 3）

**目标**：用接口标记 Triangle 具有多个变体，并用 `instanceof` 进行接口检查。

```java
// 假设接口定义如下（由讲师提供）
interface MultiVariantShape {
    // 接口方法：隐式 abstract
    // 要求实现类提供 getVariant() 方法
    Object getVariant();
}

// Triangle 实现接口
class Triangle extends TwoDimensionalShape implements MultiVariantShape {
    // ... 之前的字段和方法 ...

    @Override
    public TriangleVariant getVariant() {
        return determineVariant();  // 上周实现的分类逻辑
    }
}

// 在 main 中测试
public class Main {
    public static void main(String[] args) {
        TwoDimensionalShape[] shapes = {
            new Circle(5),
            new Triangle(3, 4, 5),
            new Rectangle(3, 4)
        };

        for (TwoDimensionalShape shape : shapes) {
            // instanceof 检查接口实现
            if (shape instanceof MultiVariantShape) {
                MultiVariantShape mvs = (MultiVariantShape) shape;
                System.out.println(shape + " has variant: " + mvs.getVariant());
            } else {
                System.out.println(shape + " has only one variant.");
            }
        }
    }
}
```

**关键点拆解**：
- 类声明中 `extends` 必须在 `implements` 之前：`class Triangle extends TwoDimensionalShape implements MultiVariantShape`
- `instanceof` 对接口同样有效，不仅仅用于检查类关系
- 检查通过后仍需向下转型才能调用接口特有的方法

---

### 实践任务 3：随机填充多态数组并统计（Task 4）

**目标**：创建 100 个随机形状存入数组，遍历打印并统计 Triangle 数量。

```java
public static void main(String[] args) {
    // 多态数组：父类引用数组，可容纳所有子类对象
    TwoDimensionalShape[] shapes = new TwoDimensionalShape[100];

    // 随机填充
    for (int i = 0; i < shapes.length; i++) {
        double r = Math.random();  // [0.0, 1.0) 的随机 double
        if (r < 0.333) {
            shapes[i] = new Circle(5);
        } else if (r < 0.666) {
            shapes[i] = new Rectangle(3, 4);
        } else {
            shapes[i] = new Triangle(3, 4, 5);
        }
    }

    // 遍历打印 + 统计三角形（用 instanceof）
    int triangleCount = 0;
    for (TwoDimensionalShape shape : shapes) {
        System.out.println(shape);  // 动态派发调用实际类型的 toString()
        if (shape instanceof Triangle) {
            triangleCount++;
        }
    }
    System.out.println("Total Triangles: " + triangleCount);
}
```

**关键点拆解**：
- `Math.random()` 是静态方法，返回 `[0.0, 1.0)` 的随机 `double`（注意区间，不含 1.0）
- 每次打印 `shape`，实际调用的是对象真实类型（Circle/Rectangle/Triangle）的 `toString()` ← 动态派发的体现

---

### 实践任务 4：静态计数器追踪对象数量（Task 5）

**目标**：在 Triangle 类内部用静态变量记录创建了多少个三角形，实现 `getPopulation()` 方法。

```java
class Triangle extends TwoDimensionalShape implements MultiVariantShape {
    private int sideA, sideB, sideC;

    // 静态变量：所有 Triangle 实例共享，只有一份
    private static int population = 0;

    public Triangle(int sideA, int sideB, int sideC) {
        this.sideA = sideA;
        this.sideB = sideB;
        this.sideC = sideC;
        Triangle.population++;  // 每次构造时递增
    }

    // 静态方法：通过类名调用，无需实例
    public static int getPopulation() {
        return Triangle.population;
    }

    // ... 其余方法
}

// 验证两种统计方式结果一致
public class Main {
    public static void main(String[] args) {
        // 填充数组（同 Task 4）...
        // 方式1：循环统计（instanceof）
        int loopCount = 0;
        for (TwoDimensionalShape shape : shapes) {
            if (shape instanceof Triangle) loopCount++;
        }

        // 方式2：静态计数器
        int classCount = Triangle.getPopulation();

        System.out.println("Loop count:  " + loopCount);
        System.out.println("Class count: " + classCount);
        // 两者应相等（假设只在这段代码中创建过 Triangle 对象）
    }
}
```

**关键点拆解**：
- `population` 声明为 `private static`：封装（外部不能直接访问）+ 类级别（共享）
- `getPopulation()` 声明为 `public static`：类方法，可通过 `Triangle.getPopulation()` 调用，无需先 `new Triangle()`
- 静态方法内部**不能使用** `this`，因为没有特定实例与之关联

---

### 实践任务 5：向下转型与 ClassCastException（Task 6）

**目标**：理解 Java 类型转换的安全性边界。

```java
TwoDimensionalShape[] shapes = new TwoDimensionalShape[100];
// ... 随机填充 ...

// 危险做法（不检查类型直接转型）
TwoDimensionalShape firstShape = shapes[0];
Triangle firstTriangle = (Triangle) firstShape;  // 如果 shapes[0] 是 Circle，运行时抛出 ClassCastException！

// 安全做法（先检查再转型）
if (shapes[0] instanceof Triangle) {
    Triangle t = (Triangle) shapes[0];
    System.out.println("Variant: " + t.getVariant());
} else {
    System.out.println("shapes[0] is not a Triangle, it's a " + shapes[0].getClass().getSimpleName());
}
```

---

### 实践任务 6：完整 JUnit 测试（Task 2 & 3 的测试）

**目标**：为 `calculateArea()`、`calculatePerimeterLength()` 和接口实现编写 JUnit 测试。

```java
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

class TriangleTest {

    @Test
    void testPerimeterLength() {
        Triangle t = new Triangle(3, 4, 5);
        assertEquals(12.0, t.calculatePerimeterLength(), 0.001);
    }

    @Test
    void testArea_3_4_5() {
        Triangle t = new Triangle(3, 4, 5);  // 直角三角形，面积 = 3*4/2 = 6
        assertEquals(6.0, t.calculateArea(), 0.001);
    }

    @Test
    void testArea_equilateral() {
        // 边长为 4 的等边三角形，面积 = sqrt(3)/4 * 4^2 ≈ 6.928
        Triangle t = new Triangle(4, 4, 4);
        assertEquals(6.928, t.calculateArea(), 0.001);
    }

    @Test
    void testImplementsMultiVariantShape() {
        Triangle t = new Triangle(3, 4, 5);
        assertTrue(t instanceof MultiVariantShape, "Triangle should implement MultiVariantShape");
    }

    @Test
    void testCircleDoesNotImplementMultiVariantShape() {
        Circle c = new Circle(5);
        assertFalse(c instanceof MultiVariantShape, "Circle should NOT implement MultiVariantShape");
    }
}
```

---

## 🔍 3. 核心 API 与语法字典

| 关键字 / 语法 / API | 作用说明 |
|---|---|
| `abstract class Foo` | 声明抽象类，不可实例化 |
| `abstract void method();` | 声明抽象方法，无方法体，以 `;` 结尾 |
| `interface Foo` | 声明接口，所有方法隐式 `abstract` |
| `class Dog extends Animal implements Pet` | 单继承 + 多接口实现的完整语法 |
| `implements` | 类实现接口的关键字 |
| `instanceof` | 运行时检查对象是否是某类实例或实现某接口，返回 `boolean` |
| `(Triangle) shape` | 向下转型语法，显式强制类型转换 |
| `static int count;` | 声明静态（类）变量 |
| `static void method()` | 声明静态（类）方法 |
| `static { ... }` | 静态初始化块，类加载时执行 |
| `ClassName.staticField` | 通过类名访问静态字段（推荐写法） |
| `ClassName.staticMethod()` | 通过类名调用静态方法 |
| `Type[] arr = new Type[n];` | 创建长度为 n 的数组，元素初始化为 `null`（引用类型）或 0/false（基本类型） |
| `arr.length` | 数组长度属性（属性，不是方法，无括号） |
| `for (Type elem : arr)` | 增强 for 循环（for-each），按序遍历数组元素 |
| `Type[] arr = {e1, e2, e3};` | 数组紧凑初始化语法 |
| `Math.random()` | 静态方法，返回 `[0.0, 1.0)` 的随机 `double` |
| `Math.sqrt(double x)` | 静态方法，返回 x 的平方根（`double`） |
| `@Override` | 注解，声明方法覆写父类/接口方法（编译器验证） |
| `super()` | 调用父类构造器（必须是子类构造器的第一条语句） |
| `super.method()` | 调用父类被覆写的方法 |

---

## ⚠️ 4. 魔鬼细节与避坑指南

**细节 1：有抽象方法 → 类必须声明 abstract（否则编译失败）**
如果在一个类中写了 `abstract void foo();` 但忘记在类声明处加 `abstract`，编译器报错。反过来，一个 `abstract` 类不一定非得有抽象方法（但通常有），这是允许的。

**细节 2：非抽象子类必须实现所有抽象方法（否则编译失败）**
如果父类有 3 个抽象方法，子类只实现了 2 个，子类要么继续声明为 `abstract`，要么编译错误。切勿遗漏。

**细节 3：`instanceof` 对 `null` 总是返回 `false`**
`null instanceof SomeClass` 不会抛出 NullPointerException，而是安全地返回 `false`。这使得 `instanceof` 天然具备 null 安全性。

**细节 4：向下转型失败 → `ClassCastException`（运行时，非编译时）**
编译器无法检测转型是否安全（因为引用类型在编译期是父类型），错误只在运行时暴露。**准则**：永远先 `instanceof` 再转型，除非你有100%把握。

**细节 5：数组的两阶段创建 — 只 `new` 数组本身 ≠ 创建了元素**
`new Robot[3]` 只创建了一个能容纳 3 个引用的空数组，三个槽位全是 `null`。随后必须为每个槽位单独 `new`。直接访问未初始化槽位会导致 `NullPointerException`。

**细节 6：`arr.length` 是属性（field），不是方法**
`arr.length` 正确；`arr.length()` 错误，会编译失败。`String.length()` 才是方法。初学者极易混淆。

**细节 7：for-each 循环不能修改数组内容（替换元素）**
`for (Robot r : robotsA) { r = new Robot("X"); }` 这行代码只是改变了局部变量 `r` 的指向，**不会**改变数组中的引用。如需修改数组元素，必须用传统下标循环：`for (int i = 0; i < arr.length; i++) { arr[i] = ...; }`

**细节 8：静态方法不能使用 `this` 关键字**
静态方法在没有实例的情况下也能调用，因此 `this` 在其中毫无意义，使用会导致编译错误。静态方法也不能直接调用非静态方法或访问非静态字段（同理）。

**细节 9：`static` 字段应通过类名访问，而非对象引用**
`someTriangle.population++` 和 `Triangle.population++` 在功能上相同，但前者具有误导性，让人误以为是实例变量。始终用类名访问静态成员（许多代码规范工具会对前者发出警告）。

**细节 10：接口方法默认为 `public`，不能是 `private`（Java 8 之前）**
实现类在覆写接口方法时必须声明为 `public`（否则是降低可见性，编译错误）。接口中虽然省略了 `public abstract`，但实现时不可省略 `public`。

**细节 11：多重继承禁止，但接口可以 `extends` 多个接口**
`interface C extends A, B {}` 是合法的（接口继承接口可以多继承）；`class C extends A, B {}` 是非法的（类继承类只能单继承）。这是 Java 设计的不对称之处。

**细节 12：静态字段的 `private` 与 `population` 计数器**
Population 计数器应声明为 `private static`，通过 `public static getPopulation()` 方法暴露，遵循封装原则。如果声明为 `public static`，外部代码可以直接修改计数器，破坏其正确性。

**细节 13：`Math.random()` 的区间是 `[0.0, 1.0)`，不含 1.0**
用 `if (r < 0.333)` 而非 `<=`，可均匀三分。但更精确的写法是 `(int)(Math.random() * 3)` 产生 0、1、2 三个整数，再用 switch 分支。

**细节 14：DDD 问题的本质是 `super` 的二义性，而非同名方法本身**
接口也可以有两个同名方法声明（因为无实现），子类实现一次即可。但两个父类都有同名方法**实现**时，`super.method()` 无法确定调用哪个，这才是致命的。
