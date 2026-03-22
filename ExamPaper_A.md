# Java OOP 期末考试模拟卷 A
**COMSM0086 — Object Oriented Programming with Java**
**总分：100分 | 时间：2小时**

---

## Section 1: 单选题（每题2分，共20分）

**1.** 下列关于 Java 中 `abstract` 类的描述，哪一项是**正确**的？

- A. 抽象类可以被直接实例化
- B. 抽象类可以包含具体方法（有实现体的方法）
- C. 抽象类中的所有方法都必须是 abstract 的
- D. 继承抽象类的子类不需要实现抽象方法

> **答案：B**
> 解析：抽象类可以同时包含抽象方法和具体方法。只要类中有至少一个 abstract 方法，类本身就必须声明为 abstract。非抽象子类必须实现所有抽象方法。

---

**2.** 以下代码的输出是什么？

```java
String s = "COMSM0086";
System.out.println(s.substring(5, 7));
```

- A. `"M0"`
- B. `"00"`
- C. `"08"`
- D. `"0086"`

> **答案：B**
> 解析：`substring(begin, end)` 是左闭右开区间。索引5是`0`，索引6是`0`，所以结果是 `"00"`（索引7不包含）。

---

**3.** 下列哪项正确描述了 Java **方法重载（Overloading）** 与**方法覆盖（Overriding）** 的区别？

- A. 重载发生在父子类之间，覆盖发生在同一个类内
- B. 重载发生在同一个类内，覆盖发生在父子类之间
- C. 重载和覆盖都要求参数列表完全相同
- D. 重载和覆盖都要求参数列表不同

> **答案：B**
> 解析：重载（Overloading）：同一类中，方法名相同但参数列表不同。覆盖（Overriding）：子类定义与父类方法名和参数列表完全相同的方法。

---

**4.** 以下哪个异常属于 **Checked Exception**（受检异常）？

- A. `NullPointerException`
- B. `ArrayIndexOutOfBoundsException`
- C. `ClassCastException`
- D. `FileNotFoundException`

> **答案：D**
> 解析：`FileNotFoundException` 继承自 `IOException`，属于 Checked Exception，编译器强制要求处理。其余三个都是 `RuntimeException` 的子类（Unchecked Exception）。

---

**5.** 关于 Java `interface`（接口），下列哪项陈述是**错误**的？

- A. 一个类可以同时实现多个接口
- B. 接口可以包含 `default` 方法（带实现体）
- C. 接口可以被直接实例化
- D. 接口中的字段默认是 `public static final` 的

> **答案：C**
> 解析：接口和抽象类一样，都不能被直接实例化。

---

**6.** 在 MVC 模式中，`Model` 层的职责是什么？

- A. 渲染 UI 并向用户展示数据
- B. 处理用户输入并将其转化为操作指令
- C. 存储核心数据和业务逻辑，不知道 View 和 Controller 的存在
- D. 直接与用户交互，接收键盘和鼠标事件

> **答案：C**
> 解析：Model 只负责数据和业务规则，完全不依赖 View 和 Controller，这是 MVC 解耦的核心。

---

**7.** 以下关于 Java 数组的描述，哪项是**错误**的？

- A. 数组本身是对象
- B. 使用 `arr.length` 获取数组长度（无括号）
- C. `new Robot[3]` 创建后，三个槽位自动填充新的 Robot 对象
- D. 数组是同构的（homogeneous），只能存储同一类型的元素

> **答案：C**
> 解析：`new Robot[3]` 仅创建一个包含3个槽位的数组对象，每个槽位初始值为 `null`，不会自动创建 Robot 对象。

---

**8.** 关于 Iterator 模式，下列哪项描述是**正确**的？

- A. `Iterator` 接口在 `java.lang` 包中，无需 import
- B. `for-each` 循环内可以安全地调用 `list.remove()` 删除元素
- C. `Iterable` 接口要求实现 `iterator()` 工厂方法
- D. 调用 `next()` 不会移动迭代器游标

> **答案：C**
> 解析：`Iterable<T>` 在 `java.lang`（无需 import），要求实现 `iterator()` 方法。`Iterator<E>` 在 `java.util`（**需要** import）。`for-each` 内不能直接调用 `list.remove()`（会抛 `ConcurrentModificationException`）。`next()` 会移动游标并返回当前元素。

---

**9.** 以下关于双重分派（Double Dispatch）的描述，哪项是**正确**的？

- A. Java 原生支持双重分派，无需额外实现
- B. Java 方法重载在运行时根据参数的实际类型动态解析
- C. 双重分派通过两次方法调用，将"参数"变成"receiver"来模拟
- D. 双重分派不存在任何缺点

> **答案：C**
> 解析：Java 只支持单分派（动态分派只发生在 receiver）。参数类型的解析是静态（编译期）的。双重分派通过第二次调用 `other.greet(this)` 将 `this` 这个已知具体类型的对象变成新的 receiver，从而实现真正的运行时类型双重分派。

---

**10.** 在 Visitor 模式中，`ConcreteElement` 类的 `accept()` 方法应该包含什么内容？

- A. 递归遍历所有子节点的完整逻辑
- B. 只有一行：`v.visit(this);`
- C. 判断 visitor 类型的 switch 语句
- D. 打印当前节点值的 `System.out.println()`

> **答案：B**
> 解析：`accept()` 方法体只做 `v.visit(this)` 一行——这一行触发了双重分派的第2次分派。不应包含其他业务逻辑，以保持关注点分离。

---

## Section 2: 判断题（每题1分，共10分）

请判断以下说法是否正确，正确写 **T**，错误写 **F**。

| # | 陈述 | 答案 |
|---|------|------|
| 1 | Java 支持多重继承（一个类 extends 多个类） | **F** |
| 2 | `instanceof` 对 `null` 对象引用的检查结果是 `false` | **T** |
| 3 | Enum 枚举类型中的常量是单例，可以用 `==` 进行比较 | **T** |
| 4 | `static` 方法可以访问同一类中的非 `static` 字段 | **F** |
| 5 | `finally` 块中的代码，在 `try` 块抛出异常时不会执行 | **F** |
| 6 | Java 的 `List<int>` 是合法的泛型声明 | **F** |
| 7 | 接口中的方法如果没有 `default` 关键字，其实现类在 `@Override` 时不能省略 `public` 修饰符 | **T** |
| 8 | `arr.length` 和 `list.size()` 都是方法调用（有括号） | **F** |
| 9 | 向上转型（Upcasting）不需要显式语法，由编译器自动完成 | **T** |
| 10 | 在 Visitor 模式中，新增一种 `ConcreteElement` 不需要修改现有的 Visitor 类 | **F** |

---

## Section 3: 简答题（共30分）

### 3.1（8分）
解释 Java 中 **封装（Encapsulation）** 的概念，并说明为什么将字段声明为 `private` 并提供 getter/setter 方法比将字段声明为 `public` 更好。请用一个具体的例子说明 setter 如何维护类的**不变量（Invariant）**。

> **参考答案：**
> 封装是指将类的内部实现细节隐藏起来，只对外提供受控的访问接口。
>
> **优势：**
> - 健壮性：外部代码无法直接破坏对象内部状态
> - 可维护性：可以修改内部实现而不影响外部代码
> - 团队协作：开发者只需关注接口，不需了解实现细节
>
> **示例（以 `Polygon` 类维护不变量为例）：**
> ```java
> class Polygon {
>     private int[] points;
>     private int noSides;
>
>     public void setPoints(int[] newPoints) {
>         this.points = newPoints;
>         this.noSides = newPoints.length; // 维护不变量：noSides 始终等于 points 的长度
>     }
> }
> ```
> 如果 `points` 是 `public`，外部代码可以直接修改 `points` 而不更新 `noSides`，导致数据不一致。

---

### 3.2（10分）
阅读下面的代码，回答问题：

```java
abstract class Shape {
    abstract String versus(Shape other);
    abstract String versusCircle(Circle other);
    abstract String versusSquare(Square other);
}

class Circle extends Shape {
    @Override
    public String versus(Shape other) {
        return other.versusCircle(this);
    }

    @Override
    public String versusCircle(Circle other) { return "Circle vs Circle: Draw"; }

    @Override
    public String versusSquare(Square other) { return "Square beats Circle"; }
}

class Square extends Shape {
    @Override
    public String versus(Shape other) {
        return other.versusSquare(this);
    }

    @Override
    public String versusCircle(Circle other) { return "Square beats Circle"; }

    @Override
    public String versusSquare(Square other) { return "Square vs Square: Draw"; }
}
```

**(a)** 上述代码使用了什么设计机制？请简要描述其工作原理。（4分）

**(b)** 给定以下代码，追踪调用链并说明输出结果：（4分）
```java
Shape s1 = new Circle();
Shape s2 = new Square();
System.out.println(s1.versus(s2));
```

**(c)** 这种机制有什么主要缺点？（2分）

> **参考答案：**
> **(a)** 双重分派（Double Dispatch）。Java 只支持单分派（动态分派只发生在 receiver 上），通过两次方法调用来模拟双重分派：
> - 第1次分派：根据 `s1` 的运行时类型（`Circle`）调用 `Circle.versus(Shape)`
> - 第2次分派：在方法体内调用 `other.versusCircle(this)`，此时 `this` 的静态类型已是 `Circle`，`other`（即 `s2`）的运行时类型是 `Square`，所以调用 `Square.versusCircle(Circle)`
>
> **(b)** 调用链：
> ```
> s1.versus(s2)
> → Circle.versus(Square s2)  [第1次分派：s1是Circle]
>   → s2.versusCircle(this)   [this的静态类型是Circle]
>     → Square.versusCircle(Circle)  [第2次分派：s2是Square]
>       → return "Square beats Circle"
> ```
> **输出：`Square beats Circle`**
>
> **(c)** 主要缺点：
> - 每新增一种具体类型，必须修改所有现有的 `Shape` 子类，违反开闭原则
> - N 种类型需要定义 N² 个方法，扩展成本高
> - 代码难以理解和调试

---

### 3.3（12分）
设计一个使用 **Visitor 模式** 的简单表达式求值系统。

要求：
1. 定义 `Expr` 抽象类，有两个具体子类：`Num`（保存一个整数）和 `Add`（保存两个 `Expr` 子节点）
2. 定义 `ExprVisitor` 抽象类，包含 `visit(Num n)` 和 `visit(Add a)` 两个抽象方法
3. 实现 `EvalVisitor`，计算表达式的整数值（结果存储在字段 `result` 中）
4. 写出计算表达式 `(3 + 4)` 的客户端代码，并说明最终 `result` 的值

> **参考答案：**
>
> ```java
> // Element 层次
> abstract class Expr {
>     abstract void accept(ExprVisitor v);
> }
>
> class Num extends Expr {
>     int value;
>     Num(int value) { this.value = value; }
>
>     @Override
>     void accept(ExprVisitor v) { v.visit(this); }
> }
>
> class Add extends Expr {
>     Expr left, right;
>     Add(Expr left, Expr right) { this.left = left; this.right = right; }
>
>     @Override
>     void accept(ExprVisitor v) { v.visit(this); }
> }
>
> // Visitor 层次
> abstract class ExprVisitor {
>     abstract void visit(Num n);
>     abstract void visit(Add a);
> }
>
> class EvalVisitor extends ExprVisitor {
>     int result = 0;
>
>     @Override
>     void visit(Num n) {
>         result = n.value;
>     }
>
>     @Override
>     void visit(Add a) {
>         EvalVisitor leftVisitor = new EvalVisitor();
>         a.left.accept(leftVisitor);
>         EvalVisitor rightVisitor = new EvalVisitor();
>         a.right.accept(rightVisitor);
>         result = leftVisitor.result + rightVisitor.result;
>     }
> }
>
> // 客户端
> Expr expr = new Add(new Num(3), new Num(4));
> EvalVisitor eval = new EvalVisitor();
> expr.accept(eval);
> System.out.println(eval.result); // 输出: 7
> ```
>
> `result` 最终值为 **7**。

---

## Section 4: 代码题（共40分）

### 4.1（12分）
实现一个支持 **for-each 循环** 的 `EvenRange` 类，使其能够遍历从 `start` 到 `end`（不含）之间的所有**偶数**。

**要求：**
- `EvenRange` 实现 `Iterable<Integer>`
- 使用**私有内部类**实现 `Iterator<Integer>`
- `next()` 在无元素时抛出 `NoSuchElementException`
- 以下客户端代码应输出 `2 4 6 8`

```java
for (int n : new EvenRange(2, 10)) {
    System.out.print(n + " ");
}
```

> **参考答案：**
>
> ```java
> import java.util.Iterator;
> import java.util.NoSuchElementException;
>
> public class EvenRange implements Iterable<Integer> {
>     private final int start;
>     private final int end;
>
>     public EvenRange(int start, int end) {
>         // 确保 start 是偶数
>         this.start = (start % 2 == 0) ? start : start + 1;
>         this.end = end;
>     }
>
>     @Override
>     public Iterator<Integer> iterator() {
>         return new EvenIterator();
>     }
>
>     private class EvenIterator implements Iterator<Integer> {
>         private int current = start;
>
>         @Override
>         public boolean hasNext() {
>             return current < end;
>         }
>
>         @Override
>         public Integer next() {
>             if (!hasNext()) throw new NoSuchElementException();
>             int val = current;
>             current += 2;
>             return val;
>         }
>     }
> }
> ```

---

### 4.2（14分）
设计一个 `Library`（图书馆）管理系统，具体要求如下：

**(a)** 定义一个枚举 `BookStatus`，包含三个状态：`AVAILABLE`（可借），`BORROWED`（已借出），`RESERVED`（已预约）。（2分）

**(b)** 定义抽象类 `LibraryItem`，包含：
- `private String title`（书名）
- `private BookStatus status`（状态，初始为 `AVAILABLE`）
- 构造方法、getter/setter
- 抽象方法 `String getDescription()`（获取描述信息）（4分）

**(c)** 定义具体子类 `Book` 继承 `LibraryItem`，添加 `private String author` 字段，并实现 `getDescription()` 方法，返回格式为 `"《书名》by 作者 [状态]"`。（4分）

**(d)** 在 `setter` 中加入验证：当状态为 `BORROWED` 时，不允许将状态设置回 `AVAILABLE`（应抛出 `IllegalStateException`）。（4分）

> **参考答案：**
>
> ```java
> // (a)
> public enum BookStatus {
>     AVAILABLE, BORROWED, RESERVED
> }
>
> // (b)
> public abstract class LibraryItem {
>     private String title;
>     private BookStatus status;
>
>     public LibraryItem(String title) {
>         this.title = title;
>         this.status = BookStatus.AVAILABLE;
>     }
>
>     public String getTitle() { return title; }
>
>     public BookStatus getStatus() { return status; }
>
>     public void setStatus(BookStatus status) {
>         // (d) 验证逻辑
>         if (this.status == BookStatus.BORROWED && status == BookStatus.AVAILABLE) {
>             throw new IllegalStateException("Cannot return directly from BORROWED to AVAILABLE. Use proper checkout process.");
>         }
>         this.status = status;
>     }
>
>     public abstract String getDescription();
> }
>
> // (c)
> public class Book extends LibraryItem {
>     private String author;
>
>     public Book(String title, String author) {
>         super(title);
>         this.author = author;
>     }
>
>     public String getAuthor() { return author; }
>
>     @Override
>     public String getDescription() {
>         return "《" + getTitle() + "》by " + author + " [" + getStatus() + "]";
>     }
> }
> ```

---

### 4.3（14分）
实现一个简化版的命令处理系统，模拟数据库服务器（参考 Week 7 内容）。

给定以下框架，实现 `handleCommand` 方法：

```java
import java.util.HashMap;

public class SimpleDBServer {
    private HashMap<String, String> currentTable = new HashMap<>();

    public String handleCommand(String command) {
        // 你的实现
    }
}
```

**要求实现以下两条命令：**

1. `INSERT key value` — 将键值对插入当前表，成功返回 `"[OK]"`，若 key 已存在返回 `"[ERROR] Key already exists"`
2. `SELECT key` — 查询指定键的值，找到返回 `"[OK] " + value`，未找到返回 `"[ERROR] Key not found"`
3. 命令必须以分号 `;` 结尾，否则返回 `"[ERROR] Command must end with semicolon"`
4. 任何未识别的命令返回 `"[ERROR] Unknown command"`
5. 任何内部异常都必须被捕获，不能传播出 `handleCommand`

> **参考答案：**
>
> ```java
> import java.util.HashMap;
>
> public class SimpleDBServer {
>     private HashMap<String, String> currentTable = new HashMap<>();
>
>     public String handleCommand(String command) {
>         try {
>             String cmd = command.trim();
>             if (!cmd.endsWith(";")) {
>                 return "[ERROR] Command must end with semicolon";
>             }
>             cmd = cmd.substring(0, cmd.length() - 1).trim();
>             String[] parts = cmd.split("\\s+");
>
>             if (parts.length >= 3 && parts[0].equalsIgnoreCase("INSERT")) {
>                 String key = parts[1];
>                 String value = parts[2];
>                 if (currentTable.containsKey(key)) {
>                     return "[ERROR] Key already exists";
>                 }
>                 currentTable.put(key, value);
>                 return "[OK]";
>             } else if (parts.length >= 2 && parts[0].equalsIgnoreCase("SELECT")) {
>                 String key = parts[1];
>                 if (!currentTable.containsKey(key)) {
>                     return "[ERROR] Key not found";
>                 }
>                 return "[OK] " + currentTable.get(key);
>             } else {
>                 return "[ERROR] Unknown command";
>             }
>         } catch (Exception e) {
>             return "[ERROR] Internal error: " + e.getMessage();
>         }
>     }
> }
> ```

---

*— 模拟卷 A 结束 —*
