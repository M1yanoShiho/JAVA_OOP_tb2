# Week 7: DB Exercise — 从零构建关系型数据库服务器

## 🎯 1. 核心理论深挖 (Lecture & Slides 深度解析)

_(指令：不要只列出名词，必须详细解释"是什么"、"为什么"、"怎么用"。提取幻灯片和讲义中的所有重要定义和底层逻辑。)_

---

### 1.1 项目总体架构：什么是数据库服务器

**项目目标：** 从零实现一个能接收 SQL-like 查询的**关系型数据库服务器**（Relational Database Server），它能够：
1. 监听网络端口，接收客户端发来的查询字符串
2. 解析查询语言（自定义 SQL 子集）
3. 操作存储在文件系统上的持久化数据
4. 返回格式化的结果给客户端

**系统三层结构（架构图）：**

```
┌─────────────────────────────────┐
│         DBClient (已提供)        │   ← 用户通过命令行输入 SQL 语句
│  - 读取用户输入                  │
│  - 通过 Socket 发送命令          │
│  - 接收并打印服务器响应           │
└────────────────┬────────────────┘
                 │ TCP Socket (port 8888)
                 │ 字符串请求/响应
┌────────────────▼────────────────┐
│        DBServer (你实现)         │   ← 核心：需要你实现的主体
│  - blockingListenOn(8888)        │
│  - handleCommand(String) → String│   ← 唯一入口方法
│  - 解析查询 → 操作数据 → 返回结果 │
└────────────────┬────────────────┘
                 │ Java File I/O
                 │ 读写 .tab 文件
┌────────────────▼────────────────┐
│       文件系统 /databases/        │   ← 持久化层
│  databases/                      │
│    └── mydb/                     │
│         ├── people.tab           │
│         └── marks.tab            │
└─────────────────────────────────┘
```

**关键约束（绝对不能违反）：**
- 主类必须叫 `DBServer`
- 构造器签名：`public DBServer()`
- 处理方法签名：`public String handleCommand(String)`
- 不能修改 `DBClient.java`
- 所有数据必须存储在 `databases/` 文件夹内
- 禁止使用第三方解析器（Yacc、Lex、Antlr 等）

---

### 1.2 持久化存储（Persistent Storage）— .tab 文件格式

**为什么需要持久化：**
内存中的数据在程序重启后丢失。数据库必须能在服务器重启后恢复所有数据。本项目使用**文件系统**作为持久化后端。

**Tab 分隔文件格式（.tab）：**

每张表存储为一个 `.tab` 文件，使用制表符 `\t` 分隔字段：

```
# people.tab（实际文件，字段间为 Tab 键）
id	Name	Age	Email
1	Bob	21	bob@bob.net
2	Harry	32	harry@harry.com
3	Chris	42	chris@chris.ac.uk
```

- **第0行**：列名（header 行），第一列永远是 `id`
- **第1行起**：数据行，每行一条记录
- **列数**：header 行列数决定，每条数据行必须有相同的列数

**主键（Primary Key）— `id` 列：**
- 每张表的第0列必须叫 `id`，存储唯一的整型标识符
- `id` **由服务器自动生成**，用户在 INSERT 时不提供
- `id` 一经分配**永不改变**（即使行被删除后也不重用）
- 原因：其他表可能通过外键引用这个 `id`，重用会造成虚假关联

**目录结构规则：**
```
databases/
├── mydb/              ← 每个数据库一个子目录（名称全小写）
│   ├── people.tab     ← 每张表一个 .tab 文件（名称全小写）
│   └── sheds.tab
└── testdb/
    └── marks.tab
```

**大小写处理规则（重要！）：**

| 元素 | 存储规则 | 查询规则 |
|------|----------|----------|
| 数据库名 | 转为**小写**存储 | 大小写不敏感 |
| 表名 | 转为**小写**存储 | 大小写不敏感 |
| 列名（属性名） | **保留原始大小写** | 大小写不敏感（查询时折叠比较） |

示例：`CREATE TABLE People (Name, Age)` → 存储为 `people.tab`，但列名保留为 `Name`, `Age`。

---

### 1.3 外键与表间关系（Foreign Keys & Relationships）

**关系型数据库的核心**：不同表中的数据通过外键关联。

**示例数据（sheds.tab）：**
```
id	Name	Height	PurchaserID
1	Dorchester	1800	3
2	Plaza	1200	1
3	Excelsior	1000	2
```

`PurchaserID` 是外键，指向 `people.tab` 中的 `id` 列。例如 `PurchaserID=3` 表示这个棚子是 `Chris`（id=3）购买的。

**本项目的外键限制：**
- 只支持**单列外键**（不支持复合键）
- 语言层面**没有显式声明**外键的语法，用户自己记住哪个列是外键
- 服务器不负责维护引用完整性（删除记录后不检查是否有悬空外键）

**为什么 id 不能重用：**
假设 Chris（id=3）被删除，然后新用户 Dave 插入后获得了 id=3。此时 sheds 表中 `PurchaserID=3` 会错误地指向 Dave，产生数据错误。

---

### 1.4 Java 内存数据结构设计（In-Memory Representation）

这是项目中最需要**自主设计**的部分。需要用 Java 类来镜像关系型数据库的层次结构：

**关系型数据库的层次：**
```
服务器（Server）
  └── 多个数据库（Database）
        └── 多个表（Table）
              ├── 列定义（Columns / Attributes）
              └── 多行数据（Rows / Records）
                    └── 多个单元格值（Cell values）
```

**推荐类设计方案：**

```java
// 单行数据
class Row {
    private ArrayList<String> values;  // 每个格子是字符串
    // values.get(0) 永远是 id
}

// 一张表
class Table {
    private String name;                    // 表名（小写）
    private ArrayList<String> columns;      // 列名列表（含 "id"）
    private ArrayList<Row> rows;            // 所有行
    private int nextId;                     // 下一个可用 id（单调递增，不重用）
}

// 一个数据库
class Database {
    private String name;                    // 数据库名（小写）
    private HashMap<String, Table> tables;  // 表名 → Table 对象
}

// 服务器维护的全局状态
class DBServer {
    private HashMap<String, Database> databases; // 数据库名 → Database 对象
    private Database currentDatabase;            // 当前 USE 选中的数据库
    private String storageFolderPath;            // "databases" 目录的绝对路径
}
```

**设计原则：**
- 所有值统一存储为 `String`（不需要类型系统）
- `id` 永远是每行的第0个值
- 列名列表与值列表**一一对应**（相同 index）

---

### 1.5 Java File I/O API 深度解析

本项目大量使用 `java.io` 和 `java.nio.file` 包。

#### 读文件（从 .tab 文件读取表数据）

```java
import java.io.File;
import java.io.FileReader;
import java.io.BufferedReader;
import java.io.IOException;

// 推荐方式：使用 try-with-resources 自动关闭资源
public Table loadTableFromFile(File file) throws IOException {
    Table table = new Table();
    try (BufferedReader reader = new BufferedReader(new FileReader(file))) {
        // 第一行是 header（列名）
        String headerLine = reader.readLine();
        if (headerLine == null) throw new IOException("Empty file: " + file.getName());
        String[] columns = headerLine.split("\t");  // Tab 分隔
        for (String col : columns) {
            table.addColumn(col.trim());
        }
        // 后续行是数据行
        String line;
        while ((line = reader.readLine()) != null) {
            if (line.isBlank()) continue;  // 跳过空行
            String[] values = line.split("\t");
            table.addRow(new ArrayList<>(Arrays.asList(values)));
        }
    }
    return table;
}
```

#### 写文件（将表数据写回 .tab 文件）

```java
import java.io.FileWriter;
import java.io.BufferedWriter;

public void saveTableToFile(Table table, File file) throws IOException {
    try (BufferedWriter writer = new BufferedWriter(new FileWriter(file))) {
        // 写 header 行
        writer.write(String.join("\t", table.getColumns()));
        writer.newLine();
        // 写每条数据行
        for (Row row : table.getRows()) {
            writer.write(String.join("\t", row.getValues()));
            writer.newLine();
        }
    }
}
```

#### 目录与文件操作（File 类）

```java
// 创建目录（已在 DBServer 构造器中完成）
Files.createDirectories(Paths.get(storageFolderPath));

// 跨平台路径拼接（用 File.separator，不要硬编码 "/" 或 "\\"）
String dbPath = storageFolderPath + File.separator + dbName;
String tablePath = dbPath + File.separator + tableName + ".tab";
File tableFile = new File(tablePath);

// 创建目录（数据库目录）
new File(dbPath).mkdir();

// 删除文件（DROP TABLE）
tableFile.delete();

// 删除目录（DROP DATABASE）—— 必须先清空目录
File[] files = new File(dbPath).listFiles();
if (files != null) for (File f : files) f.delete();
new File(dbPath).delete();

// 列出目录内容（加载已有数据库时）
File[] tabFiles = new File(dbPath).listFiles((dir, name) -> name.endsWith(".tab"));
```

**黄金原则**：**永远使用 `File.separator`**，不要写 `/` 或 `\\`，否则代码在 Windows/Linux 上互不兼容。

---

### 1.6 通信机制（Communication）— Socket 网络编程（已提供，无需实现）

**DBServer 已提供的网络层（理解即可，不需要修改）：**

```java
// 启动服务器，阻塞监听端口 8888
public void blockingListenOn(int portNumber) throws IOException {
    try (ServerSocket s = new ServerSocket(portNumber)) {
        while (!Thread.interrupted()) {
            blockingHandleConnection(s);  // 接受连接，循环处理命令
        }
    }
}

// 每个连接的处理循环
private void blockingHandleConnection(ServerSocket serverSocket) throws IOException {
    try (Socket s = serverSocket.accept();
         BufferedReader reader = new BufferedReader(new InputStreamReader(s.getInputStream()));
         BufferedWriter writer = new BufferedWriter(new OutputStreamWriter(s.getOutputStream()))) {
        while (!Thread.interrupted()) {
            String incomingCommand = reader.readLine();      // 从网络读一行命令
            String result = handleCommand(incomingCommand);  // 调用你实现的方法
            writer.write(result);
            writer.write("\n" + END_OF_TRANSMISSION + "\n"); // EOT 标记消息结束
            writer.flush();
        }
    }
}
```

**你只需要实现 `handleCommand(String command)` 方法！**

```
客户端 ─── TCP 发送字符串 ──→ 服务器 reader.readLine() ──→ handleCommand() ──→ 返回结果字符串 ──→ 客户端显示
```

**重要**：响应必须通过 `return` 返回，而**不是** `System.out.println()`。自动测试脚本监听的是网络返回值，不是控制台输出。

---

### 1.7 简化 SQL 查询语言（BNF 语法定义）

项目使用**巴科斯-诺尔范式（BNF，Backus-Naur Form）**定义查询语言语法。

**BNF 符号约定：**
- `<name>` 角括号：该规则内部的 token 之间**可以**有任意多的空格
- `[name]` 方括号：该规则内部**不允许**有额外空格（原子 token）
- `::=` 表示"定义为"
- `|` 表示"或"

**完整查询语言文法（关键规则）：**

```bnf
<Command>     ::= <CommandType> ";"          ← 每条命令必须以分号结尾

<CommandType> ::= <Use> | <Create> | <Drop> | <Alter> | <Insert>
                | <Select> | <Update> | <Delete> | <Join>

<Use>         ::= "USE " [DatabaseName]
<Create>      ::= "CREATE DATABASE " [DatabaseName]
               |  "CREATE TABLE " [TableName]
               |  "CREATE TABLE " [TableName] "(" <AttributeList> ")"
<Drop>        ::= "DROP DATABASE " [DatabaseName]
               |  "DROP TABLE " [TableName]
<Alter>       ::= "ALTER TABLE " [TableName] " " <AlterationType> " " [AttributeName]
<Insert>      ::= "INSERT INTO " [TableName] " VALUES" "(" <ValueList> ")"
<Select>      ::= "SELECT " <WildAttribList> " FROM " [TableName]
               |  "SELECT " <WildAttribList> " FROM " [TableName] " WHERE " <Condition>
<Update>      ::= "UPDATE " [TableName] " SET " <NameValueList> " WHERE " <Condition>
<Delete>      ::= "DELETE FROM " [TableName] " WHERE " <Condition>
<Join>        ::= "JOIN " [TableName] " AND " [TableName] " ON " [AttributeName] " AND " [AttributeName]

<AlterationType> ::= "ADD" | "DROP"

<WildAttribList> ::= <AttributeList> | "*"
<AttributeList>  ::= [AttributeName] | [AttributeName] "," <AttributeList>
<NameValueList>  ::= <NameValuePair> | <NameValuePair> "," <NameValueList>
<NameValuePair>  ::= [AttributeName] "=" [Value]
<ValueList>      ::= [Value] | [Value] "," <ValueList>

<Condition>   ::= "(" <Condition> ")"
               |  <FirstCondition> <BoolOperator> <SecondCondition>
               |  [AttributeName] <Comparator> [Value]

<BoolOperator> ::= "AND" | "OR"
<Comparator>   ::= "==" | ">" | "<" | ">=" | "<=" | "!=" | " LIKE "

[Value]       ::= "'" [StringLiteral] "'" | [BooleanLiteral] | [FloatLiteral]
               |  [IntegerLiteral] | "NULL"
[PlainText]   ::= [Letter] | [Digit] | [PlainText][Letter] | [PlainText][Digit]
[DatabaseName] ::= [PlainText]
[TableName]   ::= [PlainText]
[AttributeName] ::= [PlainText]
```

**9条查询语句速查：**

| 命令 | 作用 | 示例 |
|------|------|------|
| `USE` | 切换当前数据库 | `USE mydb;` |
| `CREATE DATABASE` | 创建新数据库 | `CREATE DATABASE mydb;` |
| `CREATE TABLE` | 创建新表（可带列定义） | `CREATE TABLE marks (name, mark, pass);` |
| `DROP DATABASE` | 删除整个数据库 | `DROP DATABASE mydb;` |
| `DROP TABLE` | 删除一张表 | `DROP TABLE marks;` |
| `INSERT` | 插入一行数据 | `INSERT INTO marks VALUES ('Simon', 65, TRUE);` |
| `SELECT` | 查询数据（可带条件） | `SELECT * FROM marks WHERE mark > 50;` |
| `UPDATE` | 更新数据 | `UPDATE marks SET mark=70 WHERE name=='Simon';` |
| `DELETE` | 删除符合条件的行 | `DELETE FROM marks WHERE mark < 40;` |
| `ALTER` | 添加/删除列 | `ALTER TABLE marks ADD grade;` |
| `JOIN` | 内连接两张表 | `JOIN people AND sheds ON id AND PurchaserID;` |

---

### 1.8 查询细节规范（Query Specifics）

#### SQL 关键字大小写不敏感

```sql
SELECT * FROM people;     -- 等价于
select * from people;     -- 等价于
Select * From People;     -- ✓ 均合法
```

关键字（`SELECT`, `FROM`, `WHERE`, `TRUE`, `FALSE`, `AND`, `OR`, `LIKE`, `NULL` 等）都是**保留字**，不能用作数据库/表/列名。

#### 比较操作符规则

- `==` 用于相等比较（注意：不是 SQL 标准的 `=`，这里是 `==`）
- `>`, `<`, `>=`, `<=`：数值和字符串均支持（字典序或数值序，能比较则比较）
- `!=`：不等于
- `LIKE`：**大小写敏感的子串匹配**（不是 SQL 标准的通配符 LIKE，只是简单的 `contains`）
- 数据类型不匹配时（如 `name > 12`）：不报错，返回空结果集

#### SELECT 结果列顺序

- `SELECT name, id` → 结果列按指定顺序：先 `name`，后 `id`
- `SELECT *` → 结果列按表中存储顺序

#### JOIN 结果格式（重要细节）

```sql
JOIN people AND sheds ON id AND PurchaserID;
```

- 属性顺序：第一个属性来自第一张表，第二个属性来自第二张表
- 结果列名格式：`OriginalTableName.AttributeName`（如 `people.Name`, `sheds.Height`）
- 结果表**不包含**原始两张表的 id 列，而是生成全新的 id 列
- 这是**内连接（INNER JOIN）**：只返回两边都有匹配的行

---

### 1.9 错误处理规范（Error Handling）

**响应格式规则（最重要的约束之一）：**

所有响应必须以以下两个 tag 之一开头：
- `[OK]` — 查询成功，后跟结果数据
- `[ERROR]` — 查询失败，后跟人类可读的错误描述

```
[OK]
id	name	mark
1	Simon	65
2	Sion	55
```

```
[ERROR] Table 'libraryfines' does not exist in current database
```

**必须返回 `[ERROR]` 的情况：**
- SQL 不符合 BNF 语法（malformed query）
- INSERT 的值数量与列数量不匹配
- 创建已存在的数据库/表
- 添加重名列
- 尝试删除 id 列（`ALTER TABLE marks DROP id`）
- 更新 id 列的值
- 查询不存在的数据库、表、列
- 使用 SQL 保留字作为名称
- 没有先 USE 就操作表

**不应返回 `[ERROR]` 的情况：**
- 查询有效但无匹配：返回 `[OK]` + 列名行（无数据行）
- 删除含有数据的表/数据库：允许，返回 `[OK]`
- 不同类型的比较（如字符串和数字）：尝试比较，无法比较则返回空结果

**服务器健壮性要求：**
Java 内部异常**绝对不能**返回给客户端（客户端期待 `[OK]` 或 `[ERROR]` 格式）。所有异常必须在服务器内部捕获并转化为 `[ERROR]` 响应。

```java
public String handleCommand(String command) {
    try {
        // 解析并执行命令
        return executeQuery(command);
    } catch (Exception e) {
        // 任何内部异常都转化为 [ERROR] 响应
        return "[ERROR] " + e.getMessage();
    }
}
```

---

### 1.10 OXO 复盘（Lecture: 07-OXO-Debrief）— 代码质量反思

**本周讲义（07-Code-Quality / OXO-Debrief）回顾了 OXO 作业的常见问题：**

**1. 违反 MVC 分层（最常见错误）**
```java
// 错误：Controller 中存储了游戏状态
public class OXOController {
    private int currentPlayer = 0;  // ← 状态应在 Model 中！
    private boolean gameOver = false; // ← 同上
}
```

**2. 硬编码（Hard-wiring）**
```java
// 错误：假设永远是 3x3 和 2 个玩家
for (int i = 0; i < 3; i++)          // ← 应该 model.getNumberOfRows()
    (currentPlayer + 1) % 2           // ← 应该 % model.getNumberOfPlayers()
```

**3. 魔法数字（Magic Numbers）**
```java
// 错误
if (winThreshold < 3) ...       // 3 是魔法数字
if (col > 9) ...                // 9 是魔法数字

// 推荐
private static final int MIN_WIN_THRESHOLD = 3;
private static final int MAX_GRID_SIZE = 9;
```

**4. 不必要的复杂度（Over-engineering）**
- 为简单操作写过度封装的帮助类
- 使用嵌套三元运算符代替清晰的 if-else
- 在不需要时引入继承层次

**5. 测试覆盖不足**
- 只测试正常路径，不测试边界情况
- 不测试异常路径（exception paths）

---

## 💻 2. 核心代码剖析 (Workbook 实践复盘)

---

### 实践任务 1：读取 .tab 文件（Persistent Storage 入门）

**目标**：从文件系统读取 tab 分隔的数据文件，打印内容到终端。

**核心代码实现**：

```java
import java.io.*;
import java.util.*;

public void loadAndPrintTable(String filePath) {
    File file = new File(filePath);

    // try-with-resources: 自动关闭 BufferedReader（即使发生异常）
    try (BufferedReader reader = new BufferedReader(new FileReader(file))) {
        String line;
        boolean isFirstLine = true;

        while ((line = reader.readLine()) != null) {
            if (line.isBlank()) continue;  // 跳过空行

            String[] tokens = line.split("\t");  // 用 Tab 分割

            if (isFirstLine) {
                System.out.println("=== 列名 ===");
                isFirstLine = false;
            }
            System.out.println(Arrays.toString(tokens));
        }
    } catch (FileNotFoundException e) {
        System.err.println("文件不存在: " + filePath);
    } catch (IOException e) {
        System.err.println("读取错误: " + e.getMessage());
    }
}
```

**关键点拆解：**
- `BufferedReader` 包装 `FileReader`：`FileReader` 一次读一个字符（低效），`BufferedReader` 内置缓冲区，`readLine()` 一次读一行（高效）
- `try-with-resources`：任何实现 `AutoCloseable` 的对象都可以用这个语法，保证资源在块结束时自动关闭
- `line.split("\t")`：用制表符分割，注意 `\t` 是转义字符
- `line.isBlank()`（Java 11+）：判断字符串是否为空或只含空白符

---

### 实践任务 2：设计内存数据结构并实现读写

**目标**：用 Java 类表示数据库结构，支持从文件加载和保存回文件。

**核心代码实现**：

```java
// ===== Table 类核心实现 =====
import java.util.*;
import java.io.*;

public class Table {
    private String name;
    private ArrayList<String> columns;   // 列名列表，columns.get(0) = "id"
    private ArrayList<ArrayList<String>> rows;  // 行列表，每行是字符串列表
    private int nextId;                  // 自增 id 计数器

    public Table(String name) {
        this.name = name.toLowerCase();  // 表名强制小写
        this.columns = new ArrayList<>();
        this.rows = new ArrayList<>();
        this.columns.add("id");          // id 列始终是第一列
        this.nextId = 1;                 // id 从 1 开始
    }

    // 从文件加载
    public static Table fromFile(File file) throws IOException {
        String tableName = file.getName().replace(".tab", "");
        Table table = new Table(tableName);
        table.columns.clear();  // 清除默认的 "id"，从文件读取

        try (BufferedReader reader = new BufferedReader(new FileReader(file))) {
            // 第一行：列名
            String headerLine = reader.readLine();
            if (headerLine == null) throw new IOException("空文件: " + file.getName());

            String[] headers = headerLine.split("\t");
            for (String h : headers) table.columns.add(h.trim());

            // 更新 nextId（避免 id 重用）
            String dataLine;
            int maxId = 0;
            while ((dataLine = reader.readLine()) != null) {
                if (dataLine.isBlank()) continue;
                String[] values = dataLine.split("\t");
                ArrayList<String> row = new ArrayList<>(Arrays.asList(values));
                table.rows.add(row);
                try {
                    int rowId = Integer.parseInt(values[0]);
                    if (rowId > maxId) maxId = rowId;
                } catch (NumberFormatException ignore) {}
            }
            table.nextId = maxId + 1;  // 下一个 id 从最大值+1开始
        }
        return table;
    }

    // 保存到文件
    public void saveToFile(File file) throws IOException {
        try (BufferedWriter writer = new BufferedWriter(new FileWriter(file))) {
            // Header 行
            writer.write(String.join("\t", columns));
            writer.newLine();
            // 数据行
            for (ArrayList<String> row : rows) {
                writer.write(String.join("\t", row));
                writer.newLine();
            }
        }
    }

    // 插入新行（id 自动生成）
    public void insertRow(ArrayList<String> values) {
        ArrayList<String> row = new ArrayList<>();
        row.add(String.valueOf(nextId++));  // 自动分配 id
        row.addAll(values);
        rows.add(row);
    }

    // 获取列的索引（大小写不敏感）
    public int getColumnIndex(String colName) {
        for (int i = 0; i < columns.size(); i++) {
            if (columns.get(i).equalsIgnoreCase(colName)) return i;
        }
        return -1;  // 列不存在
    }
}
```

---

### 实践任务 3：实现命令解析框架 `handleCommand()`

**目标**：解析用户命令字符串，分发到对应的处理器。

**核心代码实现**：

```java
public String handleCommand(String command) {
    // 服务器不能因任何原因崩溃
    try {
        if (command == null || command.isBlank()) {
            return "[ERROR] Empty command";
        }

        // 去掉结尾分号，并 trim 多余空格
        String cmd = command.trim();
        if (!cmd.endsWith(";")) {
            return "[ERROR] Command must end with a semicolon";
        }
        cmd = cmd.substring(0, cmd.length() - 1).trim();  // 移除分号

        // 按第一个关键字分发（大小写不敏感）
        String upper = cmd.toUpperCase();

        if (upper.startsWith("USE "))              return handleUse(cmd);
        if (upper.startsWith("CREATE DATABASE "))  return handleCreateDatabase(cmd);
        if (upper.startsWith("CREATE TABLE "))     return handleCreateTable(cmd);
        if (upper.startsWith("DROP DATABASE "))    return handleDropDatabase(cmd);
        if (upper.startsWith("DROP TABLE "))       return handleDropTable(cmd);
        if (upper.startsWith("INSERT "))           return handleInsert(cmd);
        if (upper.startsWith("SELECT "))           return handleSelect(cmd);
        if (upper.startsWith("UPDATE "))           return handleUpdate(cmd);
        if (upper.startsWith("DELETE "))           return handleDelete(cmd);
        if (upper.startsWith("ALTER "))            return handleAlter(cmd);
        if (upper.startsWith("JOIN "))             return handleJoin(cmd);

        return "[ERROR] Unknown command: " + cmd;

    } catch (Exception e) {
        // 任何内部异常都捕获，服务器不能崩溃
        return "[ERROR] " + e.getMessage();
    }
}
```

**关键点拆解：**
- 先检查分号：所有命令必须以 `;` 结尾
- `cmd.toUpperCase()` 用于关键字匹配，但原始 `cmd`（保留大小写）传给处理方法
- 每个处理方法负责更细粒度的解析
- 最外层 `try-catch` 是"保险网"——任何未预料的异常都不会让服务器崩溃

---

### 实践任务 4：实现核心 CRUD 操作

#### USE — 切换当前数据库

```java
private String handleUse(String cmd) {
    // "USE dbname" → 取 "dbname"
    String[] parts = cmd.split("\\s+");  // 按任意空白分割
    if (parts.length != 2) return "[ERROR] USE syntax: USE <DatabaseName>";

    String dbName = parts[1].toLowerCase();
    String dbPath = storageFolderPath + File.separator + dbName;

    if (!new File(dbPath).isDirectory()) {
        return "[ERROR] Database '" + dbName + "' does not exist";
    }

    currentDatabase = loadDatabase(dbPath);  // 从磁盘加载数据库
    return "[OK]";
}
```

#### INSERT — 插入新行

```java
private String handleInsert(String cmd) {
    // "INSERT INTO tableName VALUES (v1, v2, v3)"
    // 解析出表名和值列表
    try {
        String upper = cmd.toUpperCase();
        int intoIdx = upper.indexOf("INTO ") + 5;
        int valuesIdx = upper.indexOf(" VALUES");
        String tableName = cmd.substring(intoIdx, valuesIdx).trim();

        // 提取括号内内容
        int openParen = cmd.indexOf('(');
        int closeParen = cmd.lastIndexOf(')');
        String valuesStr = cmd.substring(openParen + 1, closeParen);

        ArrayList<String> values = parseValueList(valuesStr);

        Table table = getTable(tableName);  // 可能抛出异常
        if (values.size() != table.getColumns().size() - 1) {  // -1 因为 id 列不算
            return "[ERROR] Value count does not match column count";
        }

        table.insertRow(values);
        saveTable(table);  // 立即写回磁盘，防止数据丢失
        return "[OK]";

    } catch (Exception e) {
        return "[ERROR] " + e.getMessage();
    }
}
```

#### SELECT — 查询

```java
private String handleSelect(String cmd) {
    // 解析 SELECT ... FROM ... [WHERE ...]
    try {
        // 粗略解析（完整版需要处理各种格式）
        String upper = cmd.toUpperCase();
        int fromIdx = upper.indexOf(" FROM ");
        String attribPart = cmd.substring(7, fromIdx).trim();  // 7 = "SELECT ".length()

        int whereIdx = upper.indexOf(" WHERE ");
        String tableName, conditionStr;
        if (whereIdx == -1) {
            tableName = cmd.substring(fromIdx + 6).trim();
            conditionStr = null;
        } else {
            tableName = cmd.substring(fromIdx + 6, whereIdx).trim();
            conditionStr = cmd.substring(whereIdx + 7).trim();
        }

        Table table = getTable(tableName);
        ArrayList<ArrayList<String>> matchingRows = filterRows(table, conditionStr);

        // 构建响应
        StringBuilder sb = new StringBuilder("[OK]\n");
        // 选择要显示的列
        ArrayList<Integer> colIndices = getSelectedColumnIndices(table, attribPart);
        // 打印 header
        for (int i : colIndices) {
            sb.append(table.getColumns().get(i)).append("\t");
        }
        sb.append("\n");
        // 打印数据行
        for (ArrayList<String> row : matchingRows) {
            for (int i : colIndices) {
                sb.append(row.get(i)).append("\t");
            }
            sb.append("\n");
        }
        return sb.toString().trim();

    } catch (Exception e) {
        return "[ERROR] " + e.getMessage();
    }
}
```

---

### 实践任务 5：实现 WHERE 条件解析

**目标**：解析 `<Condition>` 规则，支持 `AND`/`OR` 组合条件。

**核心代码实现**：

```java
// 判断单行是否满足条件字符串
private boolean rowMatchesCondition(ArrayList<String> row, Table table, String condition) {
    if (condition == null) return true;  // 无条件，全部匹配

    String cond = condition.trim();

    // 处理括号: (condition)
    if (cond.startsWith("(") && cond.endsWith(")")) {
        return rowMatchesCondition(row, table, cond.substring(1, cond.length() - 1));
    }

    // 处理 AND / OR（从右向左找，处理右结合性）
    // 简化版：按空格分割寻找 AND/OR
    String upper = cond.toUpperCase();
    int andIdx = findOuterBoolOp(cond, " AND ");
    int orIdx  = findOuterBoolOp(cond, " OR ");

    if (andIdx != -1) {
        String left  = cond.substring(0, andIdx);
        String right = cond.substring(andIdx + 5);
        return rowMatchesCondition(row, table, left)
            && rowMatchesCondition(row, table, right);
    }
    if (orIdx != -1) {
        String left  = cond.substring(0, orIdx);
        String right = cond.substring(orIdx + 4);
        return rowMatchesCondition(row, table, left)
            || rowMatchesCondition(row, table, right);
    }

    // 叶子条件：[AttributeName] <Comparator> [Value]
    return evaluateLeafCondition(row, table, cond);
}

// 评估叶子条件（如 "mark >= 50" 或 "name == 'Simon'"）
private boolean evaluateLeafCondition(ArrayList<String> row, Table table, String cond) {
    // 按 comparator 分割（注意 == 和 = 的区分）
    String[] comparators = {"==", "!=", ">=", "<=", ">", "<", " LIKE "};
    for (String op : comparators) {
        int idx = cond.toUpperCase().indexOf(op.toUpperCase());
        if (idx == -1) continue;

        String attrName = cond.substring(0, idx).trim();
        String valueStr = cond.substring(idx + op.length()).trim();
        // 去掉字符串值的引号
        if (valueStr.startsWith("'") && valueStr.endsWith("'")) {
            valueStr = valueStr.substring(1, valueStr.length() - 1);
        }

        int colIdx = table.getColumnIndex(attrName);
        if (colIdx == -1) return false;

        String cellValue = row.get(colIdx);
        return compare(cellValue, op.trim(), valueStr);
    }
    return false;
}

// 比较两个值（字符串或数值）
private boolean compare(String cellVal, String op, String target) {
    switch (op.toUpperCase()) {
        case "==": return cellVal.equals(target);
        case "!=": return !cellVal.equals(target);
        case "LIKE": return cellVal.contains(target);  // 简单子串匹配
        default:
            // 尝试数值比较
            try {
                double a = Double.parseDouble(cellVal);
                double b = Double.parseDouble(target);
                switch (op) {
                    case ">":  return a > b;
                    case "<":  return a < b;
                    case ">=": return a >= b;
                    case "<=": return a <= b;
                }
            } catch (NumberFormatException e) {
                // 无法数值比较，尝试字符串字典序
                int cmp = cellVal.compareTo(target);
                switch (op) {
                    case ">":  return cmp > 0;
                    case "<":  return cmp < 0;
                    case ">=": return cmp >= 0;
                    case "<=": return cmp <= 0;
                }
            }
            return false;
    }
}
```

---

### 实践任务 6：实现 JOIN 操作

**目标**：对两张表执行内连接，按指定属性匹配行。

**核心代码实现**：

```java
private String handleJoin(String cmd) {
    // "JOIN tableOne AND tableTwo ON attrOne AND attrTwo"
    try {
        String upper = cmd.toUpperCase();
        // 解析：去掉 "JOIN "
        String rest = cmd.substring(5).trim();

        int andIdx = rest.toUpperCase().indexOf(" AND ");
        String tableName1 = rest.substring(0, andIdx).trim();
        rest = rest.substring(andIdx + 5).trim();

        int onIdx = rest.toUpperCase().indexOf(" ON ");
        String tableName2 = rest.substring(0, onIdx).trim();
        rest = rest.substring(onIdx + 4).trim();

        int and2Idx = rest.toUpperCase().indexOf(" AND ");
        String attr1 = rest.substring(0, and2Idx).trim();
        String attr2 = rest.substring(and2Idx + 5).trim();

        Table t1 = getTable(tableName1);
        Table t2 = getTable(tableName2);

        int col1 = t1.getColumnIndex(attr1);
        int col2 = t2.getColumnIndex(attr2);
        if (col1 == -1) return "[ERROR] Attribute '" + attr1 + "' not found in " + tableName1;
        if (col2 == -1) return "[ERROR] Attribute '" + attr2 + "' not found in " + tableName2;

        // 构建结果 header（格式：TableName.AttrName，排除 id 列）
        StringBuilder sb = new StringBuilder("[OK]\n");
        sb.append("id\t");  // 新生成的 id 列
        for (int i = 0; i < t1.getColumns().size(); i++) {
            if (i == 0) continue;  // 跳过 t1 的 id 列
            sb.append(tableName1).append(".").append(t1.getColumns().get(i)).append("\t");
        }
        for (int i = 0; i < t2.getColumns().size(); i++) {
            if (i == 0) continue;  // 跳过 t2 的 id 列
            sb.append(tableName2).append(".").append(t2.getColumns().get(i)).append("\t");
        }
        sb.append("\n");

        // 执行内连接：对 t1 的每行，找 t2 中所有匹配的行
        int newId = 1;
        for (ArrayList<String> row1 : t1.getRows()) {
            String joinKey = row1.get(col1);
            for (ArrayList<String> row2 : t2.getRows()) {
                if (row2.get(col2).equals(joinKey)) {
                    sb.append(newId++).append("\t");
                    // t1 行的非 id 列
                    for (int i = 1; i < row1.size(); i++) sb.append(row1.get(i)).append("\t");
                    // t2 行的非 id 列
                    for (int i = 1; i < row2.size(); i++) sb.append(row2.get(i)).append("\t");
                    sb.append("\n");
                }
            }
        }
        return sb.toString().trim();

    } catch (Exception e) {
        return "[ERROR] " + e.getMessage();
    }
}
```

---

### 实践任务 7：编写测试用例（仿照 ExampleDBTests）

**目标**：用 JUnit 测试数据库服务器的各种功能。

**核心代码实现**：

```java
import static org.junit.jupiter.api.Assertions.*;
import static org.junit.jupiter.api.Assertions.assertTimeoutPreemptively;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import java.time.Duration;

public class ExampleDBTests {
    private DBServer server;

    @BeforeEach
    public void setup() {
        server = new DBServer();  // 每次测试重新创建服务器实例
    }

    // 生成随机数据库名，避免测试间相互干扰
    private String generateRandomName() {
        String name = "";
        for (int i = 0; i < 10; i++) name += (char)(97 + Math.random() * 25);
        return name;
    }

    // 包装 handleCommand：加超时保护（防止无限循环）
    private String sendCommandToServer(String command) {
        return assertTimeoutPreemptively(Duration.ofMillis(1000),
            () -> server.handleCommand(command),
            "Server took too long (probably infinite loop)");
    }

    @Test
    public void testBasicCreateAndQuery() {
        String db = generateRandomName();
        sendCommandToServer("CREATE DATABASE " + db + ";");
        sendCommandToServer("USE " + db + ";");
        sendCommandToServer("CREATE TABLE marks (name, mark, pass);");
        sendCommandToServer("INSERT INTO marks VALUES ('Simon', 65, TRUE);");
        sendCommandToServer("INSERT INTO marks VALUES ('Rob', 35, FALSE);");

        String response = sendCommandToServer("SELECT * FROM marks;");
        assertTrue(response.contains("[OK]"));
        assertTrue(response.contains("Simon"));
        assertTrue(response.contains("Rob"));
    }

    @Test
    public void testTablePersistsAfterRestart() {
        String db = generateRandomName();
        sendCommandToServer("CREATE DATABASE " + db + ";");
        sendCommandToServer("USE " + db + ";");
        sendCommandToServer("CREATE TABLE marks (name, mark);");
        sendCommandToServer("INSERT INTO marks VALUES ('Simon', 65);");

        // 模拟服务器重启
        server = new DBServer();
        sendCommandToServer("USE " + db + ";");
        String response = sendCommandToServer("SELECT * FROM marks;");
        assertTrue(response.contains("Simon"), "数据应该在重启后持久存在");
    }

    @Test
    public void testWhereCondition() {
        String db = generateRandomName();
        sendCommandToServer("CREATE DATABASE " + db + ";");
        sendCommandToServer("USE " + db + ";");
        sendCommandToServer("CREATE TABLE marks (name, mark);");
        sendCommandToServer("INSERT INTO marks VALUES ('Simon', 65);");
        sendCommandToServer("INSERT INTO marks VALUES ('Rob', 35);");

        String response = sendCommandToServer("SELECT * FROM marks WHERE mark > 50;");
        assertTrue(response.contains("Simon"));
        assertFalse(response.contains("Rob"));
    }

    @Test
    public void testErrorOnNonExistentTable() {
        String db = generateRandomName();
        sendCommandToServer("CREATE DATABASE " + db + ";");
        sendCommandToServer("USE " + db + ";");

        String response = sendCommandToServer("SELECT * FROM nonexistent;");
        assertTrue(response.contains("[ERROR]"));
        assertFalse(response.contains("[OK]"));
    }

    @Test
    public void testIdAutoIncrement() {
        String db = generateRandomName();
        sendCommandToServer("CREATE DATABASE " + db + ";");
        sendCommandToServer("USE " + db + ";");
        sendCommandToServer("CREATE TABLE marks (name, mark);");
        sendCommandToServer("INSERT INTO marks VALUES ('Simon', 65);");
        sendCommandToServer("INSERT INTO marks VALUES ('Rob', 35);");

        // 删除第一行后，新插入的 id 不应该重用
        sendCommandToServer("DELETE FROM marks WHERE name == 'Simon';");
        sendCommandToServer("INSERT INTO marks VALUES ('Dave', 50);");

        String response = sendCommandToServer("SELECT id FROM marks WHERE name == 'Dave';");
        // Dave 的 id 应该是 3（不是 1，不重用已删除的 id）
        assertTrue(response.contains("3"));
    }
}
```

**关键点拆解：**
- `assertTimeoutPreemptively`：防止无限循环让测试挂起，1000ms 超时
- `generateRandomName()`：避免不同测试用相同的数据库名互相污染
- `server = new DBServer()` 在测试中模拟服务器重启，验证持久化
- 测试断言使用 `contains()`，因为输出格式各实现可能不同

---

## 🔍 3. 核心 API 与语法字典

---

### Java File I/O API

- `new File(path)` — 创建 File 对象（不创建实际文件）；`path` 应使用 `File.separator`
- `File.separator` — 平台相关路径分隔符（Windows: `\`, Linux/Mac: `/`）；**必须用这个，不要硬编码**
- `file.exists()` — 文件/目录是否存在；返回 `boolean`
- `file.isDirectory()` — 是否是目录
- `file.isFile()` — 是否是普通文件
- `file.mkdir()` — 创建单级目录；成功返回 `true`
- `file.mkdirs()` — 创建多级目录（包括不存在的父目录）
- `file.delete()` — 删除文件或**空**目录；成功返回 `true`
- `file.listFiles()` — 返回目录内所有条目的 `File[]`；目录为空或不存在时返回 `null`
- `file.listFiles(FilenameFilter filter)` — 按过滤器列出文件；`(dir, name) -> name.endsWith(".tab")`
- `file.getName()` — 返回文件名（不含路径）
- `file.getAbsolutePath()` — 返回绝对路径字符串

### BufferedReader / BufferedWriter

- `new BufferedReader(new FileReader(file))` — 创建带缓冲的文件读取器
- `reader.readLine()` — 读取一行（不含换行符）；文件末尾返回 `null`
- `new BufferedWriter(new FileWriter(file))` — 创建带缓冲的文件写入器
- `writer.write(String s)` — 写入字符串
- `writer.newLine()` — 写入平台相关的换行符（推荐用这个代替 `\n`）
- `writer.flush()` — 强制将缓冲区数据写入磁盘

### java.nio.file API（现代替代）

- `Files.createDirectories(Paths.get(path))` — 创建多级目录（已在 `DBServer` 构造器中使用）
- `Paths.get(path)` — 从字符串创建 `Path` 对象
- `Files.readAllLines(Path p)` — 读取文件所有行，返回 `List<String>`
- `Files.write(Path p, List<String> lines)` — 将字符串列表写入文件

### String 解析方法

- `str.trim()` — 去除首尾空白字符
- `str.strip()` — 同 trim()，但处理 Unicode 空白（Java 11+）
- `str.isBlank()` — 是否为空或全是空白（Java 11+）
- `str.split("\\s+")` — 按一个或多个空白字符分割（用于解析命令 token）
- `str.split("\t")` — 按 Tab 分割（用于解析 .tab 文件）
- `str.toUpperCase()` / `str.toLowerCase()` — 大小写转换
- `str.startsWith(prefix)` — 是否以指定字符串开头（用于命令分发）
- `str.indexOf(sub)` / `str.lastIndexOf(sub)` — 子串位置
- `str.substring(start, end)` / `str.substring(start)` — 截取子串
- `str.replace(old, new)` — 替换所有匹配（字面量）
- `str.equals(other)` / `str.equalsIgnoreCase(other)` — 字符串比较
- `str.contains(sub)` — 是否包含子串（用于 LIKE 比较）
- `String.join(delimiter, parts)` — 用分隔符连接字符串列表（用于写 .tab 文件）

### JUnit 测试 API

- `assertTrue(condition)` — 断言条件为真
- `assertFalse(condition)` — 断言条件为假
- `assertTrue(response.contains("Simon"))` — 检查响应包含特定内容
- `assertTimeoutPreemptively(Duration.ofMillis(1000), () -> ..., msg)` — 超时测试
- `fail(message)` — 强制让测试失败，用于 catch 中
- `@BeforeEach` — 每个 @Test 前运行

### 数值解析

- `Integer.parseInt(str)` — 字符串转 `int`；失败抛 `NumberFormatException`
- `Double.parseDouble(str)` — 字符串转 `double`；用于数值比较
- `String.valueOf(int)` — 整数转字符串（用于存储 id）

---

## ⚠️ 4. 魔鬼细节与避坑指南

---

**细节 1：永远用 `File.separator`，不要写 "/" 或 "\\"**

```java
// 错误（Windows 上可能出错）
String path = storageFolderPath + "/" + dbName + "/" + tableName + ".tab";

// 正确（跨平台）
String path = storageFolderPath + File.separator + dbName + File.separator + tableName + ".tab";
```

---

**细节 2：`id` 永远不重用，即使删除了行**

```java
// 错误：重新从1开始计数
table.nextId = table.rows.size() + 1;  // ← 删除行后 size 减小，导致 id 重用

// 正确：nextId = 已有最大id + 1（加载时扫描所有行求最大值）
int maxId = 0;
for (ArrayList<String> row : rows) {
    int id = Integer.parseInt(row.get(0));
    if (id > maxId) maxId = id;
}
this.nextId = maxId + 1;
```

---

**细节 3：每次修改后立即保存到磁盘**

```java
// 错误：只修改内存，服务器崩溃后数据丢失
table.insertRow(values);
// 忘记 saveToFile()！

// 正确：每次修改立即持久化
table.insertRow(values);
table.saveToFile(getTableFile(tableName));  // ← 必须！
```

---

**细节 4：服务器响应必须以 `[OK]` 或 `[ERROR]` 开头，绝对不能抛出异常到外部**

```java
// 错误：异常传播出 handleCommand，客户端收不到合规响应
public String handleCommand(String cmd) throws Exception { ... }

// 正确：捕获所有异常，转为 [ERROR] 字符串
public String handleCommand(String cmd) {
    try { ... }
    catch (Exception e) {
        return "[ERROR] Internal error: " + e.getMessage();
    }
}
```

---

**细节 5：`readLine()` 返回 `null` 表示文件结束，不是空字符串**

```java
// 错误：如果文件只有一行（header），第二次 readLine() 返回 null，会 NPE
String line = reader.readLine();
while (!line.equals("")) { ... }  // ← NullPointerException！

// 正确
String line;
while ((line = reader.readLine()) != null) { ... }
```

---

**细节 6：`split("\t")` 对末尾空字段不保留**

```java
// 数据行: "1\tBob\t"（末尾有 Tab）
String[] parts = "1\tBob\t".split("\t");
// parts.length == 2（不是3！末尾空字段被丢弃）

// 如果需要保留末尾空字段：
String[] parts = "1\tBob\t".split("\t", -1);
// parts.length == 3，parts[2] = ""
```

---

**细节 7：BNF 中 `==` 不是 SQL 标准的 `=`**

该项目的查询语言用 `==` 表示等于比较（不是赋值的 `=`），而 `=` 只在 `UPDATE SET` 的 `NameValuePair` 中作为赋值符号使用。混淆这两个会导致解析错误。

---

**细节 8：`CREATE TABLE` 时自动包含 `id` 列（用户无需指定）**

```sql
CREATE TABLE marks (name, mark, pass);
-- 实际存储的列：id, name, mark, pass（id 自动添加在最前面）
```

用户提供的列名列表不包含 `id`，服务器在创建表时自动插入 `id` 作为第0列。

---

**细节 9：JOIN 结果的 `id` 是全新生成的，不是原表的 `id`**

```
JOIN people AND sheds ON id AND PurchaserID;
```
结果表：
```
id    people.Name    people.Age    people.Email    sheds.Name    sheds.Height
1     Bob            21            bob@bob.net     Plaza         1200
2     Harry          32            ...             Excelsior     1000
3     Chris          42            ...             Dorchester    1800
```
- 结果表的 `id` 列是新生成的（1, 2, 3...），不是 `people.id` 也不是 `sheds.id`
- 原表的 `id` 列**不出现**在 JOIN 结果中
- 列名加上表名前缀：`tableName.columnName`

---

**细节 10：关键字大小写不敏感，但数据库/表名必须小写存储**

```sql
SELECT * FROM People;  -- 关键字 SELECT/FROM 不区分大小写
                       -- 表名 "People" 查找时折叠为 "people"
```

在实现时，查询关键字用 `toUpperCase()` 统一后匹配，而表名/数据库名用 `toLowerCase()` 后查找。

---

**细节 11：`listFiles()` 可能返回 `null`，必须检查**

```java
File dbDir = new File(dbPath);
File[] files = dbDir.listFiles();

// 错误：直接遍历，如果 null 会 NullPointerException
for (File f : files) { ... }

// 正确
if (files != null) {
    for (File f : files) { ... }
}
```

---

**细节 12：`DELETE` 和 `DROP` 的区别**

- `DELETE FROM table WHERE condition;` — 删除**行**，表结构保留
- `DROP TABLE tableName;` — 删除**整张表**（文件从磁盘删除）
- `DROP DATABASE dbName;` — 删除**整个数据库**（目录及所有文件删除）

不能混淆：`DELETE FROM tableName;` 没有 `WHERE` 子句是**语法错误**，应返回 `[ERROR]`。

---

**细节 13：`ALTER TABLE ... DROP` 不能删除 `id` 列**

```sql
ALTER TABLE marks DROP id;   -- 必须返回 [ERROR]
ALTER TABLE marks DROP mark;  -- 允许，返回 [OK]
```

实现时专门检查：`if (colName.equalsIgnoreCase("id")) return "[ERROR] Cannot drop the id column";`

---

**细节 14：`UPDATE` 不能修改 `id` 列**

```sql
UPDATE marks SET id=999 WHERE name=='Simon';  -- 必须返回 [ERROR]
UPDATE marks SET mark=99 WHERE name=='Simon'; -- 允许
```

---

**细节 15：没有 `USE` 时查询表应返回 `[ERROR]`**

```java
if (currentDatabase == null) {
    return "[ERROR] No database selected. Use 'USE <DatabaseName>' first.";
}
```
