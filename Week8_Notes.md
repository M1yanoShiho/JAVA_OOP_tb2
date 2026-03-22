# Week 8: Iterator Pattern（迭代器模式）

## 🎯 1. 核心理论深挖 (Lecture & Slides 深度解析)

---

### 1.1 Iterator 模式的动机：为什么需要它？

在面向对象编程中，集合（Collection）类型多种多样：数组、链表、树、图、栈、队列……每种数据结构的内部组织方式完全不同。如果客户端代码（调用者）想要遍历这些数据结构，它就必须了解每个数据结构的内部实现细节：
- 数组用下标 `i`；
- 链表用 `node = node.next`；
- 树用递归或显式栈……

这违反了**封装原则（Encapsulation）**。一旦内部实现改变，所有遍历代码都要跟着改。

**Iterator 模式的解决方案**：将"如何遍历"的逻辑从集合内部抽取出来，封装进一个独立的 `Iterator` 对象。客户端只与 `Iterator` 接口交互，完全不需要知道底层数据结构的细节。

**核心思想**：提供一种方法，能顺序访问一个聚合对象中各个元素，而无需暴露该对象的内部表示。

---

### 1.2 Java 中的 Iterator：两个核心接口

Java 在 `java.util` 包中将 Iterator 模式标准化为两个接口：

#### `java.util.Iterator<E>` 接口

这是迭代器本身。一个 `Iterator` 对象代表一次遍历过程，它记录当前遍历到的位置（内部游标/指针）。

```java
public interface Iterator<E> {
    boolean hasNext();   // 还有下一个元素吗？
    E next();            // 返回下一个元素，并将游标向前移动一位
    // default void remove() — 可选操作，默认抛出 UnsupportedOperationException
}
```

- `hasNext()`：查询型方法，不移动游标，不消耗元素，可以多次调用而没有副作用。
- `next()`：消耗型方法，每次调用都会移动内部游标。如果已经到达末尾再调用，抛出 `NoSuchElementException`。

#### `java.lang.Iterable<T>` 接口

这是可被迭代的集合所实现的接口。注意它在 `java.lang` 包，不是 `java.util`。

```java
public interface Iterable<T> {
    Iterator<T> iterator();   // 工厂方法：创建并返回一个新的迭代器对象
}
```

**关键关系**：`Iterable` 是"能产生迭代器"的工厂，`Iterator` 是实际执行遍历的游标。

---

### 1.3 `for-each` 循环的底层机制（语法糖）

Java 的增强型 `for` 循环（for-each）并不是凭空出现的。**编译器会将其自动翻译为使用 `Iterator` 的标准 `while` 循环**。这是理解 Iterator 模式与 Java 语言深度绑定的关键。

**for-each 写法（程序员角度）：**
```java
// 前提：myCollection 实现了 Iterable<String>
for (String item : myCollection) {
    System.out.println(item);
}
```

**编译器翻译后的等价代码：**
```java
Iterator<String> it = myCollection.iterator(); // 调用 iterator() 工厂方法
while (it.hasNext()) {                          // 检查是否还有元素
    String item = it.next();                    // 取出元素，游标后移
    System.out.println(item);
}
```

**结论**：任何实现了 `Iterable<T>` 接口的类，都可以直接用于 `for-each` 循环。这是 Java 集合框架（`ArrayList`, `LinkedList`, `HashSet`等）全都支持 for-each 的根本原因——它们都实现了 `Collection → Iterable`。

---

### 1.4 Iterator 模式的四个参与者（GoF 设计模式原著）

| 角色 | Java 中对应 | 职责 |
|------|------------|------|
| **Aggregate（聚合接口）** | `Iterable<T>` | 声明 `iterator()` 工厂方法 |
| **ConcreteAggregate（具体聚合）** | `ArrayList`, 自定义集合类 | 实现 `iterator()`，持有实际数据 |
| **Iterator（迭代器接口）** | `Iterator<E>` | 声明 `hasNext()`, `next()` |
| **ConcreteIterator（具体迭代器）** | `ArrayList$Itr`（内部类）, 自定义 `MyIterator` | 持有游标，实现遍历逻辑 |

---

### 1.5 内部类（Inner Class）在 Iterator 中的惯用法

自定义迭代器几乎总是作为集合类的**私有内部类（private inner class）**来实现，原因：

1. **访问权限**：内部类可以直接访问外部类（集合）的 `private` 字段（如底层数组、大小 `size`），无需 getter。
2. **封装**：迭代器实现细节完全隐藏在集合内部，不对外暴露。
3. **生命周期**：迭代器的生命周期依附于集合实例，与集合强耦合是合理的。

**典型的内部类迭代器结构：**

```java
public class MyList<T> implements Iterable<T> {
    private Object[] data;
    private int size;

    // ... 构造器、add() 等方法 ...

    @Override
    public Iterator<T> iterator() {
        return new MyIterator();   // 每次调用，创建全新的游标
    }

    // 私有内部类：持有游标状态
    private class MyIterator implements Iterator<T> {
        private int cursor = 0;   // 游标从 0 开始

        @Override
        public boolean hasNext() {
            return cursor < size;  // 直接访问外部类的 size 字段
        }

        @Override
        @SuppressWarnings("unchecked")
        public T next() {
            if (!hasNext()) throw new NoSuchElementException();
            return (T) data[cursor++];  // 返回当前元素，游标后移
        }
    }
}
```

---

### 1.6 Composite 模式与 Iterator 的结合（Composite Iterator）

**Composite 模式**是另一个 GoF 设计模式，用于表示"部分-整体"树形结构（如文件系统：文件夹包含文件和子文件夹）。

- `Component`：抽象基类/接口，叶节点和容器节点的公共接口
- `Leaf`：叶节点，没有子节点（如文件）
- `Composite`：容器节点，包含子 `Component` 列表（如文件夹）

当我们想要遍历一棵 Composite 树的**所有叶节点**时，需要 `CompositeIterator`——一个能递归穿越树结构的迭代器。

**复杂点**：树的遍历是天然递归的，但 `Iterator` 接口是线性的（`hasNext()`/`next()`）。解决方案是在迭代器内部使用一个**栈（`Deque`/`Stack`）**来模拟递归调用栈：

```java
// 用栈实现树的深度优先遍历 Iterator
public class CompositeIterator implements Iterator<Component> {
    private Deque<Iterator<Component>> stack = new ArrayDeque<>();

    public CompositeIterator(Iterator<Component> rootIterator) {
        stack.push(rootIterator);
    }

    @Override
    public boolean hasNext() {
        if (stack.isEmpty()) return false;
        Iterator<Component> top = stack.peek();
        if (!top.hasNext()) {
            stack.pop();
            return hasNext();  // 递归检查下一层
        }
        return true;
    }

    @Override
    public Component next() {
        if (!hasNext()) throw new NoSuchElementException();
        Iterator<Component> top = stack.peek();
        Component next = top.next();
        if (next instanceof Composite) {
            // 将子节点的迭代器压栈，下次继续从这里展开
            stack.push(((Composite) next).iterator());
        }
        return next;
    }
}
```

---

### 1.7 Iterator 模式的优缺点分析

**优点：**
1. **单一职责原则（SRP）**：遍历逻辑从集合类中分离出来，各自独立变化。
2. **对集合透明**：客户端代码对不同集合类型使用统一接口，无需了解内部实现。
3. **支持多个并发迭代**：每次调用 `iterator()` 返回一个独立的迭代器对象，多个迭代器可同时存在而互不干扰（各自持有独立的游标）。
4. **开闭原则**：新增集合类型（如自定义树结构）只需实现 `Iterable`，无需修改客户端代码。

**缺点：**
1. **对简单集合（如数组）略显繁琐**：直接用下标循环反而更直观。
2. **某些情况下效率较低**：`Iterator` 方法调用有额外开销，不如直接数组索引访问高效。
3. **`ConcurrentModificationException` 风险**：在 `for-each` / iterator 遍历过程中，如果对集合进行**结构性修改**（增删元素），会抛出此异常（fail-fast 机制）。

---

### 1.8 `ListIterator`：双向迭代器

`java.util.ListIterator<E>` 是 `Iterator<E>` 的子接口，专为 `List` 类型设计，提供更强大的功能：

```java
public interface ListIterator<E> extends Iterator<E> {
    boolean hasNext();
    E next();
    boolean hasPrevious();   // 向后遍历
    E previous();            // 向后取元素
    int nextIndex();         // 下一个元素的下标
    int previousIndex();     // 前一个元素的下标
    void set(E e);           // 替换当前元素
    void add(E e);           // 在当前位置插入元素（安全的修改方式）
    void remove();           // 移除 next()/previous() 返回的最后一个元素
}
```

获取方式：`list.listIterator()` 或 `list.listIterator(int index)`（从指定位置开始）。

---

### 1.9 空迭代器（Null Iterator）模式

在处理 Composite 叶节点的 `iterator()` 方法时，叶节点本身没有子节点。一种优雅的处理方式是返回一个**空迭代器**，而不是返回 `null`：

```java
// 叶节点的 iterator() 实现
@Override
public Iterator<Component> iterator() {
    return Collections.emptyIterator();   // 永远 hasNext() = false
}
```

好处：避免客户端代码中的 `null` 检查，保持接口一致性。

---

## 💻 2. 核心代码剖析 (Workbook 实践复盘)

---

### 实践任务 1：实现一个支持 for-each 的自定义集合

**目标**：让自定义的 `IntRange` 类（表示整数范围 [start, end)）支持 for-each 遍历。

**核心代码实现：**

```java
import java.util.Iterator;
import java.util.NoSuchElementException;

/**
 * 表示一个整数范围 [start, end)，支持 for-each 遍历。
 * 实现 Iterable<Integer> 是让 for-each 生效的关键。
 */
public class IntRange implements Iterable<Integer> {
    private final int start;
    private final int end;

    public IntRange(int start, int end) {
        this.start = start;
        this.end = end;
    }

    /**
     * iterator() 是工厂方法，每次调用返回全新的迭代器（独立游标）。
     * 使用 private 内部类实现，可以直接访问外部类的 start/end 字段。
     */
    @Override
    public Iterator<Integer> iterator() {
        return new RangeIterator();
    }

    private class RangeIterator implements Iterator<Integer> {
        private int current = start;   // 游标初始化为起点

        @Override
        public boolean hasNext() {
            return current < end;       // 未到终点则还有元素
        }

        @Override
        public Integer next() {
            if (!hasNext()) {
                throw new NoSuchElementException(
                    "No more elements in range [" + start + ", " + end + ")"
                );
            }
            return current++;           // 返回当前值，游标后移
        }
        // remove() 不实现：默认抛出 UnsupportedOperationException（符合只读迭代器语义）
    }

    public static void main(String[] args) {
        IntRange range = new IntRange(1, 6);

        // 因为 IntRange 实现了 Iterable<Integer>，可以直接用 for-each
        for (int n : range) {
            System.out.print(n + " ");   // 输出: 1 2 3 4 5
        }

        // 同一个 range 对象可以多次遍历（每次 for-each 调用 iterator() 得到新游标）
        System.out.println();
        for (int n : range) {
            System.out.print(n * n + " ");  // 输出: 1 4 9 16 25
        }
    }
}
```

**关键点拆解：**
- `Iterable<Integer>` 的泛型参数必须是引用类型，`int` 需要装箱为 `Integer`（自动装箱/拆箱发生在 `for-each` 赋值时）。
- `current++` 是后置递增：先返回 `current` 的值，然后 `current` 加 1——这是实现"返回当前元素并前进"的惯用写法。
- 每次 `for-each` 循环都会调用 `iterator()` 创建新的 `RangeIterator` 实例，所以多次遍历互不影响。

---

### 实践任务 2：实现链表（LinkedList）的自定义迭代器

**目标**：为手写的单链表 `MyLinkedList<T>` 添加迭代器支持，使其可以用 for-each 遍历节点数据。

**核心代码实现：**

```java
import java.util.Iterator;
import java.util.NoSuchElementException;

public class MyLinkedList<T> implements Iterable<T> {

    // 节点定义：private static 内部类，不依赖外部类泛型实例
    private static class Node<T> {
        T data;
        Node<T> next;

        Node(T data) {
            this.data = data;
            this.next = null;
        }
    }

    private Node<T> head;
    private int size;

    public MyLinkedList() {
        head = null;
        size = 0;
    }

    public void addFirst(T data) {
        Node<T> newNode = new Node<>(data);
        newNode.next = head;
        head = newNode;
        size++;
    }

    public void addLast(T data) {
        Node<T> newNode = new Node<>(data);
        if (head == null) {
            head = newNode;
        } else {
            Node<T> current = head;
            while (current.next != null) current = current.next;
            current.next = newNode;
        }
        size++;
    }

    @Override
    public Iterator<T> iterator() {
        return new LinkedListIterator();
    }

    // 私有内部类迭代器：持有当前节点引用作为游标
    private class LinkedListIterator implements Iterator<T> {
        private Node<T> currentNode = head;  // 游标指向链表头节点

        @Override
        public boolean hasNext() {
            return currentNode != null;       // null 表示已到达链表末尾
        }

        @Override
        public T next() {
            if (!hasNext()) throw new NoSuchElementException();
            T data = currentNode.data;        // 取出当前节点的数据
            currentNode = currentNode.next;   // 游标移到下一节点
            return data;
        }
    }
}
```

**测试代码：**

```java
MyLinkedList<String> list = new MyLinkedList<>();
list.addLast("Alpha");
list.addLast("Beta");
list.addLast("Gamma");

for (String s : list) {
    System.out.println(s);   // Alpha → Beta → Gamma
}

// 手动使用 Iterator（等价于上面的 for-each）
Iterator<String> it = list.iterator();
while (it.hasNext()) {
    System.out.println(it.next());
}
```

**关键点拆解：**
- 链表迭代器的游标不是整数下标，而是一个 `Node<T>` 引用。这正体现了迭代器模式的价值：游标的形态由数据结构决定，客户端无需知道。
- `Node` 使用 `private static` 内部类（不是 `private` 非静态），因为 `Node` 不需要访问外部类 `MyLinkedList` 的实例字段，避免不必要的外部类引用（节省内存）。

---

### 实践任务 3：ConcurrentModificationException 场景复现与规避

**目标**：理解 fail-fast 机制，掌握遍历时安全修改集合的方法。

**错误写法（抛 ConcurrentModificationException）：**

```java
List<String> list = new ArrayList<>(Arrays.asList("a", "b", "c", "d"));

// 错误：在 for-each 内部调用 list.remove()，导致 ConcurrentModificationException
for (String s : list) {
    if (s.equals("b")) {
        list.remove(s);  // ❌ 直接修改集合结构，破坏迭代器内部计数器
    }
}
```

**正确写法 1：使用 Iterator 的 remove() 方法**

```java
Iterator<String> it = list.iterator();
while (it.hasNext()) {
    String s = it.next();
    if (s.equals("b")) {
        it.remove();   // ✅ 通过迭代器自身删除，会同步更新内部计数器
    }
}
```

**正确写法 2：使用 Java 8+ 的 removeIf()**

```java
list.removeIf(s -> s.equals("b"));  // ✅ 底层安全处理，推荐现代写法
```

**正确写法 3：先收集，再删除**

```java
List<String> toRemove = new ArrayList<>();
for (String s : list) {
    if (s.equals("b")) toRemove.add(s);
}
list.removeAll(toRemove);  // ✅ 遍历结束后再修改
```

**关键点拆解：**
- `ArrayList` 内部维护一个 `modCount`（修改次数计数器），每次结构性修改（`add`/`remove`）都会递增。迭代器创建时记录当前 `modCount`，每次 `next()` 调用都会比对，若不一致则抛出 `ConcurrentModificationException`。
- `it.remove()` 是**唯一**在迭代过程中安全删除的方式，因为它会同步更新 `expectedModCount`。

---

### 实践任务 4：二叉树中序遍历 Iterator

**目标**：用栈实现二叉搜索树的中序遍历迭代器（面试高频题，体现迭代器替代递归的精髓）。

**核心代码实现：**

```java
import java.util.*;

public class BSTIterator implements Iterator<Integer> {
    private Deque<TreeNode> stack = new ArrayDeque<>();

    public BSTIterator(TreeNode root) {
        pushLeft(root);  // 初始化：将最左路径全部压栈
    }

    // 将从 node 开始的所有左子节点压栈（中序遍历：左→根→右）
    private void pushLeft(TreeNode node) {
        while (node != null) {
            stack.push(node);
            node = node.left;
        }
    }

    @Override
    public boolean hasNext() {
        return !stack.isEmpty();
    }

    @Override
    public Integer next() {
        if (!hasNext()) throw new NoSuchElementException();
        TreeNode node = stack.pop();       // 弹出当前节点（最小未访问节点）
        pushLeft(node.right);              // 将右子树的左路径压栈，为下次访问做准备
        return node.val;
    }
}

class TreeNode {
    int val;
    TreeNode left, right;
    TreeNode(int val) { this.val = val; }
}
```

**关键点拆解：**
- 中序遍历顺序：左子树 → 根 → 右子树。用栈模拟：首先把整条最左路径压栈，弹出时处理该节点，然后对其右子树重复"压最左路径"操作。
- 时间复杂度：`next()` 均摊 O(1)，`hasNext()` O(1)，空间复杂度 O(h)（h = 树高）。
- 这是将递归中序遍历"拉平"为线性迭代的经典技巧，是 Composite Iterator 思想在树结构上的体现。

---

## 🔍 3. 核心 API 与语法字典

| 方法/接口/类 | 所在包 | 作用说明 |
|---|---|---|
| `Iterable<T>` | `java.lang` | 使类支持 for-each 的核心接口；需实现 `iterator()` 方法 |
| `Iterator<E>` | `java.util` | 迭代器接口；核心方法 `hasNext()`, `next()`, `remove()` |
| `iterator()` | `Iterable<T>` | 工厂方法，返回新的 `Iterator` 实例，每次调用得到独立游标 |
| `hasNext()` | `Iterator<E>` | 检查是否还有元素；不移动游标，可安全多次调用 |
| `next()` | `Iterator<E>` | 返回下一个元素并将内部游标向前推进一位 |
| `remove()` | `Iterator<E>` | 移除 `next()` 最后返回的元素；遍历中唯一安全的删除方式 |
| `ListIterator<E>` | `java.util` | `Iterator` 的子接口，支持双向遍历（`hasPrevious()`, `previous()`）和 `set()`/`add()` |
| `list.listIterator()` | `List<E>` | 获取 `ListIterator`，从头开始 |
| `list.listIterator(int index)` | `List<E>` | 获取从指定下标开始的 `ListIterator` |
| `Collections.emptyIterator()` | `java.util.Collections` | 返回空迭代器（永远 `hasNext()=false`），用于 Null Iterator 模式 |
| `ConcurrentModificationException` | `java.util` | 迭代过程中直接修改集合结构时抛出（fail-fast 机制） |
| `NoSuchElementException` | `java.util` | `next()` 在没有更多元素时必须抛出此异常 |
| `UnsupportedOperationException` | `java.lang` | `remove()` 的默认实现抛出此异常（只读迭代器标准行为） |
| `Deque<E>` | `java.util` | 双端队列，用作迭代器内部栈（比 `Stack` 类更推荐）；`push()`/`pop()`/`peek()` |
| `ArrayDeque<E>` | `java.util` | `Deque` 的数组实现，性能优于 `LinkedList`，无锁，推荐使用 |
| `removeIf(Predicate<T>)` | `Collection<E>` | Java 8+：安全地在遍历同时删除满足条件的元素 |
| `for (T item : collection)` | Java 语法 | 增强型 for 循环（for-each）；编译器自动展开为 Iterator 调用 |
| `modCount` | `AbstractList` 字段 | 结构修改计数器，驱动 fail-fast 机制（ArrayList/LinkedList 内部使用） |

---

## ⚠️ 4. 魔鬼细节与避坑指南

- **细节 1：`Iterable` 在 `java.lang`，`Iterator` 在 `java.util`**
  两者在不同包。`Iterable` 因为与语言核心（for-each）深度集成，所以放在 `java.lang`（无需 import）。`Iterator` 是集合框架的一部分，在 `java.util`，**必须手动 import**。忘记 import 导致的 `Symbol not found` 错误是初学者常见问题。

- **细节 2：`next()` 必须在 `hasNext()` 返回 true 后才能调用**
  调用 `hasNext()` 不会消耗元素，但调用 `next()` 会。永远不要在没有检查 `hasNext()` 的情况下直接调用 `next()`，否则在集合末尾会抛 `NoSuchElementException`。

- **细节 3：for-each 不能在遍历中删除元素（用集合方法）**
  在 `for (T item : collection)` 循环体内调用 `collection.remove(item)` 会立即抛出 `ConcurrentModificationException`（fail-fast）。必须改用 `iterator.remove()` 或 `collection.removeIf()`。

- **细节 4：每次 for-each 都会调用 `iterator()` 创建新对象**
  同一个集合对象调用两次 for-each，得到的是两个独立的 `Iterator` 实例，游标互不影响。但如果 `iterator()` 实现有缺陷（如直接返回 `this` 而不是新对象），则第二次遍历时游标已在末尾，什么也遍历不到。

- **细节 5：实现 `remove()` 时的状态约束**
  `Iterator.remove()` 要求：在调用 `remove()` 前，必须先调用过一次 `next()`（或 `previous()`）；连续调用两次 `remove()` 而中间没有 `next()` 调用，应抛出 `IllegalStateException`。自定义迭代器需要用 boolean 标志（如 `canRemove`）追踪这一状态。

- **细节 6：泛型类型参数必须是引用类型**
  `Iterator<int>` 不合法，必须写 `Iterator<Integer>`。Java 泛型不支持基本类型（类型擦除限制）。for-each 中赋值给 `int` 变量会自动拆箱，正常工作，但有轻微性能开销。

- **细节 7：不要用 `Stack` 类，用 `Deque`**
  `java.util.Stack` 是遗留类，继承自 `Vector`（线程同步，每次操作获取锁），性能差。推荐用 `Deque<E>` 接口 + `ArrayDeque<E>` 实现作为栈（`push = addFirst`, `pop = removeFirst`, `peek = peekFirst`）。

- **细节 8：内部类迭代器中，`static` 与非 `static` 的选择**
  - 如果迭代器**需要访问**外部集合类的实例字段（如 `size`, `data[]`），用**非 static 内部类**（持有外部类引用）。
  - 如果迭代器在构造时把所有需要的数据通过构造参数传入（不需要持续访问外部类），可以用 `static` 内部类（更省内存，无隐式外部类引用）。
  - 大多数自定义迭代器使用非 static 内部类，因为需要持续读取集合的最新 `size`。

- **细节 9：Composite 树遍历时修改结构同样危险**
  在 `CompositeIterator` 遍历树的过程中，如果同时向树中添加或删除节点，会导致迭代行为不确定（可能漏遍历、重复遍历或抛异常）。树形结构没有 `modCount` 保护，需要程序员自行保证遍历期间结构不变。

- **细节 10：`for-each` 不保留下标信息**
  使用 for-each 无法直接获取当前元素的索引。如果遍历时需要下标，应使用传统 `for (int i = 0; i < list.size(); i++)` 或 `ListIterator`（有 `nextIndex()`），或在循环外维护计数器。
