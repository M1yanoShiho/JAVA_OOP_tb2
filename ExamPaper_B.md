# Java OOP 期末考试模拟卷 B
**COMSM0086 — Object Oriented Programming with Java**
**总分：100分 | 时间：2小时**

---

## Section 1: 单选题（每题2分，共20分）

**1.** Java 程序的执行流程（"Write Once, Run Anywhere"）是怎样的？

- A. 源代码 → 机器码 → JVM → 运行
- B. 源代码 → javac → 字节码(.class) → JVM → 运行
- C. 源代码 → JIT → 字节码 → 运行
- D. 源代码 → javac → 机器码 → JVM → 运行

> **答案：B**
> 解析：Java 源码经 `javac` 编译为字节码（`.class` 文件），再由各平台上的 JVM 执行。JIT（Just-In-Time）编译器在运行时将热点字节码编译为原生机器码以提升性能，但这是运行期优化，不是编译步骤的一部分。

---

**2.** 以下哪种情况会导致 **向下转型（Downcasting）** 失败并抛出异常？

```java
Animal a = new Dog();
Cat c = (Cat) a;
```

- A. `NullPointerException`
- B. `ClassCastException`
- C. `IllegalArgumentException`
- D. 编译错误，无法通过编译

> **答案：B**
> 解析：向下转型在运行时进行类型检查，`a` 的实际类型是 `Dog`，强制转为 `Cat` 会在运行时抛出 `ClassCastException`。应先用 `instanceof` 检查后再转型。

---

**3.** 以下关于 Java `static` 关键字的陈述，哪项是**正确**的？

- A. `static` 方法可以使用 `this` 关键字
- B. `static` 字段每个对象实例各有一份独立副本
- C. `static` 代码块在类加载时执行一次
- D. `static` 方法可以直接调用同类中的实例方法（非 static 方法）

> **答案：C**
> 解析：`static {}` 静态代码块在类被 JVM 首次加载时执行，且只执行一次。`static` 方法不能使用 `this`；`static` 字段整个类只有一份副本（所有实例共享）；`static` 方法不能直接调用非 static 方法。

---

**4.** 关于 Java Collections Framework，`ArrayList` 和数组（`array`）的主要区别是什么？

- A. 数组可以存储不同类型的元素，`ArrayList` 不可以
- B. `ArrayList` 是动态大小的，数组大小固定
- C. `ArrayList` 使用 `.length` 获取元素数量，数组使用 `.size()`
- D. 数组不能存储基本类型，`ArrayList` 可以

> **答案：B**
> 解析：`ArrayList` 动态调整容量，数组大小在创建时固定。数组用 `.length`（属性，无括号），`ArrayList` 用 `.size()`（方法，有括号）。两者都不能直接存储基本类型与其他类型的混合（泛型约束）。

---

**5.** 以下关于异常处理的代码，`finally` 块何时执行？

```java
try {
    riskyMethod();
} catch (IOException e) {
    handleError(e);
} finally {
    cleanup();
}
```

- A. 只有在没有发生异常时执行
- B. 只有在发生 `IOException` 时执行
- C. 无论是否发生异常，`cleanup()` 都会执行
- D. 如果 `catch` 块执行了，`finally` 就不再执行

> **答案：C**
> 解析：`finally` 块无论 try 是否抛出异常、catch 是否捕获到，都会执行（唯一例外是调用了 `System.exit()`）。

---

**6.** 在设计枚举类型时，最佳实践建议永远不要给枚举字段赋什么值？

- A. `0`
- B. `""`（空字符串）
- C. `null`
- D. `-1`

> **答案：C**
> 解析：永远不要给 Enum 字段赋 `null`。应当添加 `UNKNOWN` / `ILLEGAL` 等默认哨兵值，以避免空指针异常和避免枚举语义变得不清晰。

---

**7.** 以下代码中，`for-each` 循环内尝试修改集合会发生什么？

```java
List<String> names = new ArrayList<>(Arrays.asList("Alice", "Bob", "Charlie"));
for (String name : names) {
    if (name.equals("Bob")) {
        names.remove(name); // 尝试删除
    }
}
```

- A. 正常运行，`Bob` 被成功删除
- B. 编译错误
- C. 抛出 `ConcurrentModificationException`
- D. 抛出 `UnsupportedOperationException`

> **答案：C**
> 解析：在 `for-each`（底层使用 `Iterator`）遍历过程中，直接调用集合的 `remove()` 方法会导致 `ConcurrentModificationException`。正确做法是使用 `Iterator.remove()` 或 `list.removeIf()`。

---

**8.** 以下关于 Java 继承中 `super` 关键字的说明，哪项是**正确**的？

- A. `super` 只能在构造方法中使用
- B. `super()` 调用父类构造方法，若使用必须是子类构造方法的最后一行
- C. `super.methodName()` 可以调用父类中被覆盖（override）的方法
- D. `super` 和 `this` 可以在同一个构造方法中同时显式调用

> **答案：C**
> 解析：`super.methodName()` 可以在子类方法中调用父类的原始实现。`super()` 若使用必须是构造方法的**第一行**（不是最后一行）。`this()` 和 `super()` 不能在同一个构造方法中同时显式调用。

---

**9.** 关于 Visitor 模式的描述，哪项是**正确**的？

- A. 新增一种 `ConcreteVisitor`（新操作）不需要修改 `Element` 类
- B. 新增一种 `ConcreteElement`（新数据类型）不需要修改 `Visitor` 类
- C. Visitor 模式不使用双重分派
- D. Visitor 模式中，`accept()` 方法应包含复杂的业务逻辑

> **答案：A**
> 解析：Visitor 模式的核心价值是在不修改数据结构（`Element` 类）的前提下新增操作（新建 `ConcreteVisitor`）。但反过来，新增 `ConcreteElement` 需要修改所有 `Visitor` 类。

---

**10.** 以下哪个 Java 代码片段正确演示了多态（Polymorphism）？

- A.
  ```java
  int a = 5;
  double b = a;
  ```
- B.
  ```java
  TwoDimensionalShape shape = new Circle(5);
  ```
- C.
  ```java
  String s = "Hello";
  s = s.toUpperCase();
  ```
- D.
  ```java
  int x = (int) 3.14;
  ```

> **答案：B**
> 解析：将 `Circle` 对象赋值给 `TwoDimensionalShape` 类型的变量（父类引用指向子类对象），这是多态的经典体现。编译时类型是 `TwoDimensionalShape`，运行时实际类型是 `Circle`。

---

## Section 2: 判断题（每题1分，共10分）

| # | 陈述 | 答案 |
|---|------|------|
| 1 | 抽象类可以有构造方法，即使它不能被直接实例化 | **T** |
| 2 | 一个 Java 类可以同时 `extends` 一个类并 `implements` 多个接口 | **T** |
| 3 | `catch` 块中，父类异常必须写在子类异常之前 | **F** |
| 4 | `Deque` 接口的 `ArrayDeque` 实现比 `Stack` 类更推荐用于栈操作 | **T** |
| 5 | 在 MVC 模式中，View 层可以直接修改 Model 的状态 | **F** |
| 6 | 泛型类型参数（如 `List<T>`）中 `T` 可以是 `int` 等基本类型 | **F** |
| 7 | Java 字节码（`.class` 文件）可以在任何安装了 JVM 的平台上运行 | **T** |
| 8 | 枚举类型（`enum`）的构造方法默认且只能是 `private` 的 | **T** |
| 9 | 非 static 内部类（Inner Class）无法访问外部类的实例字段 | **F** |
| 10 | `Iterator` 接口的 `hasNext()` 方法会移动迭代器的游标位置 | **F** |

---

## Section 3: 简答题（共30分）

### 3.1（8分）
解释 Java 中**抽象类（Abstract Class）**和**接口（Interface）**的区别，并说明在设计时如何选择使用哪一种。

> **参考答案：**
>
> | 特性 | 抽象类 | 接口 |
> |------|--------|------|
> | 关键字 | `extends`（单继承） | `implements`（多实现） |
> | 方法 | 可有具体方法和抽象方法 | 只有 `default`/`static` 方法可有实现 |
> | 字段 | 可有普通实例字段 | 只有 `public static final` 常量 |
> | 构造器 | 可有 | 不可有 |
> | 实例化 | 不可直接实例化 | 不可直接实例化 |
>
> **选择原则：**
> - 使用**抽象类**：当多个相关类共享代码实现（is-a 关系），且需要共享状态（实例字段）时
> - 使用**接口**：当需要规定"能力"而不是"是什么"（has-a 能力），或需要一个类实现多种能力时
> - Java 禁止多重继承解决了"致命菱形（Deadly Diamond）"问题；接口可以多实现

---

### 3.2（10分）
分析下面代码中的异常处理，指出所有的问题并给出修复方案：

```java
public void processFile(String filename) {
    try {
        FileReader fr = new FileReader(filename);
        BufferedReader br = new BufferedReader(fr);
        String line = br.readLine();
        System.out.println(line.toUpperCase()); // 假设文件不为空
    } catch (Exception e) {
        System.out.println("Something went wrong");
    } catch (FileNotFoundException e) {
        System.out.println("File not found: " + filename);
    }
}
```

**问题一：** 找出所有异常处理的错误（至少3个）。（6分）

**问题二：** 重写这段代码，使其符合最佳实践。（4分）

> **参考答案：**
>
> **问题一：**
> 1. **catch 顺序错误**：父类 `Exception` 放在了子类 `FileNotFoundException` 之前，导致 `FileNotFoundException` 的 catch 块永远不会被执行（编译器会直接报错）
> 2. **资源泄漏**：`FileReader` 和 `BufferedReader` 没有在 `finally` 中关闭，若发生异常文件句柄会泄漏
> 3. **异常信息丢失**：catch 块只打印固定字符串，没有记录异常详情（`e.getMessage()`），不利于调试
> 4. **潜在 NullPointerException**：若文件为空，`line` 为 `null`，调用 `line.toUpperCase()` 会抛 `NullPointerException`，但被 `Exception` 吞掉了
>
> **问题二（修复后）：**
> ```java
> public void processFile(String filename) {
>     try (BufferedReader br = new BufferedReader(new FileReader(filename))) {
>         String line = br.readLine();
>         if (line != null) {
>             System.out.println(line.toUpperCase());
>         }
>     } catch (FileNotFoundException e) {
>         System.out.println("File not found: " + filename);
>     } catch (IOException e) {
>         System.out.println("Error reading file: " + e.getMessage());
>     }
> }
> ```
> 使用 try-with-resources 自动关闭资源；子类异常在父类之前；检查 `null`。

---

### 3.3（12分）
描述 **Iterator 设计模式**的结构（4个参与者及其职责），并解释它解决了什么问题。然后说明为什么在 for-each 循环中不能使用集合的 `remove()` 方法删除元素，以及有哪些正确的替代方案（至少2种）。

> **参考答案：**
>
> **Iterator 模式四个参与者：**
>
> | 角色 | Java 对应 | 职责 |
> |------|----------|------|
> | Aggregate | `Iterable<T>` | 声明 `iterator()` 工厂方法 |
> | ConcreteAggregate | `ArrayList`、自定义集合 | 实现 `iterator()`，持有数据 |
> | Iterator | `Iterator<E>` | 声明 `hasNext()`、`next()` |
> | ConcreteIterator | 私有内部类 | 持有游标，实现遍历逻辑 |
>
> **解决的问题：**
> 不同数据结构的遍历方式不同（数组用下标，链表用节点指针，树用递归），直接暴露遍历细节会违反封装原则。Iterator 模式将"如何遍历"封装进独立对象，客户端只与统一接口交互。
>
> **为什么 for-each 中不能直接 `remove()`：**
> `for-each` 底层使用 `Iterator` 遍历。`Iterator` 对象内部维护一个修改计数器（modCount）。直接调用集合的 `list.remove()` 会修改集合结构并更新 modCount，但 Iterator 检测到 modCount 与其预期不符时，会立即抛出 `ConcurrentModificationException`。
>
> **替代方案：**
> ```java
> // 方案1：使用 Iterator 自带的 remove()
> Iterator<String> it = list.iterator();
> while (it.hasNext()) {
>     if (it.next().equals("target")) it.remove();
> }
>
> // 方案2：使用 removeIf()（Java 8+，推荐）
> list.removeIf(s -> s.equals("target"));
>
> // 方案3：先收集要删除的元素，遍历结束后批量删除
> List<String> toRemove = new ArrayList<>();
> for (String s : list) { if (s.equals("target")) toRemove.add(s); }
> list.removeAll(toRemove);
> ```

---

## Section 4: 代码题（共40分）

### 4.1（12分）
实现一个泛型栈（Generic Stack）类 `SimpleStack<T>`，要求：

1. 底层使用 `ArrayList<T>` 存储
2. 实现以下方法：
   - `void push(T item)` — 压栈
   - `T pop()` — 弹栈（空栈时抛出 `IllegalStateException("Stack is empty")`）
   - `T peek()` — 查看栈顶但不弹出（空栈时抛出 `IllegalStateException("Stack is empty")`）
   - `boolean isEmpty()` — 是否为空
   - `int size()` — 栈中元素个数
3. 写出以下客户端代码的完整输出：
   ```java
   SimpleStack<Integer> stack = new SimpleStack<>();
   stack.push(10);
   stack.push(20);
   stack.push(30);
   System.out.println(stack.peek()); // ?
   System.out.println(stack.pop());  // ?
   System.out.println(stack.size()); // ?
   ```

> **参考答案：**
>
> ```java
> import java.util.ArrayList;
>
> public class SimpleStack<T> {
>     private ArrayList<T> data = new ArrayList<>();
>
>     public void push(T item) {
>         data.add(item);
>     }
>
>     public T pop() {
>         if (isEmpty()) throw new IllegalStateException("Stack is empty");
>         return data.remove(data.size() - 1);
>     }
>
>     public T peek() {
>         if (isEmpty()) throw new IllegalStateException("Stack is empty");
>         return data.get(data.size() - 1);
>     }
>
>     public boolean isEmpty() {
>         return data.isEmpty();
>     }
>
>     public int size() {
>         return data.size();
>     }
> }
> ```
>
> **输出：**
> ```
> 30    // peek() 查看栈顶不弹出
> 30    // pop() 弹出栈顶
> 2     // 还剩 10, 20 两个元素
> ```

---

### 4.2（14分）
实现一个动物园管理系统，要求用到继承、抽象类和接口：

**(a)** 定义接口 `Feedable`，包含方法 `void feed(String food)` 和 `String getDiet()`。（2分）

**(b)** 定义抽象类 `Animal`，包含：
- `private String name`
- `private int age`
- 构造方法和 getter
- 抽象方法 `String makeSound()`
- 具体方法 `String getInfo()`，返回 `"[名字](age: 岁数)"`（4分）

**(c)** 定义 `Lion` 类继承 `Animal` 并实现 `Feedable`：
- 实现 `makeSound()` 返回 `"ROAR!"`
- 实现 `getDiet()` 返回 `"Carnivore - eats meat"`
- 实现 `feed(String food)`：若 `food` 不是 `"meat"` 则打印 `"Lion refuses [food]!"`，否则打印 `"Lion eats meat happily!"`（5分）

**(d)** 写一个方法 `feedAllFeedable(Animal[] animals)`，遍历数组，对所有实现了 `Feedable` 接口的动物调用 `feed("meat")`。（3分）

> **参考答案：**
>
> ```java
> // (a)
> public interface Feedable {
>     void feed(String food);
>     String getDiet();
> }
>
> // (b)
> public abstract class Animal {
>     private String name;
>     private int age;
>
>     public Animal(String name, int age) {
>         this.name = name;
>         this.age = age;
>     }
>
>     public String getName() { return name; }
>     public int getAge() { return age; }
>
>     public abstract String makeSound();
>
>     public String getInfo() {
>         return "[" + name + "](age: " + age + ")";
>     }
> }
>
> // (c)
> public class Lion extends Animal implements Feedable {
>     public Lion(String name, int age) {
>         super(name, age);
>     }
>
>     @Override
>     public String makeSound() { return "ROAR!"; }
>
>     @Override
>     public String getDiet() { return "Carnivore - eats meat"; }
>
>     @Override
>     public void feed(String food) {
>         if (!food.equals("meat")) {
>             System.out.println("Lion refuses " + food + "!");
>         } else {
>             System.out.println("Lion eats meat happily!");
>         }
>     }
> }
>
> // (d)
> public static void feedAllFeedable(Animal[] animals) {
>     for (Animal animal : animals) {
>         if (animal instanceof Feedable) {
>             ((Feedable) animal).feed("meat");
>         }
>     }
> }
> ```

---

### 4.3（14分）
实现一个二叉搜索树（BST）的 **中序遍历迭代器**，使 `BST` 类支持 `for-each` 循环。

给定 `TreeNode` 类：
```java
class TreeNode {
    int val;
    TreeNode left, right;
    TreeNode(int val) { this.val = val; }
}
```

要求：
1. 实现 `BST` 类，包含 `root` 字段和 `insert(int val)` 方法（插入节点，维护BST属性）
2. `BST` 实现 `Iterable<Integer>`，提供中序遍历迭代器（结果为升序）
3. 迭代器使用 `Deque<TreeNode>` 模拟递归调用栈（不允许先全部收集到 ArrayList 再迭代）
4. 以下代码应输出 `1 3 5 7 9`：
   ```java
   BST bst = new BST();
   bst.insert(5); bst.insert(3); bst.insert(7);
   bst.insert(1); bst.insert(9);
   for (int val : bst) { System.out.print(val + " "); }
   ```

> **参考答案：**
>
> ```java
> import java.util.ArrayDeque;
> import java.util.Deque;
> import java.util.Iterator;
> import java.util.NoSuchElementException;
>
> class TreeNode {
>     int val;
>     TreeNode left, right;
>     TreeNode(int val) { this.val = val; }
> }
>
> public class BST implements Iterable<Integer> {
>     private TreeNode root;
>
>     public void insert(int val) {
>         root = insertRec(root, val);
>     }
>
>     private TreeNode insertRec(TreeNode node, int val) {
>         if (node == null) return new TreeNode(val);
>         if (val < node.val) node.left = insertRec(node.left, val);
>         else if (val > node.val) node.right = insertRec(node.right, val);
>         return node;
>     }
>
>     @Override
>     public Iterator<Integer> iterator() {
>         return new InorderIterator(root);
>     }
>
>     private class InorderIterator implements Iterator<Integer> {
>         private Deque<TreeNode> stack = new ArrayDeque<>();
>
>         InorderIterator(TreeNode root) {
>             pushLeft(root);
>         }
>
>         private void pushLeft(TreeNode node) {
>             while (node != null) {
>                 stack.push(node);
>                 node = node.left;
>             }
>         }
>
>         @Override
>         public boolean hasNext() {
>             return !stack.isEmpty();
>         }
>
>         @Override
>         public Integer next() {
>             if (!hasNext()) throw new NoSuchElementException();
>             TreeNode node = stack.pop();
>             pushLeft(node.right);
>             return node.val;
>         }
>     }
> }
> ```

---

*— 模拟卷 B 结束 —*
