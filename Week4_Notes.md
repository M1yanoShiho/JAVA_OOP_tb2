# Week 4: MVC Pattern, Java Collections, Generics & OXO Game

## 🎯 1. 核心理论深挖 (Lecture & Slides 深度解析)

---

### 1.1 Model-View-Controller (MVC) 设计模式

**是什么**：MVC 是一种广泛应用于交互式系统开发的**结构性约定（structural convention）**，将程序分解为三个职责完全独立的层次，从而实现关注点分离（Separation of Concerns）。

**三层结构**：

```
          ┌─────────────────────┐
          │        Model        │
          │  Data, logic,       │
          │  business rules     │
          └─────────┬───────────┘
                    │ (state change)
          ┌─────────▼───────────┐
          │       Domain        │◄───────────────────┐
          │  (core data/state)  │                    │
          └────┬────────────────┘                    │
       ┌───────▼───────┐              ┌──────────────┴──────┐
       │ Rendering     │              │  Event Handling      │
       │ Logic         │─────────────►│  Logic               │
       │ (View端渲染)  │              │  (Controller端处理)  │
       └───────────────┘              └─────────────────────┘
               │                               ▲
               ▼                               │
          ┌─────────────────────┐    ┌────────────────────────┐
          │       Display       │    │      Controller        │
          │  User interface,    │    │  keystrokes, mouse     │
          │  text, checkboxes   │    │  movement and clicks   │
          └─────────────────────┘    └────────────────────────┘
```

**Model（模型）**：
- 包含程序的**核心数据结构**、**业务逻辑**和**规则**（Domain）
- 是程序状态的唯一真相来源（Single Source of Truth）
- 完全不知道 View 和 Controller 的存在，独立可测
- 在 OXO 中：`OXOModel` — 棋盘状态、玩家列表、当前玩家、胜负状态

**View（视图）**：
- 负责**渲染逻辑**（Rendering Logic）和**展示**（Display）
- 将 Model 中的数据转化为用户界面（文本、图形、复选框等）
- 只读 Model，**不写入** Model
- 在 OXO 中：`OXOView` — 已提供，任何对 `OXOModel` 状态的改动会自动被 View 重新渲染

**Controller（控制器）**：
- 负责**事件处理逻辑**（Event Handling Logic）
- 响应用户输入（键盘、鼠标），将其转换为对 Model 的操作指令
- **不直接操作 View**，只操作 Model；View 会自动刷新
- 在 OXO 中：`OXOController` — 学生需要实现的核心类

**MVC 的核心优势**：
- **可测试性**：Model 和 Controller 可以在没有 GUI 的情况下通过 JUnit 自动测试
- **可替换性**：可以将 GUI View 换成命令行 View，不需要修改 Model
- **关注点清晰**：每一层只做自己的事，修改一层不会破坏其他层

**OXO 中的关键约束（来自 Workbook）**：
- 所有游戏状态**必须**存储在 `OXOModel` 中，**不能**在 `OXOController` 中存储状态
- 不需要也不应该直接操作 `OXOView`
- 不能修改 `OXOView` 和 `OXOGame` 类
- 可以修改 `OXOController` 和 `OXOModel` 的方法，但**不能更改现有方法的签名**

---

### 1.2 Java Collections Framework (JCF)

**是什么**：Collection 是一个**容器**，将多个元素组织成一个单元。Java Collections Framework (JCF) 是 Java 标准库中最重要的框架之一，提供高性能的数据结构实现。

**JCF 的两大设计特点**：
1. **泛型（Generics）**：集合类使用类型参数（`<E>`、`<K,V>`）实现类型灵活性，同时保证编译时的类型检查
2. **多态结构（Polymorphically structured）**：相同的方法（如 `add()`、`remove()`）适用于不同类型的集合

**JCF 核心接口层次**（接口继承树，从顶到底）：

```
Iterable<T>
    └── Collection<E>
            ├── Set<E>
            │      └── SortedSet<E>
            │              └── TreeSet<E>
            │      └── HashSet<E>
            │              └── LinkedHashSet<E>
            │
            ├── List<E>
            │      ├── ArrayList<E>
            │      ├── LinkedList<E>
            │      └── Vector<E>
            │
            └── Queue<E>
                   ├── PriorityQueue<E>
                   └── BlockingQueue<E>
                          └── ...

Map<K,V>  (独立分支，不继承 Collection)
    ├── HashMap<K,V>
    ├── LinkedHashMap<K,V>
    ├── TreeMap<K,V>  (实现 SortedMap<K,V>)
    └── Hashtable<K,V>
```

**三大核心接口对比**：

| 接口 | 特点 | 典型实现 | 允许重复 | 有序 |
|---|---|---|---|---|
| `Set<E>` | 无重复元素 | `HashSet`, `TreeSet` | 否 | 否（TreeSet按自然序） |
| `List<E>` | 有索引的有序序列 | `ArrayList`, `LinkedList` | 是 | 是（插入顺序） |
| `Queue<E>` | FIFO 队列 | `LinkedList`, `PriorityQueue` | 是 | FIFO |
| `Map<K,V>` | 键值对（key唯一） | `HashMap`, `TreeMap` | 值可重复，键不能 | 否（TreeMap按键序） |

---

### 1.3 List\<T\> 接口与 ArrayList

**List\<T\>** 是最常用的集合接口，代表一个有索引的有序序列，允许重复元素。`ArrayList<T>` 是其最常用实现，底层基于动态数组（可自动扩容）。

**核心 API（List\<E\> 接口方法）**：

| 方法 | 说明 |
|---|---|
| `boolean add(E e)` | 在末尾添加元素 |
| `void add(int index, E e)` | 在指定位置插入元素，后续元素右移 |
| `boolean addAll(int index, Collection<E> c)` | 在指定位置插入集合中的所有元素 |
| `E get(int index)` | 获取指定位置的元素 |
| `E set(int index, E e)` | 替换指定位置的元素，返回旧元素 |
| `E remove(int index)` | 移除并返回指定位置的元素 |
| `boolean contains(Object o)` | 是否包含该元素（使用 `equals()` 比较） |
| `boolean containsAll(Collection c)` | 是否包含集合中的所有元素 |
| `int indexOf(Object o)` | 首次出现的索引（不存在返回 -1） |
| `int lastIndexOf(Object o)` | 最后一次出现的索引 |
| `int size()` | 元素个数 |
| `boolean isEmpty()` | 是否为空 |
| `void clear()` | 清空所有元素 |
| `List<E> subList(int from, int to)` | 返回子列表视图（左闭右开） |
| `Iterator<E> iterator()` | 获取迭代器 |

**完整使用示例（来自 Lecture Slides）**：

```java
import java.util.*;   // 导入 JCF 所需包，不能省略！

class ListWorld {
    // 接受 List<Robot> 接口类型参数，而非具体实现类型 → 多态使用
    static void printList(List<Robot> list) {
        System.out.print("List is:");
        for (Robot robot : list) {           // for-each 遍历集合
            System.out.print(robot.name + ',');
        }
        System.out.println("");
    }

    public static void main(String args[]) {
        // 创建 ArrayList 对象，使用 List<Robot> 接口类型引用
        // <> 是"钻石运算符"（diamond operator），编译器自动类型推断
        List<Robot> list = new ArrayList<>();

        Robot c3po = new Robot("C3PO");
        list.add(c3po);                          // 末尾添加 C3PO
        list.add(new CarrierRobot());            // 末尾添加 CarrierRobot
        printList(list);  // → List is:C3PO,Standard Model,

        list.add(1, new Robot("C4PO"));          // 在索引 1 处插入 C4PO
        printList(list);  // → List is:C3PO,C4PO,Standard Model,

        Robot removed = list.remove(2);          // 移除索引 2 的元素（CarrierRobot）
        System.out.println("Removed:" + removed.name);  // → Removed:Standard Model
        printList(list);  // → List is:C3PO,C4PO,

        System.out.println("C3PO in list?: " + list.contains(c3po));  // → true

        list.addAll(0, list);   // 将 list 自身的所有元素插入到索引 0 处
        printList(list);  // → List is:C3PO,C4PO,C3PO,C4PO,
    }
}
```

**数组 vs ArrayList 对比**：

| 特性 | 数组 `T[]` | `ArrayList<T>` |
|---|---|---|
| 大小 | 固定（创建后不可变） | 动态（自动扩容） |
| 访问语法 | `arr[i]` | `list.get(i)` |
| 写入语法 | `arr[i] = val` | `list.set(i, val)` |
| 长度 | `arr.length`（属性） | `list.size()`（方法） |
| 泛型支持 | 有限（raw array） | 完整泛型 |
| 存储基本类型 | 可以（`int[]`） | 不可以，需自动装箱（`Integer`） |

---

### 1.4 泛型 (Generics)

**是什么**：泛型允许我们在定义类、接口或方法时使用**类型参数**（Type Parameters），在使用时才指定具体类型。核心目的：**在保持代码通用性的同时，将类型检查提前到编译期**。

**类型参数命名惯例**：
- `E` — Element，集合中的元素类型（`List<E>`）
- `T` — Type，通用类型参数
- `K` — Key，`Map` 的键类型（`Map<K,V>`）
- `V` — Value，`Map` 的值类型
- `N` — Number

**钻石运算符（Diamond Operator `<>`）**：
```java
// Java 7+ 支持类型推断：右侧的 <> 由编译器根据左侧类型自动推断
List<Robot> list = new ArrayList<>();   // ← 正确，编译器推断出 ArrayList<Robot>
List<Robot> list = new ArrayList<Robot>();  // ← 也正确，但冗余
```

**泛型的类型安全优势**：
```java
// 无泛型时（Object 类型）：编译期无法检查类型，运行时才出错
List rawList = new ArrayList();
rawList.add("hello");
rawList.add(42);
Robot r = (Robot) rawList.get(0);  // 运行时 ClassCastException！

// 使用泛型后：编译期即报错
List<Robot> typedList = new ArrayList<>();
typedList.add("hello");  // ← 编译错误！类型不匹配
Robot r = typedList.get(0);  // 无需转型，类型已知
```

---

### 1.5 接口实战 — Object Stack 案例

**栈（Stack）数据结构**：
- `push(x)`：将元素 x 压入栈顶
- `pop()`：移除并返回栈顶元素
- `peek()`：获取栈顶元素的引用，但不移除
- `empty()`：检查栈是否为空

**接口定义（行为契约）**：
```java
interface ObjectStack {
    void push(Object x);    // 压栈
    Object pop();           // 出栈（移除并返回栈顶）
    Object peek();          // 查看栈顶（不移除）
    boolean empty();        // 是否为空
}
```

**数组实现（一种具体实现）**：
```java
class ArrayObjectStack implements ObjectStack {
    Object[] stack;  // 底层存储 Object 类型：Object 是所有类的超类，可存放任意对象（含混合类型）
    int size;        // 当前已存放的元素数量（栈顶下标 = size - 1）
    int N;           // 容量上限

    ArrayObjectStack() {
        N = 100;
        stack = new Object[N];
        size = 0;
    }

    public void push(Object x) {
        assert (size < 100);     // 断言：前置条件检查 —— 栈未满才能压栈
        stack[size] = x;
        size = size + 1;
    }

    public Object pop() {
        assert (size > 0);       // 断言：前置条件检查 —— 栈非空才能出栈
        Object result = stack[size - 1];
        size = size - 1;
        return result;
    }

    public Object peek() {
        assert (size > 0);       // 断言：前置条件检查
        Object result = stack[size - 1];
        return result;           // 注意：不修改 size，只读取栈顶
    }

    public boolean empty() {
        return (size == 0);
    }
}
```

**向下转型使用 ObjectStack**：
```java
class StackWorld {
    public static void main(String[] args) {
        // 通过接口引用使用：ObjectStack 类型，实际对象是 ArrayObjectStack
        ObjectStack oStack = new ArrayObjectStack();

        oStack.push(new Robot("C3PO"));
        oStack.push(new TranslationRobot("a"));
        oStack.push(new CarrierRobot());
        // oStack.push(new Dog()); // 如果 push 了 Dog，后面 cast 到 Robot 就会 ClassCastException！

        // pop() 返回 Object，需要向下转型才能访问 Robot 特有的属性
        System.out.println(((Robot) oStack.pop()).name);    // CarrierRobot（后进先出）
        System.out.println(((Robot) oStack.pop()).name);    // TranslationRobot
        System.out.println(((Robot) oStack.peek()).name);   // C3PO（peek 不移除）
    }
}
```

---

### 1.6 断言 (Assertions)

**是什么**：`assert` 关键字用于在代码中声明前置条件（preconditions）或不变式（invariants），帮助在开发阶段发现逻辑错误。

**语法**：
```java
assert condition;                     // 若 condition 为 false，抛出 AssertionError
assert condition : "error message";   // 带错误信息的版本
```

**重要特性**：
- 断言在**运行时默认被禁用**！需要用 JVM 参数 `-ea`（enable assertions）启用
- 断言失败抛出的是 `AssertionError`，不是 `Exception`
- 断言只用于开发调试，**不应**在生产代码中依赖断言来处理正常错误

---

### 1.7 OXO 游戏架构深析

**项目中的 MVC 角色分配**：

```
OXOGame（入口）
    │
    ├── OXOModel（Model）    ← 你需要理解并调用其 API
    ├── OXOView（View）      ← 已提供，不要修改，会自动跟随 Model 刷新
    └── OXOController（Controller）← 你需要实现的核心
```

**OXOModel 的完整状态**：
```java
public class OXOModel implements Serializable {
    private OXOPlayer[][] cells;         // 棋盘：二维数组，每格存放"拥有者"(Player)或 null
    private OXOPlayer[] players;         // 玩家数组（标准游戏2个玩家）
    private int currentPlayerNumber;     // 当前轮到哪个玩家（索引）
    private OXOPlayer winner;            // 胜利者（null = 还没结束）
    private boolean gameDrawn;           // 是否平局
    private int winThreshold;            // 获胜所需连续棋子数（标准 3x3 游戏中是 3）

    public OXOModel(int numberOfRows, int numberOfColumns, int winThresh) {
        winThreshold = winThresh;
        cells = new OXOPlayer[numberOfRows][numberOfColumns];
        players = new OXOPlayer[2];
    }
    // ... getter/setter 方法见 API 字典
}
```

**OXOPlayer 的结构**：
```java
public class OXOPlayer implements Serializable {
    private char letter;   // 玩家标识字符（'X' 或 'O'）

    public OXOPlayer(char playingLetter) { letter = playingLetter; }
    public char getPlayingLetter() { return letter; }
    public void setPlayingLetter(char letter) { this.letter = letter; }
}
```

**OXOController 的方法骨架（待实现）**：
```java
public class OXOController implements Serializable {
    private OXOModel gameModel;

    public OXOController(OXOModel model) { gameModel = model; }

    public void handleIncomingCommand(String command) throws OXOMoveException { /* 实现命令解析 */ }
    public void addRow()    { /* 增加一行 */ }
    public void removeRow() { /* 减少一行 */ }
    public void addColumn()    { /* 增加一列 */ }
    public void removeColumn() { /* 减少一列 */ }
    public void increaseWinThreshold() { /* 增加获胜连子数 */ }
    public void decreaseWinThreshold() { /* 减少获胜连子数 */ }
    public void reset() { /* ESC 键重置 */ }
}
```

---

## 💻 2. 核心代码剖析 (Workbook 实践复盘)

---

### 实践任务 1：实现 handleIncomingCommand（Task 3）

**目标**：解析玩家输入的字符串命令（如 `"b2"` 或 `"B2"`）并更新棋盘状态。

**输入格式**：行字母（a-i）+ 列数字（1-9），大小写不敏感。例如 `"b2"` = 第二行第二列（索引 `[1][1]`）。

```java
public void handleIncomingCommand(String command) throws OXOMoveException {
    // Step 1: 解析命令字符串
    char rowChar = Character.toLowerCase(command.charAt(0));  // 转小写，统一处理
    char colChar = command.charAt(1);

    // Step 2: 转换为数组下标（a=0, b=1, c=2, ...）
    int row = rowChar - 'a';          // 字符减法：'b' - 'a' = 1
    int col = colChar - '1';          // 字符减法：'2' - '1' = 1

    // Step 3: 找出当前玩家
    int currentPlayerNum = gameModel.getCurrentPlayerNumber();
    OXOPlayer currentPlayer = gameModel.getPlayerByNumber(currentPlayerNum);

    // Step 4: 在 Model 中标记格子归属
    gameModel.setCellOwner(row, col, currentPlayer);

    // Step 5: 切换到下一个玩家（循环：最后一个玩家之后回到第一个）
    int nextPlayer = (currentPlayerNum + 1) % gameModel.getNumberOfPlayers();
    gameModel.setCurrentPlayerNumber(nextPlayer);
}
```

**关键点拆解**：
- `'b' - 'a' = 1`：利用 Java `char` 类型的算术特性做字符到下标的映射
- `% gameModel.getNumberOfPlayers()`：取模运算实现玩家轮转，自动支持 2 个以上玩家
- 所有状态更改通过 `gameModel` 的 setter 完成，**不在 Controller 中存储任何状态**

---

### 实践任务 2：重置游戏（Task 3 — reset）

**目标**：按 ESC 键后清空所有格子并重置游戏状态。

```java
public void reset() {
    // 清空所有格子（设置为 null = 无人占有）
    for (int row = 0; row < gameModel.getNumberOfRows(); row++) {
        for (int col = 0; col < gameModel.getNumberOfColumns(); col++) {
            gameModel.setCellOwner(row, col, null);
        }
    }
    // 重置游戏结果状态
    gameModel.setWinner(null);
    gameModel.setGameDrawn(false);
    gameModel.setCurrentPlayerNumber(0);   // 回到第一个玩家
    // 注意：不改变棋盘大小（Workbook 明确要求）
}
```

---

### 实践任务 3：用 ArrayList 实现动态棋盘（Task 4）

**目标**：将 `OXOModel` 中的 `OXOPlayer[][] cells` 从固定大小的二维数组改为可动态调整的 `ArrayList`。

```java
import java.util.ArrayList;

public class OXOModel implements Serializable {
    // 将原来的 OXOPlayer[][] cells 替换为 ArrayList 嵌套结构
    // 外层 List：行列表；内层 List：每行的格子列表
    private ArrayList<ArrayList<OXOPlayer>> cells;

    public OXOModel(int numberOfRows, int numberOfColumns, int winThresh) {
        winThreshold = winThresh;
        players = new OXOPlayer[2];

        // 初始化 ArrayList 结构
        cells = new ArrayList<>();
        for (int row = 0; row < numberOfRows; row++) {
            ArrayList<OXOPlayer> newRow = new ArrayList<>();
            for (int col = 0; col < numberOfColumns; col++) {
                newRow.add(null);   // 每个格子初始为 null（无人占有）
            }
            cells.add(newRow);
        }
    }

    public int getNumberOfRows()    { return cells.size(); }
    public int getNumberOfColumns() { return cells.get(0).size(); }

    // getter/setter 从下标访问改为 List.get()
    public OXOPlayer getCellOwner(int row, int col) {
        return cells.get(row).get(col);
    }
    public void setCellOwner(int row, int col, OXOPlayer player) {
        cells.get(row).set(col, player);
    }

    // 动态添加/删除行列
    public void addRow() {
        ArrayList<OXOPlayer> newRow = new ArrayList<>();
        for (int col = 0; col < getNumberOfColumns(); col++) {
            newRow.add(null);     // 新行的每个格子初始为空
        }
        cells.add(newRow);        // 在末尾添加新行
    }

    public void removeRow() {
        if (cells.size() > 3) {   // 最小棋盘 3x3，不能再缩小
            cells.remove(cells.size() - 1);  // 移除最后一行
        }
    }

    public void addColumn() {
        for (ArrayList<OXOPlayer> row : cells) {
            row.add(null);         // 每行末尾添加一个空格子
        }
    }

    public void removeColumn() {
        if (getNumberOfColumns() > 3) {
            for (ArrayList<OXOPlayer> row : cells) {
                row.remove(row.size() - 1);   // 每行移除最后一个格子
            }
        }
    }
}
```

**关键点拆解**：
- `ArrayList<ArrayList<OXOPlayer>>` — 嵌套泛型：外层是行的列表，内层是每行中格子的列表
- 必须 `import java.util.ArrayList;` 或 `import java.util.*;`
- 新行新列的格子必须初始化为 `null`（而非不添加），因为 `getCellOwner` 需要通过索引访问
- Board 约束：最小 3x3，最大 9x9（在 Controller 的 addRow/removeRow 等方法中执行边界检查）

---

### 实践任务 4：在 Controller 中实现动态大小控制（Task 4）

```java
public void addRow() {
    // 边界检查：最大 9x9
    if (gameModel.getNumberOfRows() < 9 && gameModel.getWinner() == null && !gameModel.isGameDrawn()) {
        gameModel.addRow();
    }
}

public void removeRow() {
    int rows = gameModel.getNumberOfRows();
    // 边界检查：最小 3x3；且最后一行不为空时不能删除
    if (rows > 3 && isLastRowEmpty() && gameModel.getWinner() == null) {
        gameModel.removeRow();
    }
}

private boolean isLastRowEmpty() {
    int lastRow = gameModel.getNumberOfRows() - 1;
    for (int col = 0; col < gameModel.getNumberOfColumns(); col++) {
        if (gameModel.getCellOwner(lastRow, col) != null) return false;
    }
    return true;
}
// addColumn / removeColumn 对称实现（省略，逻辑相同）
```

---

### 实践任务 5：胜负检测（Task 5）

**目标**：每次落子后检测水平、垂直、两条对角线方向的连续棋子数。

```java
// 在 handleIncomingCommand 末尾，切换玩家之前调用：
private void checkWin(OXOPlayer player) {
    int threshold = gameModel.getWinThreshold();
    int rows = gameModel.getNumberOfRows();
    int cols = gameModel.getNumberOfColumns();

    // 水平检测
    for (int r = 0; r < rows; r++) {
        if (countConsecutive(player, r, 0, 0, 1) >= threshold) {
            gameModel.setWinner(player); return;
        }
    }
    // 垂直检测
    for (int c = 0; c < cols; c++) {
        if (countConsecutive(player, 0, c, 1, 0) >= threshold) {
            gameModel.setWinner(player); return;
        }
    }
    // 主对角线（左上→右下）检测
    for (int r = 0; r < rows; r++) {
        if (countConsecutive(player, r, 0, 1, 1) >= threshold) {
            gameModel.setWinner(player); return;
        }
    }
    for (int c = 1; c < cols; c++) {  // 从第一行的各列出发
        if (countConsecutive(player, 0, c, 1, 1) >= threshold) {
            gameModel.setWinner(player); return;
        }
    }
    // 反对角线（右上→左下）检测（对称逻辑，省略）

    // 检测平局：所有格子都已被占用且无胜者
    if (gameModel.getWinner() == null) {
        boolean allFilled = true;
        outer:
        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                if (gameModel.getCellOwner(r, c) == null) { allFilled = false; break outer; }
            }
        }
        if (allFilled) gameModel.setGameDrawn(true);
    }
}

// 从 (startRow, startCol) 出发，沿 (dr, dc) 方向统计连续 player 棋子数
private int countConsecutive(OXOPlayer player, int startRow, int startCol, int dr, int dc) {
    int maxCount = 0, count = 0;
    int r = startRow, c = startCol;
    while (r >= 0 && r < gameModel.getNumberOfRows() && c >= 0 && c < gameModel.getNumberOfColumns()) {
        if (gameModel.getCellOwner(r, c) == player) {
            count++;
            maxCount = Math.max(maxCount, count);
        } else {
            count = 0;
        }
        r += dr; c += dc;
    }
    return maxCount;
}
```

---

### 实践任务 6：JUnit 自动化测试（Task 6）

**目标**：不依赖 GUI，通过代码自动化地验证游戏逻辑。

```java
import static org.junit.jupiter.api.Assertions.*;
import edu.uob.OXOMoveException.*;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

class ExampleControllerTests {
    private OXOModel model;
    private OXOController controller;

    // @BeforeEach：每个 @Test 方法执行前都会先执行此方法，提供干净的初始状态
    @BeforeEach
    void setup() {
        model = new OXOModel(3, 3, 3);        // 3x3 棋盘，3子连珠获胜
        model.addPlayer(new OXOPlayer('X'));
        model.addPlayer(new OXOPlayer('O'));
        controller = new OXOController(model);
    }

    @Test
    void testBasicMoveTaking() throws OXOMoveException {
        OXOPlayer firstMovingPlayer = model.getPlayerByNumber(model.getCurrentPlayerNumber());
        controller.handleIncomingCommand("a1");
        assertEquals(firstMovingPlayer, model.getCellOwner(0, 0), "Cell a1 wasn't claimed by the first player");
    }

    @Test
    void testBasicWin() throws OXOMoveException {
        OXOPlayer firstMovingPlayer = model.getPlayerByNumber(model.getCurrentPlayerNumber());
        controller.handleIncomingCommand("a1");  // X
        controller.handleIncomingCommand("b1");  // O
        controller.handleIncomingCommand("a2");  // X
        controller.handleIncomingCommand("b2");  // O
        controller.handleIncomingCommand("a3");  // X（a行连成3子）
        assertEquals(firstMovingPlayer, model.getWinner(), "Winner was expected to be X but wasn't");
    }

    // 测试异常：传入非法长度命令应抛出 InvalidIdentifierLengthException
    @Test
    void testInvalidIdentifierException() throws OXOMoveException {
        String failedMsg = "Controller failed to throw an InvalidIdentifierLengthException for command `abc123`";
        // assertThrows 检验 lambda 表达式执行时是否抛出指定类型的异常
        assertThrows(InvalidIdentifierLengthException.class,
            () -> controller.handleIncomingCommand("abc123"),
            failedMsg);
    }
}
```

**关键点拆解**：
- `@BeforeEach`：测试固件（Test Fixture）设置方法，在每个测试前运行，确保测试独立性
- `assertEquals(expected, actual, message)`：断言两值相等
- `assertThrows(ExceptionClass, () -> {...})`：断言代码块抛出指定异常
- `() ->` lambda 表达式：将代码块作为参数传递（Week 5 会详细讲解）
- 测试覆盖需包含：正常移动、水平赢、垂直赢、对角线赢、平局、非法输入、重复落子等

---

## 🔍 3. 核心 API 与语法字典

| 关键字 / API | 说明 |
|---|---|
| `import java.util.*;` | 导入 JCF 所需包（必须！不导入无法使用 ArrayList 等） |
| `List<T>` | 有序序列接口，允许重复元素 |
| `ArrayList<T>` | `List<T>` 的动态数组实现，最常用 |
| `new ArrayList<>()` | 钻石运算符：编译器自动类型推断 |
| `list.add(e)` | 末尾添加元素，返回 `true` |
| `list.add(index, e)` | 在指定位置插入，后续元素右移 |
| `list.get(index)` | 获取指定位置元素 |
| `list.set(index, e)` | 替换指定位置元素，返回旧值 |
| `list.remove(index)` | 移除并返回指定位置元素 |
| `list.contains(obj)` | 是否包含（用 `equals()` 比较），返回 `boolean` |
| `list.size()` | 元素个数（≠ `arr.length`） |
| `list.isEmpty()` | 是否为空 |
| `list.clear()` | 清空所有元素 |
| `list.addAll(index, collection)` | 批量插入集合元素 |
| `list.subList(from, to)` | 返回子列表视图（左闭右开） |
| `assert condition;` | 断言，默认运行时禁用，需 `-ea` JVM 参数启用 |
| `@BeforeEach` | JUnit 注解，每个 `@Test` 前执行 |
| `assertEquals(a, b, msg)` | JUnit 断言：a == b（对象用 `equals()`） |
| `assertThrows(ExClass, ()-> {...})` | JUnit 断言：代码块必须抛出指定类型异常 |
| `OXOModel.getCellOwner(row, col)` | 获取棋盘指定格子的拥有者（`OXOPlayer` 或 `null`） |
| `OXOModel.setCellOwner(row, col, player)` | 设置格子拥有者 |
| `OXOModel.getCurrentPlayerNumber()` | 获取当前玩家索引 |
| `OXOModel.setCurrentPlayerNumber(n)` | 设置当前玩家索引 |
| `OXOModel.getPlayerByNumber(n)` | 根据索引获取 `OXOPlayer` 对象 |
| `OXOModel.setWinner(player)` | 设置胜利者（传 `null` 表示清除） |
| `OXOModel.getWinner()` | 获取胜利者（未分出胜负时为 `null`） |
| `OXOModel.setGameDrawn(bool)` | 设置是否平局 |
| `OXOModel.isGameDrawn()` | 是否平局 |
| `OXOModel.getWinThreshold()` | 获取获胜所需连子数 |
| `OXOModel.getNumberOfRows()` | 获取棋盘行数 |
| `OXOModel.getNumberOfColumns()` | 获取棋盘列数 |
| `'b' - 'a'` | char 算术：字符差值，用于将行字母转换为行索引 |
| `Character.toLowerCase(ch)` | 将 `char` 转为小写，实现大小写不敏感输入 |
| `(n + 1) % total` | 取模实现循环轮转（玩家切换） |

---

## ⚠️ 4. 魔鬼细节与避坑指南

**细节 1：Controller 中绝对不能存储游戏状态**
所有状态（当前玩家、棋盘格子、胜负等）必须存储在 `OXOModel` 中。在 `OXOController` 中存储状态会导致序列化、重置等功能失效，且破坏 MVC 架构。

**细节 2：`import java.util.*;` 不能省略**
`ArrayList`、`List` 等类在 `java.util` 包中，不导入直接使用会导致编译错误。这是 JCF 使用的前提，每个使用集合的文件都需要导入。

**细节 3：`list.size()` 是方法（有括号），`arr.length` 是属性（无括号）**
极易混淆：`ArrayList.size()` 有括号，`array.length` 无括号。前者是方法调用，后者是属性访问。

**细节 4：嵌套 ArrayList 每一层都要单独初始化**
```java
ArrayList<ArrayList<OXOPlayer>> cells = new ArrayList<>();
// ← 此时 cells 为空，cells.get(0) 会抛 IndexOutOfBoundsException！
// 必须逐行 add，且每行内部也要逐格 add(null)
```

**细节 5：`list.remove(int index)` vs `list.remove(Object o)` 的二义性**
对于 `List<Integer>`，`list.remove(1)` 会调用 `remove(int index)`（移除索引 1 的元素），而非 `remove(Object o)（移除值为 1 的元素）。若要按值移除，需用 `list.remove(Integer.valueOf(1))`。

**细节 6：命令解析必须处理大小写**
玩家可以输入 `"B2"` 或 `"b2"`，都应被认为是合法的。必须调用 `Character.toLowerCase()` 或 `String.toLowerCase()` 统一处理。

**细节 7：胜负检测必须在切换玩家之前执行**
若在切换玩家之后再检测，`gameModel.getPlayerByNumber(currentPlayerNum)` 得到的是下一个玩家，导致胜利者记录错误。正确顺序：落子 → 胜负检测 → 切换玩家。

**细节 8：游戏结束后不应接受新命令**
赢了或平局之后，应在 `handleIncomingCommand` 开头检查 `getWinner() != null || isGameDrawn()`，如果是则直接返回，不处理后续输入。同样，棋盘大小不能在游戏结束后调整。

**细节 9：ObjectStack 使用 Object 类型的弊端**
`Object[]` 数组可以接受任意类型的对象（包括 `Dog`、`Robot`），如果混入了不兼容的类型再向下转型，运行时会 `ClassCastException`。这正是引入泛型 `Stack<T>` 的动机。

**细节 10：断言默认被 JVM 禁用**
```java
assert (size < 100);
```
在生产环境中，JVM 默认不执行这行代码（相当于注释）。如果你依赖 assert 来防止越界，在没有 `-ea` 的情况下这个检查根本不会运行。真正的错误处理应使用异常（`throw new IllegalArgumentException(...)`）。

**细节 11：@BeforeEach 创建的是全新对象，每个测试互不干扰**
每个 `@Test` 方法执行前，JUnit 都会重新调用 `@BeforeEach` 方法，创建新的 `model` 和 `controller`，确保测试间互相独立。这意味着一个测试的副作用（如修改了棋盘）不会影响下一个测试。

**细节 12：MVC 中 View 的更新是自动的**
在 OXO 项目中，不需要也不应该手动调用 View 的刷新方法。只要修改了 `OXOModel` 的状态，`OXOView` 会自动检测并重新渲染。这正是 MVC 模式的核心优势之一。

**细节 13：ArrayList 的 `remove(int index)` 会导致后续元素左移**
调用 `list.remove(0)` 后，原来索引 1 的元素会变成索引 0。在动态棋盘的实现中，移除行列时要注意不要在迭代中同时修改集合（会抛 `ConcurrentModificationException`），应先收集需要删除的项，再统一删除。
