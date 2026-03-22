# Week 5: Exceptions, Code Quality & OXO Extensions

## 🎯 1. 核心理论深挖 (Lecture & Slides 深度解析)

_(指令：不要只列出名词，必须详细解释"是什么"、"为什么"、"怎么用"。提取幻灯片和讲义中的所有重要定义和底层逻辑。)_

---

### 1.1 Java 异常机制 (Exception Mechanism) — 本质与设计哲学

**为什么需要异常？**

程序在运行时不可避免地会遇到"意外情况"——用户输入了非法字符、文件不存在、数组越界等。传统的错误处理方式是返回特殊值（如 `-1` 或 `null`），但这会导致：
- 调用者忘记检查返回值
- 正常逻辑与错误处理逻辑混杂在一起
- 错误信息无法在调用链中向上传播

Java 的**异常机制**（Exceptions）是语言本身内置的错误处理系统，它将错误作为**一类对象**来传播，强制调用者处理或声明。

**异常的本质：**
异常是一个 Java **对象**，继承自 `Throwable` 类。当错误发生时，Java 会**抛出（throw）**一个异常对象，该对象沿着调用栈向上传播，直到被某个 `catch` 块**捕获（catch）**。

---

### 1.2 异常类层次结构 (Exception Class Hierarchy)

```
Throwable
├── Error                    ← 严重系统错误，程序无法恢复（JVM崩溃等），不需要处理
│   ├── OutOfMemoryError
│   └── StackOverflowError
└── Exception                ← 应用程序级别的异常，程序可以恢复
    ├── RuntimeException     ← 非受检异常（Unchecked）：编译器不强制处理
    │   ├── NullPointerException
    │   ├── ArrayIndexOutOfBoundsException
    │   ├── ClassCastException
    │   └── IllegalArgumentException
    └── IOException          ← 受检异常（Checked）：编译器强制处理
        └── FileNotFoundException
```

**关键区分：Checked vs Unchecked**

| 类型 | 继承自 | 编译器行为 | 典型场景 |
|------|--------|------------|----------|
| **Checked Exception** | `Exception`（非 RuntimeException 分支） | **必须**用 `try-catch` 捕获或用 `throws` 声明，否则编译错误 | 文件IO、网络、数据库 |
| **Unchecked Exception** | `RuntimeException` | 可以不处理，编译通过 | 编程逻辑错误（空指针、数组越界） |
| **Error** | `Error` | 不需要处理 | JVM 级别崩溃 |

**设计原则**：如果一个异常是**程序员的编程错误**（如传入了 null），用 Unchecked；如果是**外部条件导致的**（如文件被删除），用 Checked。

---

### 1.3 异常的 throw / throws / try-catch-finally 完整语法

#### throw — 主动抛出异常

```java
// 实例化一个异常对象并抛出
throw new InvalidIdentifierLengthException(command.length(), RowOrColumn.ROW);
```

- `throw` 后面必须是一个 `Throwable` 的实例
- `throw` 语句之后的代码**不会执行**（类似 `return`）
- 方法执行立即终止，异常对象沿调用栈向上传播

#### throws — 方法签名中的声明

```java
// 告知调用者：此方法可能抛出这些 Checked Exception
public void handleIncomingCommand(String command) throws OXOMoveException {
    // ...
}
```

- `throws` 出现在方法签名的参数列表**之后**
- 对于 Checked Exception，方法必须要么捕获（`try-catch`），要么声明（`throws`）
- `throws` 可以声明多个异常类型，用逗号分隔：`throws IOException, SQLException`
- 声明父类异常可以覆盖所有子类：`throws OXOMoveException` 涵盖所有子类异常

#### try-catch-finally — 捕获与处理异常

```java
try {
    // 可能抛出异常的代码
    controller.handleIncomingCommand("zz9");
} catch (InvalidIdentifierLengthException e) {
    // 处理特定类型的异常
    System.out.println("命令长度无效: " + e.getMessage());
} catch (OXOMoveException e) {
    // 捕获所有其他 OXOMoveException 的子类
    System.out.println("移动无效: " + e.getMessage());
} finally {
    // 无论是否发生异常，都会执行（常用于资源清理）
    System.out.println("处理完毕");
}
```

**catch 块的顺序规则：**
- 必须从**最具体**（子类）到**最抽象**（父类）排列
- 如果父类 catch 在前，子类 catch 永远不会被触发，编译报错："exception has already been caught"

#### finally 的保证

- `finally` 块**几乎总是**执行，即使 `try` 或 `catch` 中有 `return`
- 唯一例外：`System.exit()` 调用或 JVM 崩溃
- 典型用途：关闭文件、释放数据库连接

---

### 1.4 自定义异常类 (Custom Exception Classes)

自定义异常应继承 `Exception`（Checked）或 `RuntimeException`（Unchecked）。

```java
// 自定义 Checked Exception 的最佳实践
public class OXOMoveException extends Exception {
    // 序列化ID（实现 Serializable 接口的要求）
    private static final long serialVersionUID = 1L;

    public OXOMoveException(String message) {
        super(message);  // 调用父类构造器，设置 getMessage() 的返回值
    }
}
```

**多个异常类存在于同一文件（OXO 课程的特殊设计）：**

Java 规定每个 public 类必须在同名文件中，但**非 public 类**可以在任意文件中，**内部类（inner class）**更是可以嵌套在任何类里。OXO 课程将所有移动异常定义为 `OXOMoveException` 的**静态内部类（static nested class）**，以保持文件整洁：

```java
public class OXOMoveException extends Exception {
    // 枚举：标记行还是列出了问题
    public enum RowOrColumn { ROW, COLUMN }

    // 静态内部异常类 1
    public static class InvalidIdentifierLengthException extends OXOMoveException {
        public InvalidIdentifierLengthException(int length) {
            super("标识符长度无效：" + length + "（应为2）");
        }
    }

    // 静态内部异常类 2
    public static class InvalidIdentifierCharacterException extends OXOMoveException {
        public InvalidIdentifierCharacterException(RowOrColumn r, char ch) {
            super("字符'" + ch + "'在" + r + "位置无效");
        }
    }

    // 静态内部异常类 3
    public static class OutsideCellRangeException extends OXOMoveException {
        public OutsideCellRangeException(RowOrColumn r, int val) {
            super(r + "值" + val + "超出棋盘范围");
        }
    }

    // 静态内部异常类 4
    public static class CellAlreadyTakenException extends OXOMoveException {
        public CellAlreadyTakenException(int row, int col) {
            super("单元格(" + row + "," + col + ")已被占用");
        }
    }
}
```

**静态内部类（static nested class）的含义：**
- `static` 意味着该内部类**不持有**外部类实例的引用，可以独立实例化
- 访问方式：`OXOMoveException.InvalidIdentifierLengthException`
- 导入方式：`import edu.uob.OXOMoveException.*;` 导入所有静态成员

---

### 1.5 OXO 移动异常的优先级顺序（Precedence Rules）

当用户输入无效命令时，同一个命令可能满足多个错误条件。**必须按以下顺序检查**（优先级从高到低）：

```
优先级 1: InvalidIdentifierLengthException  — 命令长度 ≠ 2
优先级 2: InvalidIdentifierCharacterException — 行不是字母 / 列不是数字
优先级 3: OutsideCellRangeException          — 有效格式但超出棋盘范围
优先级 4: CellAlreadyTakenException          — 格子已被占用
```

**为什么顺序很重要（具体例子）：**

命令 `"aa1"` 同时满足：
- 长度 = 3，触发 `InvalidIdentifierLengthException`（优先级1）
- 列字符 '1' 是数字（无错误）

→ 应该抛出 `InvalidIdentifierLengthException`，因为它优先级最高。

---

### 1.6 代码质量 (Code Quality) — 讲义核心主题

**什么是高质量代码？**

高质量代码不仅要**正确运行**，还要：
1. **可读性（Readability）**：他人（或未来的你）能快速理解
2. **可维护性（Maintainability）**：修改某处不会意外破坏其他地方
3. **健壮性（Robustness）**：面对异常输入不崩溃
4. **可测试性（Testability）**：可以被自动化测试覆盖

**命名规范（Java 约定）：**

| 元素 | 规范 | 示例 |
|------|------|------|
| 类名 | UpperCamelCase | `OXOController`, `ArrayList` |
| 方法名 | lowerCamelCase | `handleIncomingCommand`, `getWinner` |
| 变量名 | lowerCamelCase | `currentPlayerNumber`, `winThreshold` |
| 常量 | UPPER_SNAKE_CASE | `MAX_BOARD_SIZE`, `MIN_WIN_THRESHOLD` |
| 包名 | 全小写 | `edu.uob` |

**单一职责原则（SRP — Single Responsibility Principle）在 OXO 中的体现：**
- `OXOModel`：**只管数据**，不处理逻辑
- `OXOView`：**只管显示**，不存储状态
- `OXOController`：**只管逻辑**，不直接操作显示

违反 SRP 的典型错误：在 Controller 里保存游戏状态（如 `private int currentPlayer`）。

**防御性编程（Defensive Programming）：**
在方法入口校验所有可能的非法输入，而不是假设调用者总是正确的。

```java
// 不好的写法：假设输入总是合法的
public void setCellOwner(int row, int col, OXOPlayer player) {
    cells[row][col] = player;  // 如果 row/col 越界会崩溃
}

// 好的写法：先验证
public void setCellOwner(int row, int col, OXOPlayer player) {
    if (row < 0 || row >= getNumberOfRows()) throw new IllegalArgumentException(...);
    cells[row][col] = player;
}
```

---

### 1.7 Win Threshold（胜利阈值）的约束逻辑

Win Threshold 是赢得游戏所需的**连续格子数**（标准 OXO 中为 3）。扩展功能允许动态调整，但有严格约束：

**规则矩阵：**

| 操作 | 允许条件 | 禁止条件 |
|------|----------|----------|
| `increaseWinThreshold()` | 任何时候（有人赢之前） | 已经有赢家后 |
| `decreaseWinThreshold()` | 游戏还未开始（无人落子） | 游戏进行中 / 已有赢家 / 低于3 |

**边界值：**
- 最小值：3（低于3无意义）
- 最大值：`min(numberOfRows, numberOfColumns)`（超过棋盘较小维度，游戏不可能赢）

**判断"游戏未开始"的方法：**
检查所有格子是否都为 `null`（即没有任何玩家落子）。

---

### 1.8 多玩家支持 (Multi-Player Support)

OXO 的标准版本是2人游戏，但 `OXOModel` 中 `players` 数组天然支持任意数量的玩家：
- 轮流逻辑：`currentPlayerNumber = (currentPlayerNumber + 1) % players.length`
- 每个玩家必须有**唯一的**字母标识（X, O, A, B, ...）
- 赢家判定：无需改动（win detection 已基于 player 对象引用）
- 平局判定：所有格子都非 null 且无赢家

**关键约束**：不允许修改 `OXOView` 或 `OXOGame`，多玩家测试通过 JUnit 进行。

---

## 💻 2. 核心代码剖析 (Workbook 实践复盘)

---

### 实践任务 1：实现异常处理 — `handleIncomingCommand` 完整版

**目标**：在 `OXOController.handleIncomingCommand()` 中按优先级顺序检查所有4种异常，合法时才落子。

**核心代码实现**：

```java
import edu.uob.OXOMoveException.*;  // 导入所有内部异常类

public void handleIncomingCommand(String command) throws OXOMoveException {
    // ============================
    // 优先级 1: 检查命令长度
    // ============================
    if (command.length() != 2) {
        throw new InvalidIdentifierLengthException(command.length());
    }

    char rowChar = command.charAt(0);
    char colChar = command.charAt(1);

    // ============================
    // 优先级 2: 检查字符合法性
    // ============================
    // 行必须是字母（a-i，大小写均可）
    if (!Character.isLetter(rowChar)) {
        throw new InvalidIdentifierCharacterException(
            OXOMoveException.RowOrColumn.ROW, rowChar);
    }
    // 列必须是数字（1-9）
    if (!Character.isDigit(colChar)) {
        throw new InvalidIdentifierCharacterException(
            OXOMoveException.RowOrColumn.COLUMN, colChar);
    }

    // 将字符转换为0-based索引
    int row = Character.toLowerCase(rowChar) - 'a';  // 'a'→0, 'b'→1, ..., 'i'→8
    int col = colChar - '1';                          // '1'→0, '2'→1, ..., '9'→8

    // ============================
    // 优先级 3: 检查是否在棋盘范围内
    // ============================
    if (row < 0 || row >= gameModel.getNumberOfRows()) {
        throw new OutsideCellRangeException(OXOMoveException.RowOrColumn.ROW, row + 1);
    }
    if (col < 0 || col >= gameModel.getNumberOfColumns()) {
        throw new OutsideCellRangeException(OXOMoveException.RowOrColumn.COLUMN, col + 1);
    }

    // ============================
    // 优先级 4: 检查格子是否已被占用
    // ============================
    if (gameModel.getCellOwner(row, col) != null) {
        throw new CellAlreadyTakenException(row, col);
    }

    // ============================
    // 所有检查通过，执行落子
    // ============================
    int currentPlayerNum = gameModel.getCurrentPlayerNumber();
    OXOPlayer currentPlayer = gameModel.getPlayerByNumber(currentPlayerNum);
    gameModel.setCellOwner(row, col, currentPlayer);

    // 检查胜负
    if (checkWin(currentPlayer)) {
        gameModel.setWinner(currentPlayer);
        return;
    }

    // 检查平局
    if (checkDraw()) {
        gameModel.setGameDrawn(true);
        return;
    }

    // 轮换到下一个玩家
    gameModel.setCurrentPlayerNumber(
        (currentPlayerNum + 1) % gameModel.getNumberOfPlayers()
    );
}
```

**关键点拆解：**
- `Character.isLetter(char)` — 比 `>= 'a' && <= 'z'` 更安全，支持大写
- `Character.isDigit(char)` — 判断字符是否是数字 '0'-'9'
- `Character.toLowerCase(char)` — 统一转小写，接受 `A1` 和 `a1` 两种输入
- `'a' - 'a' = 0`, `'b' - 'a' = 1` — 字符算术将字母转为行号
- `'1' - '1' = 0`, `'2' - '1' = 1` — 字符算术将数字字符转为列号
- `import edu.uob.OXOMoveException.*;` 中 `*` 导入所有静态内部类

---

### 实践任务 2：编写异常测试用例

**目标**：使用 JUnit 的 `assertThrows` + lambda 测试所有4类异常。

**核心代码实现**：

```java
import static org.junit.jupiter.api.Assertions.*;
import static edu.uob.OXOMoveException.*;

@BeforeEach
void setup() {
    model = new OXOModel(3, 3, 3);
    model.addPlayer(new OXOPlayer('X'));
    model.addPlayer(new OXOPlayer('O'));
    controller = new OXOController(model);
}

// ---- 测试 InvalidIdentifierLengthException ----
@Test
void testInvalidIdentifierLength_TooLong() {
    // "aa1" 长度为3，不是2
    assertThrows(InvalidIdentifierLengthException.class,
        () -> controller.handleIncomingCommand("aa1"));
}

@Test
void testInvalidIdentifierLength_TooShort() {
    // "a" 长度为1
    assertThrows(InvalidIdentifierLengthException.class,
        () -> controller.handleIncomingCommand("a"));
}

// ---- 测试 InvalidIdentifierCharacterException ----
@Test
void testInvalidRowCharacter() {
    // "11" — 行是数字 '1'，不是字母
    assertThrows(InvalidIdentifierCharacterException.class,
        () -> controller.handleIncomingCommand("11"));
}

@Test
void testInvalidColumnCharacter() {
    // "aa" — 列是字母 'a'，不是数字
    assertThrows(InvalidIdentifierCharacterException.class,
        () -> controller.handleIncomingCommand("aa"));
}

// ---- 测试 OutsideCellRangeException ----
@Test
void testOutsideRange_RowTooLarge() {
    // 3x3 棋盘，只有行 a,b,c；'d' 超出范围
    assertThrows(OutsideCellRangeException.class,
        () -> controller.handleIncomingCommand("d1"));
}

@Test
void testOutsideRange_ColumnTooLarge() {
    // 3x3 棋盘，只有列 1,2,3；'4' 超出范围
    assertThrows(OutsideCellRangeException.class,
        () -> controller.handleIncomingCommand("a4"));
}

// ---- 测试 CellAlreadyTakenException ----
@Test
void testCellAlreadyTaken() throws OXOMoveException {
    controller.handleIncomingCommand("a1");  // X 占据 a1
    // O 再次尝试占据 a1
    assertThrows(CellAlreadyTakenException.class,
        () -> controller.handleIncomingCommand("a1"));
}
```

**关键点拆解：**
- `assertThrows(ExceptionType.class, () -> methodCall())` — 断言调用会抛出指定类型异常
- `() ->` 是 lambda 表达式：将方法调用**打包**成一个可执行体传入 `assertThrows`
- 没有 lambda：`handleIncomingCommand` 先执行，异常在传参前就抛出，`assertThrows` 来不及捕获
- 有 lambda：`assertThrows` 自己调用该方法，在自己内部捕获并验证异常类型

---

### 实践任务 3：实现 Win Threshold 动态调整

**目标**：实现 `increaseWinThreshold()` 和 `decreaseWinThreshold()`，遵守所有约束规则。

**核心代码实现**：

```java
@Override
public void increaseWinThreshold() {
    // 有赢家后不允许调整
    if (gameModel.getWinner() != null) return;

    int current = gameModel.getWinThreshold();
    // 上限：棋盘较小的维度
    int maxAllowed = Math.min(gameModel.getNumberOfRows(), gameModel.getNumberOfColumns());

    if (current < maxAllowed) {
        gameModel.setWinThreshold(current + 1);
    }
}

@Override
public void decreaseWinThreshold() {
    // 有赢家后不允许调整
    if (gameModel.getWinner() != null) return;

    // 游戏进行中（有人已经落子）不允许减少
    if (isGameInProgress()) return;

    int current = gameModel.getWinThreshold();
    // 下限：3
    if (current > 3) {
        gameModel.setWinThreshold(current - 1);
    }
}

// 辅助方法：判断游戏是否已经开始（有任意格子被占用）
private boolean isGameInProgress() {
    for (int row = 0; row < gameModel.getNumberOfRows(); row++) {
        for (int col = 0; col < gameModel.getNumberOfColumns(); col++) {
            if (gameModel.getCellOwner(row, col) != null) {
                return true;  // 找到任何被占用的格子，说明游戏已进行
            }
        }
    }
    return false;
}
```

**Win Threshold 测试用例：**

```java
@Test
void testIncreaseWinThreshold() {
    // 初始阈值为3，3x3棋盘最大也是3
    assertEquals(3, model.getWinThreshold());
    controller.increaseWinThreshold();
    assertEquals(3, model.getWinThreshold()); // 上限已经是3，不能增加
}

@Test
void testDecreaseWinThreshold_AtMinimum() {
    assertEquals(3, model.getWinThreshold());
    controller.decreaseWinThreshold();
    assertEquals(3, model.getWinThreshold()); // 下限3，不能减少
}

@Test
void testDecreaseWinThreshold_DuringGame() throws OXOMoveException {
    controller.handleIncomingCommand("a1");  // 游戏已开始
    controller.decreaseWinThreshold();
    assertEquals(3, model.getWinThreshold()); // 游戏中不允许减少
}

@Test
void testCannotChangeThresholdAfterWin() throws OXOMoveException {
    // 建立一个更大的棋盘测试增加阈值
    OXOModel bigModel = new OXOModel(4, 4, 3);
    bigModel.addPlayer(new OXOPlayer('X'));
    bigModel.addPlayer(new OXOPlayer('O'));
    OXOController bigController = new OXOController(bigModel);

    // 让 X 赢
    bigController.handleIncomingCommand("a1");
    bigController.handleIncomingCommand("b1");
    bigController.handleIncomingCommand("a2");
    bigController.handleIncomingCommand("b2");
    bigController.handleIncomingCommand("a3");
    // X 获胜

    int thresholdBeforeIncrease = bigModel.getWinThreshold();
    bigController.increaseWinThreshold();
    assertEquals(thresholdBeforeIncrease, bigModel.getWinThreshold()); // 赢后不能改变
}
```

---

### 实践任务 4：多玩家支持实现

**目标**：修改 `OXOModel` 和 `OXOController` 以支持 N 个玩家（N >= 2）。

**核心代码实现**：

```java
// 在 OXOModel 中，players 已经是数组，天然支持多玩家
// 如果需要动态扩展，改为 ArrayList<OXOPlayer>：
// private ArrayList<OXOPlayer> players = new ArrayList<>();

// 在测试中创建多玩家游戏
@Test
void testThreePlayerGame() throws OXOMoveException {
    OXOModel threePlayerModel = new OXOModel(3, 3, 3);
    threePlayerModel.addPlayer(new OXOPlayer('X'));
    threePlayerModel.addPlayer(new OXOPlayer('O'));
    threePlayerModel.addPlayer(new OXOPlayer('A'));  // 第三个玩家

    OXOController threePlayerController = new OXOController(threePlayerModel);

    // 验证轮换：X → O → A → X → ...
    assertEquals('X', threePlayerModel.getPlayerByNumber(
        threePlayerModel.getCurrentPlayerNumber()).getPlayingLetter());

    threePlayerController.handleIncomingCommand("a1");  // X 落子

    assertEquals('O', threePlayerModel.getPlayerByNumber(
        threePlayerModel.getCurrentPlayerNumber()).getPlayingLetter());

    threePlayerController.handleIncomingCommand("b1");  // O 落子

    assertEquals('A', threePlayerModel.getPlayerByNumber(
        threePlayerModel.getCurrentPlayerNumber()).getPlayingLetter());

    threePlayerController.handleIncomingCommand("c1");  // A 落子

    // 回到 X
    assertEquals('X', threePlayerModel.getPlayerByNumber(
        threePlayerModel.getCurrentPlayerNumber()).getPlayingLetter());
}
```

**轮换逻辑的关键：**

```java
// 在 handleIncomingCommand 中，落子后：
int totalPlayers = gameModel.getNumberOfPlayers(); // 不要硬编码 2！
gameModel.setCurrentPlayerNumber(
    (currentPlayerNum + 1) % totalPlayers  // 取模实现循环
);
```

---

### 实践任务 5：平局检测 (Draw Detection)

**目标**：当所有格子被填满且无赢家时，检测平局。

**核心代码实现**：

```java
private boolean checkDraw() {
    // 遍历所有格子，如果有任何格子是 null（未占用），则不是平局
    for (int row = 0; row < gameModel.getNumberOfRows(); row++) {
        for (int col = 0; col < gameModel.getNumberOfColumns(); col++) {
            if (gameModel.getCellOwner(row, col) == null) {
                return false;  // 还有空格，不是平局
            }
        }
    }
    return true;  // 所有格子都被占用
}
```

---

## 🔍 3. 核心 API 与语法字典

---

### 异常相关关键字与方法

- `throw new ExceptionClass(args)` — 实例化并抛出一个异常对象；`throw` 之后代码不再执行
- `throws ExceptionClass` — 方法签名中声明可能抛出的 Checked Exception；调用者必须处理
- `try { ... } catch (ExType e) { ... }` — 标准异常捕获结构
- `finally { ... }` — 无论是否发生异常都会执行的清理块
- `e.getMessage()` — 获取异常的描述字符串（由构造器传给 `super(message)` 设置）
- `e.printStackTrace()` — 打印完整的调用栈跟踪（调试用）
- `e.getClass().getName()` — 获取异常类的全限定名

### Character 工具方法

- `Character.isLetter(char c)` — 是否是字母（a-z, A-Z）；返回 `boolean`
- `Character.isDigit(char c)` — 是否是数字字符（'0'-'9'）；返回 `boolean`
- `Character.isAlphabetic(char c)` — 比 `isLetter` 更宽泛，包含某些 Unicode 字母
- `Character.toLowerCase(char c)` — 转换为小写字母；如果已是小写则不变
- `Character.toUpperCase(char c)` — 转换为大写字母

### String 方法（命令解析中用到）

- `str.length()` — 返回字符串长度（`int`）
- `str.charAt(int index)` — 返回指定位置的 `char`；index 从0开始
- `str.toLowerCase()` — 返回全小写的新字符串（整个字符串）
- `str.toUpperCase()` — 返回全大写的新字符串

### JUnit 断言方法

- `assertEquals(expected, actual)` — 断言两个值相等
- `assertNotEquals(unexpected, actual)` — 断言两个值不相等
- `assertNull(object)` — 断言对象为 null
- `assertNotNull(object)` — 断言对象不为 null
- `assertTrue(condition)` — 断言条件为 true
- `assertFalse(condition)` — 断言条件为 false
- `assertThrows(ExType.class, () -> methodCall())` — 断言 lambda 表达式会抛出指定类型异常
- `@BeforeEach` — 标注方法在每个 `@Test` 方法前执行，用于重置状态
- `@Test` — 标注方法为一个测试用例

### Math 工具方法

- `Math.min(a, b)` — 返回两数中较小值；用于计算最大 win threshold
- `Math.max(a, b)` — 返回两数中较大值

### OXOModel 关键 API（本周新用到的）

- `model.getWinThreshold()` — 获取当前胜利阈值（int）
- `model.setWinThreshold(int n)` — 设置胜利阈值
- `model.getWinner()` — 获取赢家（`OXOPlayer` 或 `null`）
- `model.setWinner(OXOPlayer p)` — 设置赢家
- `model.isGameDrawn()` — 是否平局（boolean）
- `model.setGameDrawn(boolean b)` — 设置平局状态
- `model.getNumberOfPlayers()` — 获取玩家总数（用于模运算实现循环轮换）
- `model.getPlayerByNumber(int n)` — 按编号获取玩家对象

---

## ⚠️ 4. 魔鬼细节与避坑指南

---

**细节 1：异常检查优先级必须严格按顺序**

错误示范：先检查范围，再检查长度。
```java
// 错误：命令"zz9"长度为3，但如果先检查列范围，逻辑混乱
if (col >= model.getNumberOfColumns()) throw new OutsideCellRangeException(...);
if (command.length() != 2) throw new InvalidIdentifierLengthException(...);
```
正确做法：始终按 Length → Character → Range → Taken 的顺序检查。

---

**细节 2：`assertThrows` 必须使用 lambda，不能直接调用**

```java
// 错误：直接调用会在传参前就抛出异常，assertThrows 接收不到
assertThrows(InvalidIdentifierLengthException.class,
    controller.handleIncomingCommand("aa1"));  // 编译错误或运行时错误

// 正确：用 lambda 包裹
assertThrows(InvalidIdentifierLengthException.class,
    () -> controller.handleIncomingCommand("aa1"));  // ✓
```

---

**细节 3：catch 块的顺序——子类必须在父类之前**

```java
// 错误：OXOMoveException 在前，子类永远不会被捕获
try { ... }
catch (OXOMoveException e) { ... }       // 捕获所有子类
catch (InvalidIdentifierLengthException e) { ... }  // 永远到不了这里！编译报错
```

---

**细节 4：decreaseWinThreshold 的"游戏进行中"判断**

不能用 `currentPlayerNumber > 0` 来判断游戏是否开始，因为 reset 后 `currentPlayerNumber` 会归零，但棋盘也清空了。正确做法是遍历所有格子检查是否有非 null 值。

---

**细节 5：throws 声明的继承规则**

如果子类覆盖（override）父类方法：
- 子类方法**不能声明**比父类方法**更宽泛**的 Checked Exception
- 子类可以声明**更窄**（更具体）的异常，或者**不声明任何**异常
- `OXOController.handleIncomingCommand` 签名中 `throws OXOMoveException` 不能改为 `throws Exception`

---

**细节 6：`import edu.uob.OXOMoveException.*;` 的作用**

这条 import 导入的是 `OXOMoveException` 的所有**静态成员**，包括：
- `OXOMoveException.RowOrColumn` 枚举类
- 所有静态内部异常类（`InvalidIdentifierLengthException` 等）

导入后可以直接写 `InvalidIdentifierLengthException`，而不需要写完整的 `OXOMoveException.InvalidIdentifierLengthException`。

---

**细节 7：Win Threshold 的上限是较小维度，不是较大维度**

```java
// 错误：用了较大维度
int maxAllowed = Math.max(model.getNumberOfRows(), model.getNumberOfColumns()); // 错！

// 正确：用较小维度（否则在较小方向上永远无法达到阈值）
int maxAllowed = Math.min(model.getNumberOfRows(), model.getNumberOfColumns()); // ✓
```

---

**细节 8：reset() 不应该改变 Win Threshold**

题目明确规定：重置游戏时只清空棋盘和玩家状态，**不重置** `winThreshold`。玩家在开始新游戏前自行选择阈值。

```java
@Override
public void reset() {
    // 清空所有格子
    for (int row = 0; row < gameModel.getNumberOfRows(); row++) {
        for (int col = 0; col < gameModel.getNumberOfColumns(); col++) {
            gameModel.setCellOwner(row, col, null);
        }
    }
    gameModel.setCurrentPlayerNumber(0);
    gameModel.setWinner(null);
    gameModel.setGameDrawn(false);
    // 注意：不要重置 winThreshold！
}
```

---

**细节 9：`throws` 和 `throw` 是不同的关键字**

- `throws`（有 s）：出现在方法签名末尾，声明"我可能抛出这类异常"
- `throw`（无 s）：出现在方法体内，实际抛出异常对象

混淆这两个是初学者最常见的拼写错误。

---

**细节 10：大写字母的处理**

题目要求 `A1` 和 `a1` 等价。必须在计算行号之前统一转为小写：
```java
char rowChar = Character.toLowerCase(command.charAt(0));  // 先转小写
int row = rowChar - 'a';                                  // 再做减法
```
如果不转换：`'A' - 'a' = -32`（负数），行号为负，会错误地触发 `OutsideCellRangeException`。

---

**细节 11：多玩家游戏中不能硬编码玩家数量**

```java
// 错误：硬编码2个玩家
gameModel.setCurrentPlayerNumber((currentPlayerNum + 1) % 2);

// 正确：动态获取玩家总数
gameModel.setCurrentPlayerNumber(
    (currentPlayerNum + 1) % gameModel.getNumberOfPlayers()
);
```

---

**细节 12：`assertThrows` 返回异常对象，可进一步验证**

```java
// assertThrows 返回捕获的异常对象，可以验证其内容
InvalidIdentifierLengthException ex = assertThrows(
    InvalidIdentifierLengthException.class,
    () -> controller.handleIncomingCommand("abc")
);
// 可以进一步断言异常消息等
assertNotNull(ex);
```

---

**细节 13：`finally` 与 `return` 的交互**

```java
public int example() {
    try {
        return 1;
    } finally {
        System.out.println("finally 执行了！"); // 即使有 return，finally 也执行
        // 注意：如果 finally 中也有 return，会覆盖 try 中的 return
    }
}
```
一般不建议在 `finally` 中使用 `return`，这会掩盖 `try` 中的异常。

---

**细节 14：已有赢家时 handleIncomingCommand 的行为**

一旦 `model.getWinner() != null`，`handleIncomingCommand` 不应再接受任何落子。在方法最开头检查：

```java
public void handleIncomingCommand(String command) throws OXOMoveException {
    // 游戏已结束，忽略所有输入
    if (gameModel.getWinner() != null || gameModel.isGameDrawn()) return;
    // ... 正常处理逻辑
}
```
