# Java OOP 期末考试模拟卷 C
**COMSM0086 — Object Oriented Programming with Java**
**总分：100分 | 时间：2小时**

---

## Section 1: 单选题（每题2分，共20分）

**1.** 以下代码片段中，`shape.calculateArea()` 在运行时调用的是哪个类的方法？

```java
TwoDimensionalShape shape = new Triangle(3, 4, 5);
double area = shape.calculateArea();
```

- A. `TwoDimensionalShape.calculateArea()`，因为声明类型是 `TwoDimensionalShape`
- B. `Triangle.calculateArea()`，因为运行时实际类型是 `Triangle`
- C. 编译错误，`TwoDimensionalShape` 引用不能调用 `calculateArea()`
- D. 取决于 JVM 的具体实现

> **答案：B**
> 解析：这是 Java **单动态分派（Single Dynamic Dispatch）** 的核心机制。方法调用的分派根据对象的**运行时实际类型**决定，而不是声明类型。`shape` 的实际类型是 `Triangle`，所以调用 `Triangle.calculateArea()`。

---

**2.** 以下代码在运行时会发生什么？

```java
int sideA = 100000, sideB = 100000, sideC = 100000;
int result = sideA * sideA + sideB * sideB;
```

- A. 正常计算，结果为 `20000000000`
- B. 编译错误，整数溢出在编译期被检测到
- C. 产生整数溢出，`result` 的值不正确
- D. 自动提升为 `long` 类型，计算正确

> **答案：C**
> 解析：`int` 类型最大值约为 21亿（2,147,483,647）。`100000 * 100000 = 10,000,000,000` 远超 `int` 范围，产生溢出。编译器不会检测到此错误（没有 literal 溢出）。正确做法是使用 `(long) sideA * sideA`，先转型再运算。

---

**3.** 关于 Java 的 `throws` 和 `throw` 关键字，哪项描述是**正确**的？

- A. `throws` 用于实际抛出异常对象，`throw` 用于声明方法可能抛出的异常
- B. `throw` 用于实际抛出异常对象，`throws` 在方法签名中声明可能抛出的异常
- C. `throw` 和 `throws` 完全相同，可以互换使用
- D. `throws` 只能用于 Unchecked Exception

> **答案：B**
> 解析：`throw new SomeException()` 实际执行抛出操作；`public void method() throws SomeException` 在方法签名中声明该方法可能抛出此异常，告知调用者需要处理。

---

**4.** 以下关于 Java 中自定义异常的最佳实践，哪项是**正确**的？

```java
public class GameException extends Exception {
    public GameException(String message) { super(message); }
}
```

- A. 自定义 Checked Exception 应继承 `RuntimeException`
- B. 自定义 Unchecked Exception 应继承 `Exception`（非 RuntimeException）
- C. 自定义 Checked Exception 应继承 `Exception`（非 RuntimeException）
- D. 自定义异常不需要调用 `super(message)`

> **答案：C**
> 解析：继承 `Exception`（但不继承 `RuntimeException`）的异常是 Checked Exception，编译器强制调用者处理。继承 `RuntimeException` 的是 Unchecked Exception。上面的 `GameException` 是 Checked Exception，因为它继承 `Exception` 且不经过 `RuntimeException`。

---

**5.** 在 OXO 游戏开发中，以下哪种实现违反了 MVC 原则？

- A. `OXOController` 通过 `OXOModel.setCellOwner()` 修改棋盘
- B. `OXOController` 内部维护一个 `boolean gameOver` 字段来记录游戏是否结束
- C. `OXOView` 读取 `OXOModel` 的数据来渲染界面
- D. `OXOModel` 存储所有玩家信息和当前玩家

> **答案：B**
> 解析：MVC 要求所有游戏状态必须存储在 `OXOModel` 中，`OXOController` 中不能存储任何状态（如 `gameOver`）。这是 MVC 分层最常见的违规。

---

**6.** 以下关于 Java 泛型钻石运算符（Diamond Operator）`<>` 的描述，哪项是**正确**的？

- A. `<>` 只能用于 `ArrayList` 类型
- B. `<>` 告诉编译器从右侧推断类型参数，避免重复书写
- C. `List<Robot> list = new ArrayList<>();` 中，`<>` 表示原始类型（raw type）
- D. `<>` 是 Java 1.0 就有的特性

> **答案：B**
> 解析：钻石运算符是 Java 7 引入的特性，让编译器从左侧的类型声明自动推断右侧的类型参数，避免重复书写。`new ArrayList<>()` 等价于 `new ArrayList<Robot>()`。

---

**7.** 以下关于数据库服务器（Week 7 DB exercise）文件路径的最佳实践，哪项是**正确**的？

- A. 在 Windows 上使用 `"\\"` 作为路径分隔符
- B. 在 Unix/Linux 上使用 `"/"` 作为路径分隔符
- C. 始终使用 `File.separator` 获取当前平台的路径分隔符
- D. 路径分隔符与操作系统无关，可以随意使用

> **答案：C**
> 解析：跨平台 Java 程序必须使用 `File.separator` 来获取当前操作系统的路径分隔符，这样代码在 Windows（`\`）和 Unix（`/`）上都能正确运行。

---

**8.** 以下关于 `ListIterator` 和普通 `Iterator` 的区别，哪项是**正确**的？

- A. `ListIterator` 只能前向遍历，不支持后向
- B. `ListIterator` 支持双向遍历并可以在遍历时添加元素
- C. `Iterator` 支持 `hasPrevious()` 方法，`ListIterator` 不支持
- D. `ListIterator` 不实现 `Iterator` 接口

> **答案：B**
> 解析：`ListIterator` 继承 `Iterator` 并扩展了双向遍历（`hasPrevious()`、`previous()`）和在迭代时添加元素（`add()`）、修改元素（`set()`）的能力。

---

**9.** 以下哪种情况适合使用 **Visitor 模式**？

- A. 需要在一个稳定的对象结构上不断增加新的操作
- B. 需要频繁向对象层次结构中添加新的类型
- C. 对象结构中的类型数量和操作数量都需要频繁变化
- D. 只有一种类型的对象，需要在其上执行多种操作

> **答案：A**
> 解析：Visitor 模式适合**元素类型稳定但操作频繁变化**的场景。新操作只需新建 `ConcreteVisitor`，无需修改元素类。如果需要频繁添加新类型，反而需要修改所有 Visitor，此时 Visitor 模式不适合。

---

**10.** 以下代码关于 `static` 的使用，输出是什么？

```java
class Counter {
    private static int count = 0;
    private int id;

    Counter() {
        count++;
        this.id = count;
    }

    static int getCount() { return count; }
    int getId() { return id; }
}

// 主程序
Counter c1 = new Counter();
Counter c2 = new Counter();
Counter c3 = new Counter();
System.out.println(Counter.getCount());
System.out.println(c2.getId());
```

- A. `3` 和 `3`
- B. `3` 和 `2`
- C. `1` 和 `2`
- D. `0` 和 `2`

> **答案：B**
> 解析：`count` 是 static 字段，所有实例共享。创建3个 Counter 后 `count = 3`，`Counter.getCount()` 返回 `3`。`c2` 是第2个创建的，其 `id = 2`，`c2.getId()` 返回 `2`。

---

## Section 2: 判断题（每题1分，共10分）

| # | 陈述 | 答案 |
|---|------|------|
| 1 | Java 中方法重载（Overloading）的解析发生在编译期（静态解析） | **T** |
| 2 | 向下转型（Downcasting）失败时会抛出编译错误而非运行时异常 | **F** |
| 3 | 海伦公式计算三角形面积需要先计算半周长 `s = (a+b+c)/2.0`（注意必须是浮点除法） | **T** |
| 4 | 在 DB Exercise 中，`id` 字段一旦被删除可以被下一条记录重新使用 | **F** |
| 5 | Java 的 `for-each` 循环要求对象实现 `Iterable<T>` 接口 | **T** |
| 6 | Visitor 模式中，遍历数据结构的逻辑通常放在 `Visitor` 类中，而不是 `Element` 类中 | **T** (注：accept 调用 visit，visit 中触发递归遍历) |
| 7 | `Collections.emptyIterator()` 返回的迭代器，调用 `hasNext()` 永远返回 `false` | **T** |
| 8 | 在 DB 服务器实现中，`handleCommand` 方法可以将内部 Java 异常通过 `throws` 传播给客户端 | **F** |
| 9 | Java 枚举类型自动继承 `java.lang.Enum`，并获得 `values()` 和 `valueOf()` 等方法 | **T** |
| 10 | 单动态分派中，方法调用的参数类型在运行时动态确定 | **F** |

---

## Section 3: 简答题（共30分）

### 3.1（8分）
解释 Java 中**单动态分派（Single Dynamic Dispatch）**的工作原理，并用一个代码例子说明为什么简单的方法重载无法实现运行时的双重分派。

> **参考答案：**
>
> **单动态分派原理：**
> 运行时根据方法调用的**接收者（receiver，即 `.` 左边的对象）**的实际类型，动态决定调用哪个具体的方法实现。
> - Receiver 的分派：**动态**（运行时）
> - 参数类型的分派：**静态**（编译期）
>
> **重载无法实现双重分派的例子：**
> ```java
> class Robot {
>     void greet(Robot other) { System.out.println("Robot greeting Robot"); }
>     void greet(TranslationRobot other) { System.out.println("Robot greeting TranslationRobot"); }
> }
>
> // 测试
> Robot r1 = new Robot();
> Robot r2 = new TranslationRobot(); // 声明类型是 Robot，实际是 TranslationRobot
>
> r1.greet(r2); // 输出什么？
> ```
> 期望：`"Robot greeting TranslationRobot"`（因为 `r2` 实际是 `TranslationRobot`）
> 实际：`"Robot greeting Robot"`
>
> **原因：** 编译器在编译 `r1.greet(r2)` 时，`r2` 的声明类型是 `Robot`，所以静态选择 `greet(Robot)` 重载版本。运行时不会重新分派参数类型。这就是重载无法实现双重分派的根本原因。

---

### 3.2（10分）
给定一个简化的 SQL 查询场景，分析并回答以下问题：

```
数据库 mydb 中有如下 students 表：
id | name  | grade | pass
1  | Alice | 85    | TRUE
2  | Bob   | 42    | FALSE
3  | Carol | 70    | TRUE
4  | Dave  | 55    | TRUE
```

**(a)** 写出查询 `grade` 大于 60 的所有 `name` 和 `grade` 的 SQL 命令（参考 Week 7 简化 SQL 语法）。（3分）

**(b)** 写出将 `Bob` 的 `grade` 更新为 60 并将 `pass` 改为 `TRUE` 的 SQL 命令（注意：只能一次更新一个字段）。（4分）

**(c)** 解释为什么 DB 服务器实现中必须使用 `split("\t", -1)` 而不是 `split("\t")` 来解析 `.tab` 文件的行数据。（3分）

> **参考答案：**
>
> **(a)**
> ```sql
> SELECT name, grade FROM students WHERE grade > 60;
> ```
> 返回：Alice(85), Carol(70), Dave(55) 中 grade > 60 的：Alice 和 Carol
>
> **(b)**
> ```sql
> UPDATE students SET grade = 60 WHERE name == 'Bob';
> UPDATE students SET pass = TRUE WHERE name == 'Bob';
> ```
> 注意：Week 7 的简化 SQL 中每次 `UPDATE ... SET` 只能更新一列；等于比较使用 `==` 而非 `=`
>
> **(c)**
> `split("\t")` 默认会**丢弃末尾的空字符串**。例如某行数据以制表符结尾（最后一个字段为空值），`split("\t")` 会少返回一个元素，导致列数与表头不匹配，解析出错。
> `split("\t", -1)` 使用负数限制参数，会**保留所有字段，包括末尾的空字符串**，确保每行的字段数始终等于列头数量。

---

### 3.3（12分）
解释 **OOP 的四大核心特性**（Abstraction、Encapsulation、Inheritance、Polymorphism），并对每个特性给出一个具体的 Java 代码示例或场景说明。

> **参考答案：**
>
> **1. 抽象（Abstraction）**
> 对外提供简单接口，隐藏内部复杂实现。
> ```java
> // 用户只需调用 calculateArea()，不需要关心海伦公式的具体计算细节
> TwoDimensionalShape shape = new Triangle(3, 4, 5);
> double area = shape.calculateArea(); // 接口简单，实现复杂
> ```
>
> **2. 封装（Encapsulation）**
> 内部实现被保护，外部只能通过受控接口访问。
> ```java
> class BankAccount {
>     private double balance; // 外部无法直接访问
>     public void deposit(double amount) {
>         if (amount > 0) balance += amount; // 验证逻辑保护内部状态
>     }
>     public double getBalance() { return balance; }
> }
> ```
>
> **3. 继承（Inheritance）**
> 子类自动获得父类的所有字段和方法，实现代码复用。
> ```java
> class Animal { String name; void eat() { System.out.println(name + " eats"); } }
> class Dog extends Animal {
>     void bark() { System.out.println("Woof!"); }
>     // 自动拥有 eat() 方法
> }
> Dog dog = new Dog();
> dog.eat();  // 继承自 Animal
> dog.bark(); // Dog 自己定义的
> ```
>
> **4. 多态（Polymorphism）**
> 父类引用可以指向任何子类对象，统一处理不同类型的对象。
> ```java
> TwoDimensionalShape[] shapes = {new Circle(5), new Rectangle(3,4), new Triangle(3,4,5)};
> for (TwoDimensionalShape s : shapes) {
>     System.out.println(s.calculateArea()); // 自动调用各自的实现
> }
> ```

---

## Section 4: 代码题（共40分）

### 4.1（12分）
实现一个**自定义链表（MyLinkedList）** 并支持 for-each 遍历：

1. 使用私有内部类 `Node<T>` 存储数据和下一节点引用
2. `MyLinkedList<T>` 实现 `Iterable<T>`
3. 实现 `void addFirst(T item)` — 头部添加元素
4. 实现 `void addLast(T item)` — 尾部添加元素
5. 内部迭代器游标使用 `Node<T>` 引用，而不是整数下标
6. 以下代码应输出 `10 20 30`：

```java
MyLinkedList<Integer> list = new MyLinkedList<>();
list.addLast(10);
list.addLast(20);
list.addLast(30);
for (int val : list) {
    System.out.print(val + " ");
}
```

> **参考答案：**
>
> ```java
> import java.util.Iterator;
> import java.util.NoSuchElementException;
>
> public class MyLinkedList<T> implements Iterable<T> {
>
>     private class Node<T> {
>         T data;
>         Node<T> next;
>         Node(T data) { this.data = data; this.next = null; }
>     }
>
>     private Node<T> head;
>
>     public void addFirst(T item) {
>         Node<T> newNode = new Node<>(item);
>         newNode.next = head;
>         head = newNode;
>     }
>
>     public void addLast(T item) {
>         Node<T> newNode = new Node<>(item);
>         if (head == null) {
>             head = newNode;
>             return;
>         }
>         Node<T> current = head;
>         while (current.next != null) current = current.next;
>         current.next = newNode;
>     }
>
>     @Override
>     public Iterator<T> iterator() {
>         return new LinkedListIterator();
>     }
>
>     private class LinkedListIterator implements Iterator<T> {
>         private Node<T> cursor = head; // 游标是 Node 引用，不是整数下标
>
>         @Override
>         public boolean hasNext() { return cursor != null; }
>
>         @Override
>         public T next() {
>             if (!hasNext()) throw new NoSuchElementException();
>             T data = cursor.data;
>             cursor = cursor.next;
>             return data;
>         }
>     }
> }
> ```

---

### 4.2（14分）
实现**石头剪刀布（Rock-Paper-Scissors）** 游戏，使用双重分派机制：

**(a)** 定义抽象类 `Move`，包含三个抽象方法：
- `abstract String play(Move other)` — 第1次分派
- `abstract String playRock(Rock other)` — 第2次分派
- `abstract String playPaper(Paper other)` — 第2次分派
- `abstract String playScissors(Scissors other)` — 第2次分派
（4分）

**(b)** 实现 `Rock` 类：
- `play(Move other)` 触发第2次分派：`return other.playRock(this)`
- `playRock(Rock other)` — 平局，返回 `"Draw"`
- `playPaper(Paper other)` — Paper 包 Rock，返回 `"I lose"` （从 Rock 视角）
- `playScissors(Scissors other)` — Rock 碎 Scissors，返回 `"I win"`
（5分）

**(c)** 追踪以下代码的完整调用链并说明输出：（3分）
```java
Move m1 = new Rock();
Move m2 = new Scissors();
System.out.println(m1.play(m2));
```

**(d)** 如果要新增 `Lizard` 类型到游戏中，需要修改哪些文件/类？（2分）

> **参考答案：**
>
> **(a)**
> ```java
> public abstract class Move {
>     abstract String play(Move other);
>     abstract String playRock(Rock other);
>     abstract String playPaper(Paper other);
>     abstract String playScissors(Scissors other);
> }
> ```
>
> **(b)**
> ```java
> public class Rock extends Move {
>     @Override
>     public String play(Move other) {
>         return other.playRock(this); // 触发第2次分派
>     }
>
>     @Override
>     public String playRock(Rock other) { return "Draw"; }
>
>     @Override
>     public String playPaper(Paper other) { return "I lose"; }
>
>     @Override
>     public String playScissors(Scissors other) { return "I win"; }
> }
> ```
>
> **(c)** 调用链追踪：
> ```
> m1.play(m2)
> ├─ 第1次分派：m1 的运行时类型是 Rock → Rock.play(Move other)
> │    方法体：return other.playRock(this)
> │    此时 this 的静态类型已确定为 Rock
> └─ 第2次分派：other(m2) 的运行时类型是 Scissors → Scissors.playRock(Rock other)
>      → return "I win"
> ```
> **输出：`I win`**
>
> **(d)** 需要修改：
> 1. `Move` 抽象类 — 新增 `abstract String playLizard(Lizard other)` 抽象方法
> 2. `Rock` 类 — 实现 `playLizard()` 方法（Rock 碎 Lizard）
> 3. `Paper` 类 — 实现 `playLizard()` 方法（Lizard 吃 Paper）
> 4. `Scissors` 类 — 实现 `playLizard()` 方法（Scissors 切 Lizard）
> 5. 新建 `Lizard` 类
>
> 这说明双重分派新增类型时需要修改所有现有类，是其主要缺点。

---

### 4.3（14分）
实现一个使用 **Visitor 模式** 的表达式系统，支持常量（`Const`）、加法（`Add`）、乘法（`Mul`）三种节点类型：

**要求：**
1. 定义抽象类 `Expr` 和 `ExprVisitor`（包含对3种节点的 visit 方法）（3分）
2. 实现三种 `Expr` 子类：`Const(int value)`、`Add(Expr left, Expr right)`、`Mul(Expr left, Expr right)`（4分）
3. 实现 `PrintVisitor`，以中缀字符串形式打印表达式，结果存储在 `StringBuilder sb` 中，例如 `(3 + 4)` 打印为 `"(3 + 4)"`，`(2 * (3 + 1))` 打印为 `"(2 * (3 + 1))"`（4分）
4. 写出构建并打印表达式 `(2 * (3 + 1))` 的客户端代码，并说明输出（3分）

> **参考答案：**
>
> ```java
> // 1. 基础类
> abstract class Expr {
>     abstract void accept(ExprVisitor v);
> }
>
> abstract class ExprVisitor {
>     abstract void visit(Const c);
>     abstract void visit(Add a);
>     abstract void visit(Mul m);
> }
>
> // 2. 三种节点
> class Const extends Expr {
>     int value;
>     Const(int value) { this.value = value; }
>
>     @Override void accept(ExprVisitor v) { v.visit(this); }
> }
>
> class Add extends Expr {
>     Expr left, right;
>     Add(Expr left, Expr right) { this.left = left; this.right = right; }
>
>     @Override void accept(ExprVisitor v) { v.visit(this); }
> }
>
> class Mul extends Expr {
>     Expr left, right;
>     Mul(Expr left, Expr right) { this.left = left; this.right = right; }
>
>     @Override void accept(ExprVisitor v) { v.visit(this); }
> }
>
> // 3. PrintVisitor
> class PrintVisitor extends ExprVisitor {
>     StringBuilder sb = new StringBuilder();
>
>     @Override
>     void visit(Const c) {
>         sb.append(c.value);
>     }
>
>     @Override
>     void visit(Add a) {
>         sb.append("(");
>         a.left.accept(this);
>         sb.append(" + ");
>         a.right.accept(this);
>         sb.append(")");
>     }
>
>     @Override
>     void visit(Mul m) {
>         sb.append("(");
>         m.left.accept(this);
>         sb.append(" * ");
>         m.right.accept(this);
>         sb.append(")");
>     }
> }
>
> // 4. 客户端代码
> // 构建表达式：(2 * (3 + 1))
> Expr expr = new Mul(new Const(2), new Add(new Const(3), new Const(1)));
> PrintVisitor printer = new PrintVisitor();
> expr.accept(printer);
> System.out.println(printer.sb.toString()); // 输出: (2 * (3 + 1))
> ```
>
> **输出：`(2 * (3 + 1))`**
>
> **调用链说明：**
> ```
> expr.accept(printer)
> → Mul.accept(printer) → printer.visit(Mul)
>   → sb.append("(")
>   → m.left.accept(this) → Const.accept(printer) → printer.visit(Const) → sb.append("2")
>   → sb.append(" * ")
>   → m.right.accept(this) → Add.accept(printer) → printer.visit(Add)
>     → sb.append("(")
>     → a.left.accept(this) → printer.visit(Const) → sb.append("3")
>     → sb.append(" + ")
>     → a.right.accept(this) → printer.visit(Const) → sb.append("1")
>     → sb.append(")")
>   → sb.append(")")
> 最终 sb = "(2 * (3 + 1))"
> ```

---

## 附录：考点覆盖总览

| 知识点 | 卷A | 卷B | 卷C |
|--------|-----|-----|-----|
| Java 基础与执行模型 | ✓ | ✓ | |
| OOP 四大特性 | ✓ | ✓ | ✓ |
| 抽象类与接口 | ✓ | ✓ | ✓ |
| 继承与多态 | ✓ | ✓ | ✓ |
| Static 元素 | ✓ | ✓ | ✓ |
| 数组与集合 | ✓ | ✓ | ✓ |
| 泛型 | ✓ | ✓ | ✓ |
| 异常处理 | ✓ | ✓ | ✓ |
| MVC 设计模式 | ✓ | ✓ | ✓ |
| Iterator 模式 | ✓ | ✓ | ✓ |
| 双重分派 | ✓ | | ✓ |
| Visitor 模式 | ✓ | | ✓ |
| DB Exercise 知识点 | ✓ | | ✓ |
| 枚举类型 | ✓ | ✓ | ✓ |

*— 模拟卷 C 结束 —*
