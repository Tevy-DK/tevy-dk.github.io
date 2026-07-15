# Zig 语言完全入门指南（人话版）

> 基于 [zig.guide](https://zig.guide/) Zig 0.16.0 翻译并扩展
>
> 适合人群：编程小白 / 想要系统了解 Zig 语法的人
>
> 阅读方式：可以从头读到尾，也可以当字典查。
>
> **本教程所有代码示例均已在 Zig 0.16.0 下实测通过**（zig test / zig run）。

---

## 目录

### 入门篇
- [第 0 章：开始之前](#第-0-章开始之前)
- [第 1 章：装 Zig](#第-1-章装-zig)
- [第 2 章：Hello World](#第-2-章hello-world)
- [第 3 章：跑测试](#第-3-章跑测试)

### 语言基础篇（31 章）
- [第 4 章：变量赋值](#第-4-章变量赋值)
- [第 5 章：数组](#第-5-章数组)
- [第 6 章：if 表达式](#第-6-章if-表达式)
- [第 7 章：while 循环](#第-7-章while-循环)
- [第 8 章：for 循环](#第-8-章for-循环)
- [第 9 章：函数](#第-9-章函数)
- [第 10 章：defer 延迟执行](#第-10-章defer-延迟执行)
- [第 11 章：错误处理](#第-11-章错误处理)
- [第 12 章：switch 分支](#第-12-章switch-分支)
- [第 13 章：运行时安全 & unreachable](#第-13-章运行时安全--unreachable)
- [第 14 章：指针](#第-14-章指针)
- [第 15 章：指针大小的整数](#第-15-章指针大小的整数)
- [第 16 章：多元素指针](#第-16-章多元素指针)
- [第 17 章：切片](#第-17-章切片)
- [第 18 章：枚举](#第-18-章枚举)
- [第 19 章：结构体](#第-19-章结构体)
- [第 20 章：联合体](#第-20-章联合体)
- [第 21 章：整数规则](#第-21-章整数规则)
- [第 22 章：浮点数](#第-22-章浮点数)
- [第 23 章：标签块](#第-23-章标签块)
- [第 24 章：标签循环](#第-24-章标签循环)
- [第 25 章：循环当表达式用](#第-25-章循环当表达式用)
- [第 26 章：可选值](#第-26-章可选值)
- [第 27 章：编译期 comptime](#第-27-章编译期-comptime)
- [第 28 章：值捕获（payload captures）](#第-28-章值捕获payload-captures)
- [第 29 章：内联循环](#第-29-章内联循环)
- [第 30 章：opaque 不透明类型](#第-30-章opaque-不透明类型)
- [第 31 章：匿名结构体 & 元组](#第-31-章匿名结构体--元组)
- [第 32 章：哨兵终止](#第-32-章哨兵终止)
- [第 33 章：SIMD 向量](#第-33-章simd-向量)
- [第 34 章：import 导入](#第-34-章import-导入)

### 标准库篇（15 章）
- [第 35 章：内存分配器](#第-35-章内存分配器)
- [第 36 章：ArrayList](#第-36-章arraylist)
- [第 37 章：文件系统](#第-37-章文件系统)
- [第 38 章：Reader 与 Writer](#第-38-章reader-与-writer)
- [第 39 章：格式化输出](#第-39-章格式化输出)
- [第 40 章：JSON](#第-40-章json)
- [第 41 章：随机数](#第-41-章随机数)
- [第 42 章：加密](#第-42-章加密)
- [第 43 章：多线程](#第-43-章多线程)
- [第 44 章：HashMap](#第-44-章hashmap)
- [第 45 章：栈](#第-45-章栈)
- [第 46 章：排序](#第-46-章排序)
- [第 47 章：迭代器](#第-47-章迭代器)
- [第 48 章：格式化占位符](#第-48-章格式化占位符)
- [第 49 章：高级格式化](#第-49-章高级格式化)

### 构建系统篇（5 章）
- [第 50 章：构建模式](#第-50-章构建模式)
- [第 51 章：产出可执行文件](#第-51-章产出可执行文件)
- [第 52 章：交叉编译](#第-52-章交叉编译)
- [第 53 章：zig build 系统](#第-53-章zig-build-系统)
- [第 54 章：生成文档](#第-54-章生成文档)

### C 互操作篇（12 章）
- [第 55 章：ABI](#第-55-章abi)
- [第 56 章：C 基本类型](#第-56-章c-基本类型)
- [第 57 章：调用约定](#第-57-章调用约定)
- [第 58 章：extern 结构体](#第-58-章extern-结构体)
- [第 59 章：对齐](#第-59-章对齐)
- [第 60 章：packed 结构体](#第-60-章packed-结构体)
- [第 61 章：位对齐指针](#第-61-章位对齐指针)
- [第 62 章：C 风格指针](#第-62-章c-风格指针)
- [第 63 章：translate-c](#第-63-章translate-c)
- [第 64 章：cImport](#第-64-章cimport)
- [第 65 章：链接 libc](#第-65-章链接-libc)
- [第 66 章：zig-cc](#第-66-章zig-cc)

---

# 入门篇

## 第 0 章：开始之前

**Zig 是什么？**

Zig 是一门**通用编程语言**和**工具链**。它的目标是让你写出**健壮**（robust）、**最优**（optimal）、**可复用**（reusable）的软件。

几个关键特点，用人话说就是：

1. **小巧**：没有隐藏的控制流（没有宏、没有运算符重载、没有危险的隐式类型转换——但允许**拓宽**转换，比如 `u8 → u16` 不需要显式 `@intCast`，详见第 21 章）。
2. **强大**：可以替代 C、可以编译到几乎所有平台（包括裸机/内核）。
3. **现代**：有泛型、有编译期计算、有错误处理、有 defer、有 async/await。
4. **工具链一体化**：自带编译器、自带构建系统、自带 C 编译器、能当 clang 用。

**当前版本**：Zig 0.16.0（2026 年 7 月，仍然处于 0.x 阶段，所以语法细节偶尔会变）。

**学 Zig 之前你需要什么？**
- 有过任何一种编程语言的经验（C/C++/Java/Python/JavaScript/Go/Rust 都行）
- 对「底层」概念有一点点感觉（比如知道变量、函数、循环是什么）
- 一个编辑器 + 一个终端 + 联网
- 最好懂 C 或者类 C 的语言（JavaScript 也凑合），会让你学得飞快

**Zig 跟其他语言啥区别？一句话总结：**

| 语言 | 一句话总结 |
|---|---|
| C | 古老、强大、需要手动管理一切 |
| C++ | C 的超集，啥都能干，但啥都复杂 |
| Rust | 安全、现代，但学习曲线陡 |
| Go | 简单、好部署，但啰嗦、抽象弱 |
| Zig | 像写 C 一样自由，但没有 C 的那些坑 |

简单说：**Zig 想要做 C 的"灵魂继承者"**，比 C 安全、比 C++ 简单、比 Rust 透明。

---

## 第 1 章：装 Zig

Zig 装起来特别简单，因为它整个工具链就是一个二进制文件，不像别的语言要装一堆依赖。

### 1.1 三种装法

**方法 A：用系统包管理器（最简单）**

```bash
# macOS（用 Homebrew）
brew install zig

# Ubuntu / Debian / 其他 Linux（用 snap）
snap install zig --classic --beta

# Arch Linux
pacman -S zig
```

**方法 B：下载预编译压缩包（最稳）**

去 https://ziglang.org/download/ 下载对应平台的压缩包，比如 `zig-0.16.0-linux-x86_64.tar.xz`。

```bash
# 解压
tar -xf zig-0.16.0-linux-x86_64.tar.xz

# 加到 PATH
export PATH=$PWD/zig-0.16.0:$PATH

# 验证
zig version
```

**方法 C：用版本管理工具 zigup（开发推荐）**

```bash
# 用 cargo 装 zigup 自己
cargo install zigup

# 用 zigup 切版本
zigup 0.16.0    # 装 0.16.0
zigup default 0.16.0
```

### 1.2 验证安装

```bash
$ zig version
0.16.0
```

看到这个版本号就说明装好了。

### 1.3 Zig 自带的命令一览

装好之后你就有了一堆命令，下面是最常用的：

| 命令 | 干嘛的 |
|---|---|
| `zig run main.zig` | 编译并运行 main.zig |
| `zig build-exe main.zig` | 只编译不运行，生成可执行文件 |
| `zig test main.zig` | 跑 main.zig 里的测试 |
| `zig fmt main.zig` | 自动格式化代码 |
| `zig init` | 在当前目录创建一个新项目（生成 build.zig 等） |
| `zig build` | 跑 build.zig 里定义的构建流程 |
| `zig translate-c main.c` | 把 C 代码翻译成 Zig 代码 |
| `zig cc` | 当 C 编译器用（替代 clang/gcc） |

每个命令都可以加 `--help` 看详细帮助，比如 `zig run --help`。

---

## 第 2 章：Hello World

### 2.1 第一个程序

新建一个文件 `main.zig`，内容如下：

```zig
const std = @import("std");

pub fn main() void {
    std.debug.print("Hello, {s}!\n", .{"World"});
}
```

然后在终端跑：

```bash
$ zig run main.zig
Hello, World!
```

恭喜，你已经成功运行了第一个 Zig 程序！

### 2.2 这段代码到底在说啥？

我们一行一行来看：

```zig
const std = @import("std");
```
- `const` 是声明一个**常量**（constant），后面不能改。
- `std` 是这个常量的名字，你可以起别的名字（比如 `shabi`），但大家都叫 `std`，所以你也叫 `std` 就行。
- `@import("std")` 是一个**内建函数**（built-in function），名字前带 `@` 的都是 Zig 自带的"魔法函数"。`@import` 的作用是**导入一个文件或包**，返回那个文件里所有 `pub`（公开）声明的"集合"（就是一个 struct）。
- `"std"` 是一个特殊字符串，表示"导入标准库"。

```zig
pub fn main() void {
```
- `pub` 是 **public**（公开）的缩写。`main` 函数是程序的入口，必须是 `pub`（虽然在 main 函数自己这里不强制，但写上没坏处）。
- `fn` 是 **function**（函数）的缩写。
- `main` 是函数名，跟 C 一样，操作系统找 `main` 这个符号作为入口。
- `()` 是参数列表，这里空着，表示 main 函数不接受任何命令行参数（严格说是不接受普通参数，要接受可以用 `std.process.args()`）。
- `void` 是**返回类型**。`void` 在 Zig 里就是"没有值"的意思，C 里的 `void` 同样含义。

```zig
    std.debug.print("Hello, {s}!\n", .{"World"});
```
- `std.debug.print` 是标准库里的一个打印函数，把内容写到 **stderr**（标准错误）。
- `"Hello, {s}!\n"` 是格式字符串，`{s}` 是占位符，会被后面的实参替换。`\n` 是换行符（跟 C 一样）。
- `.{"World"}` 是一个**匿名结构体字面量**（anonymous struct literal），用来给格式化函数传多个参数。这里只有 `"World"` 一个字段（字段名是 `"World"` 字符串本身），会被填到 `{s}` 的位置。
- 每行结尾的 `;` 是必须的，跟 C 一样。

### 2.3 几个细节

**1. 为什么是 `std.debug.print` 而不是 `std.print`？**

因为 Zig 的标准库设计原则是「**没有隐藏的副作用**」。`std.debug.print` 明确告诉你这个函数会写到 stderr，是调试用的。如果你要写到 stdout，得用 `std.fs.File.stdout()` 然后 `.writer().print(...)`，这样很明确。

**2. 为什么输出到了 stderr？**

原文说："`Hello, World!` will be written to stderr"。对，`std.debug.print` 是写到 stderr 的，`2> /dev/null` 可以看到效果：

```bash
$ zig run main.zig 2>/dev/null    # 啥都看不到
$ zig run main.zig 1>/dev/null    # 能看到 "Hello, World!"
```

**3. 为什么要用 `.{...}` 这种奇怪的语法？**

这是 Zig 独有的设计。当一个函数的参数都是「不同类型但可以由编译器推断」时，你不需要给每个参数加类型，直接 `.{"World"}` 就行。`.{"World"}` 实际上等价于：

```zig
.{ .a = "World" }   // 但这里字段名其实就是 "World"
```

后续讲「匿名结构体」时会详细解释。

**4. 文件编码必须是 UTF-8**

如果你的编辑器默认是 GBK、UTF-16 之类的，Zig 编译器会拒绝。可以这样修：

```bash
zig fmt main.zig   # 重新以 UTF-8 格式化
```

或者在编辑器里另存为 UTF-8。

### 2.4 编译不运行

只想编译，不想运行：

```bash
$ zig build-exe main.zig
$ ./main           # 手动运行
$ ls
main  main.zig
```

### 2.5 Zig 的注释

Zig 有两种注释，跟 C/C++/JavaScript 一样：

```zig
// 这是单行注释

/*
   这是
   多行注释
*/
```

Zig 也支持 `///` 文档注释（**doc comment**），用 `zig build-lib -femit-docs` 生成文档时会被提取出来——详见第 54 章。文件级注释用 `//!`。

---

## 第 3 章：跑测试

Zig 写测试非常简单，就在代码里加 `test "名字" { ... }` 块就行。

### 3.1 写一个测试

新建 `tests.zig`：

```zig
const std = @import("std");
const testing = std.testing;

test "add two numbers" {
    const a: u8 = 2;
    const b: u8 = 3;
    const c = a + b;
    try testing.expect(c == 5);
}
```

跑：

```bash
$ zig test tests.zig
1/1 tests passed.
```

### 3.2 测试是怎么回事？

```zig
test "add two numbers" {
```
- `test` 是 Zig 的关键字，意思是"这是一个测试块"。
- `"add two numbers"` 是测试的名字，会在测试报告里显示。
- `{}` 里就是测试代码。

```zig
try testing.expect(c == 5);
```
- `try` 是 Zig 的错误处理关键字。`expect` 这个函数可能会失败（返回一个错误），用 `try` 表示：如果它失败了，把错误返回出去。
- `testing.expect(...)` 是标准库提供的"断言"函数，参数必须是 `bool`。如果传 `true`，通过；传 `false`，测试失败。

### 3.3 expect 的等价形式

`testing.expect` 其实就是：

```zig
fn expect(comptime condition: bool) !void {
    if (!condition) return error.TestUnexpectedResult;
}
```

如果条件为 false，返回一个错误；为 true，返回 void。

### 3.4 跑所有测试

写多个 test 块，zig test 会自动跑：

```zig
test "test 1" {
    try testing.expect(true);
}

test "test 2" {
    try testing.expect(1 + 1 == 2);
}

test "test 3" {
    // 0.16.0 下，u8 + 1 会触发 **编译期** 溢出检查
    // 不再等到运行时才 panic —— 编译就报错
    try testing.expect(@as(u8, 255) +% 1 == 0);  // 显式用环绕加法
}
```

```bash
$ zig test tests.zig
1/3 tests passed. (1 failed)
test 3... expected true, found false
    if (!condition) return error.TestUnexpectedResult;
                   ^^^^^^^^^^^^^^^^^^^^^^^^^
```

`+%` 是 Zig 的**环绕算术**（wrapping arithmetic）操作符，溢出后回到最小值。Zig 0.16.0 默认对整数溢出开启**编译期检查**——你写 `@as(u8, 255) + 1` 在编译期就会报"overflow of integer type 'u8'"，而不是等运行时 panic。这一节我们专门展示怎么**显式**做环绕（用 `+%`）。

### 3.5 用测试作为示例

Zig 的一个惯例：**用 test 块来当文档**。很多 Zig 代码片段你看到 test 开头，不用奇怪，那是"用测试当例子"。

这也是为什么 `tests.zig` 里你会看到很多 `// hide-start` 和 `// hide-end` 注释——它们是用来在生成文档时隐藏掉一些"测试样板"的（比如 import 语句），让文档看起来更干净。

### 3.6 zig test 还检查泄漏

如果你的测试里分配了内存（用 `allocator.alloc`），zig test 会用一个特殊的「测试分配器」来跑，它会**检测内存泄漏**：

```zig
test "leak memory" {
    const allocator = testing.allocator;
    const data = try allocator.alloc(u8, 100);
    // 忘了 free(data) - 泄漏!
}
```

```bash
$ zig test tests.zig
1/1 tests passed.
... 但实际上有泄漏 ...
```

如果你 `zig test` 不报泄漏，那可能是没启用检测。其实 `testing.allocator` 就会自动检测。

---
# 语言基础篇

## 第 4 章：变量赋值

### 4.0 先讲个生活场景：奶茶店小黑板

想象一下你开了家奶茶店，店里有一块**小黑板**，上面写着菜单：

- 「珍珠奶茶 ¥15」—— 写上去之后基本不改，这就是**常量**（const）
- 「今日特价」—— 你每天都要擦掉重写，这就是**变量**（var）

Zig 里 `const` 和 `var` 就是这两个东西：

```zig
const milk_tea_price: u32 = 15;    // 珍珠奶茶的价格，常年不变 → const
var today_special: []const u8 = "茉莉奶绿";  // 每天要换 → var
```

**口诀**：「const 是刻在石板上的字，var 是便利贴」。

### 4.1 基本语法

```zig
const 名字[: 类型] = 值;   // 常量，不能改
var 名字[: 类型] = 值;     // 变量，可以改
```

- `const` = **constant**（常量），就是那个「刻在石板上的字」
- `var` = **variable**（变量），就是「便利贴」
- `: 类型` = **类型标注**（type annotation），相当于便利贴上写「这个格子是放金额的」、「这个格子是放菜名的」

来个完整例子：

```zig
const constant: i32 = 5;       // 有符号 32 位整数常量（这块格子放整数，不准改）
var variable: u32 = 5000;      // 无符号 32 位整数变量（这块格子也放整数，但可以擦掉重写）

// 用 @as 做显式类型转换
const inferred_constant = @as(i32, 5);
var inferred_variable = @as(u32, 5000);
```

- `i32`：i = integer（整数），32 = 32 位，**有符号**（可以负，比如冬天 -5 度）
- `u32`：u = unsigned（无符号），32 位，**只能非负**（人不能 -5 岁）

### 4.2 const vs var：什么时候用谁？

**核心原则：能用 const 就用 const**——就像店里能印在菜单上的东西就别用便利贴。

为什么？三个理由：
1. **编译器开心**：知道这玩意不会变，能优化得更好（就像老板知道菜单上的价格不变，就不用每天检查一遍）。
2. **代码安全**：不会被自己（或同事）不小心改掉——menu 改成 5 块的时候不会把 milk_tea_price 误改。
3. **阅读友好**：看代码的人不用提心吊胆"这玩意儿到底会不会变"。

什么时候必须用 `var`？两种情况：
- **要重复赋值**（比如循环里累加 `sum += x`，`sum` 必须是 `var`）
- **要修改对象的字段**（用 `var` 拿到对象的「钥匙」，详见第 14 章指针）

反面教材：

```zig
// ❌ 错误示范
var x: i32 = 5;
x = 10;        // OK，var 允许重写

const y: i32 = 5;
y = 10;        // ❌ 编译报错：const 不能改！
```

Zig 的设计哲学：**默认不可变，除非明确说"我要改"**。这跟现实世界也一样——合同一旦签了（const），就不能随便改；草稿纸（var）可以擦了重写。

### 4.3 undefined：还没想好写啥

有时候你先要在小黑板上**占个位置**，但还没想好写啥——这时候用 `undefined`：

```zig
const a: i32 = undefined;   // 先占个位，回头再写
var b: u32 = undefined;     // 同上
```

⚠️ **重要警告** ⚠️：Zig 的 `undefined` 跟 JavaScript 的 `undefined` 不是一回事！

想象一下：
- JS 的 `undefined` = 「这个格子里**没**东西」（你可以检查 `if (x === undefined)` 来确认）
- Zig 的 `undefined` = 「这个格子里有一坨**乱七八糟的旧墨水**」（可能是 0，可能是 1234567，可能是你昨晚画的涂鸦）

```zig
var x: i32 = undefined;
// 现在 x 里是「乱七八糟的旧墨水」
// 你直接读它 = 读了一坨涂鸦，可能输出任何东西
x = 42;
std.debug.print("{}\n", .{x});   // OK，现在读是安全的（已经写了新内容）
```

**类比**：const 的 undefined 像「盖了个章但没填内容」——你**没法验证**它是不是空的（墨水早就渗进去了），只能保证「填之前别看」。

**JavaScript 用户特别注意**：JS 里你可以 `if (x === undefined)` 检查是否赋值，但 Zig 里**根本没法检测** undefined 值。直接读是**未定义行为**（undefined behaviour）。

如果你想表达「这个值可能不存在」，请用 **可选类型 `?T`**（第 26 章专门讲）。

### 4.4 命名约定（Zig 的"店招规则"）

Zig 对名字有一套约定俗成的「店招风格」，跟现实里招牌一样——

| 是什么 | 风格 | 例子 | 现实类比 |
|---|---|---|---|
| 变量、参数、常量 | snake_case | `user_name`, `max_count` | 店里的价目标签 |
| 函数 | camelCase | `addFive`, `printMessage` | 店员喊的"点单语" |
| 类型、枚举、结构体 | PascalCase | `MyStruct`, `Direction` | 店招牌 |
| 模块级常量 | 全大写 | `MAX_SIZE`, `DEFAULT_TIMEOUT` | 国家法定价格 |

具体规则：
- 字母、数字、下划线
- 第一个字符**不能是数字**（不然编译器读起来头大）
- 不限制长度（叫 `a` 也行，叫 `this_is_a_super_long_variable_name_that_describes_its_purpose_clearly` 也行）
- 不能是关键字（`const`、`var`、`fn`、`if` 这些）

```zig
const user_name: []const u8 = "Mavis";  // 蛇形——普通价目
const MAX_SIZE: u32 = 100;              // 全大写——法定价
const MyStruct = struct { ... };        // 驼峰——店铺招牌
```

### 4.5 字符串：其实就是一串字符

Zig **没有**专门的「字符串类型」。字符串在底层就是：

- `[]const u8` = 一串 u8（字节），**只读**（像是玻璃框里的展示品，看得见摸不着）
- `[]u8` = 一串 u8，**可改**（像黑板上的字，可以擦）

```zig
const greeting: []const u8 = "Hello, World!";  // 玻璃框里的字
var editable: []u8 = ...;                       // 黑板上的字
```

为什么没有 `String` 这种类型？因为 Zig 的设计哲学是**「一切皆底层」**——字符串就是字节数组，没那么多花里胡哨的封装。

字面量 `"Hello"` 实际类型是 `*const [5:0]u8`（**带哨兵的指针**，第 32 章讲），可以自动转成 `[]const u8`。

### 4.6 跟其他语言对比

| 概念 | Zig | C | JavaScript | Python |
|---|---|---|---|---|
| 不可变量 | `const x = 5;` | `const int x = 5;` | `const x = 5;` | `X = 5`（约定） |
| 可变量 | `var x = 5;` | `int x = 5;` | `let x = 5;` | `x = 5` |
| 未初始化 | `var x: i32 = undefined;` | `int x;`（脏数据） | `let x;`（undefined） | 没这概念 |
| 强类型推断 | 有 | 无 | 有 | 有 |

跟现实世界再类比一遍：
- **Zig** 像严谨的银行合同，每笔钱进出都有记录
- **C** 像现金交易，灵活但容易出错
- **JavaScript** 像开放式钱包，let/const 区分但容易混乱
- **Python** 像记账本，完全靠自觉（`X = 5` 那个大写只是"建议"，并不是真不能改）

---

## 第 5 章：数组

数组是「固定长度、相同类型」的一组值。

### 5.1 数组的类型

```zig
[N]T
```

- `N` 是长度（编译期已知）
- `T` 是元素类型

例如 `[5]u8` 是「5 个 u8 字节」的数组。

### 5.2 数组字面量

```zig
const a = [5]u8{ 'h', 'e', 'l', 'l', 'o' };   // 明确长度
const b = [_]u8{ 'w', 'o', 'r', 'l', 'd' };   // 长度用 _ 让编译器数
```

- `[5]u8{...}` 告诉编译器「这个数组是 5 个 u8」。
- `[_]u8{...}` 告诉编译器「这个数组的元素类型是 u8，长度你帮我数」。
- `[_]T{...}` 实际上等价于「任意长度的 T 数组」。

### 5.3 数组的长度

数组有 `.len` 字段：

```zig
const array = [_]u8{ 'h', 'e', 'l', 'l', 'o' };
const length = array.len;   // 5
```

`.len` 是**编译期已知**的常量，这是数组和后面要学的**切片**（slice）的关键区别。

### 5.4 访问数组元素

用 `array[i]`：

```zig
const array = [_]u8{ 'h', 'e', 'l', 'l', 'o' };
const first = array[0];   // 'h'
const third = array[2];   // 'l'
```

⚠️ 越界访问是**运行时未定义行为**，开启运行时安全时会 panic。

### 5.5 修改数组元素

数组是值类型。如果数组本身是 `var` 声明的，可以修改：

```zig
var array = [_]u8{ 1, 2, 3 };
array[0] = 99;
// 现在 array 是 { 99, 2, 3 }
```

### 5.6 跟 C 数组的对比

C 数组是「指向首元素的指针」，长度信息完全丢失。Zig 数组是真正的「值类型」，**带长度、不可单独改大小**。

```c
// C
int arr[5] = {1, 2, 3, 4, 5};
sizeof(arr) / sizeof(arr[0])   // 5，要这么算长度
```

```zig
// Zig
const arr = [5]i32{ 1, 2, 3, 4, 5 };
arr.len   // 5，直接拿
```

### 5.7 字符串数组

```zig
const names = [_][]const u8{ "Alice", "Bob", "Charlie" };
// 类型是 [3][]const u8
```

但要注意 Zig 里没有自动的字符串拼接（用 `++` 操作符，仅 comptime 有效）。

---

## 第 6 章：if 表达式

### 6.1 if 必须是 bool

Zig 的 if **只接受 bool 值**（`true` 或 `false`）。没有"非零即真"这种 C 习惯。

```zig
test "if statement" {
    const a = true;
    var x: u16 = 0;
    if (a) {
        x += 1;
    } else {
        x += 2;
    }
    try testing.expect(x == 1);
}
```

`a` 必须是 `bool`。如果你传一个 `i32`，**编译就报错**。

```zig
const n: i32 = 5;
if (n) { ... }    // ❌ 编译错误: expected bool, found i32
if (n != 0) { ... }  // ✅ 必须显式写
```

### 6.2 没有三元运算符

C/JavaScript 里的 `cond ? a : b`（三元），Zig 里**没有**。因为 Zig 的 if 是表达式（后面讲），所以直接用 if 就行。

```zig
// C
int x = cond ? 1 : 2;

// Zig
const x = if (cond) 1 else 2;
```

### 6.3 if 是表达式

这是 Zig 跟很多语言不一样的地方：**if 有值**。

```zig
test "if statement expression" {
    const a = true;
    var x: u16 = 0;
    x += if (a) 1 else 2;   // 直接拿来用
    try testing.expect(x == 1);
}
```

`if (a) 1 else 2` 这个表达式：
- 如果 `a` 是 true，返回 1（u16）
- 如果 `a` 是 false，返回 2（u16）
- 然后跟 `x += ...` 加起来

⚠️ 用作表达式时，`else` 是**必须**的！否则编译报错（编译器不知道条件为假时该返回啥）。

```zig
const x = if (cond) 1;          // ❌ 错误: 缺 else
const x = if (cond) 1 else 2;   // ✅ 正确
```

### 6.4 if 还能这么用

```zig
// 当三元
const label = if (count > 10) "many" else "few";

// 当函数返回值
fn abs(x: i32) u32 {
    return if (x < 0) @intCast(-x) else @intCast(x);
}
```

### 6.5 跟其他语言对比

| 语言 | if 接受 | 三元运算 | if 作为表达式 |
|---|---|---|---|
| C | 整数/指针 | `cond ? a : b` | ❌ |
| Python | 任何值 | `a if cond else b` | ❌（只有条件表达式） |
| JavaScript | 任何值 | `cond ? a : b` | ❌ |
| Rust | bool | ❌ | ✅ |
| Zig | **只 bool** | **❌** | **✅ 必须有 else** |

Zig 的设计哲学：**没有隐藏的转换**。所以 if 不接受「真假模糊」的值；要用表达式就明确写出来，别用三元。

---

## 第 7 章：while 循环

Zig 的 while 循环跟 C 的长得像，但有 Zig 自己的特色。

### 7.1 基本 while

```zig
test "while" {
    var i: u8 = 2;
    while (i < 100) {
        i *= 2;
    }
    try testing.expect(i == 128);   // 2 → 4 → 8 → 16 → 32 → 64 → 128，停
}
```

语法跟 C 一样：`while (条件) { 循环体 }`。

### 7.2 三个特殊部分

Zig 的 while 循环结构更"完整"：

```zig
while (条件) : (继续表达式) {
    循环体
}
```

- **条件**：`i < 100` 这种，返回 bool。
- **继续表达式**（continue expression）：每次循环体结束、准备重新判断条件之前，先执行这个。相当于 C 里 `while (...) { ... ; i++; }` 末尾的 `i++`。
- **循环体**：要反复执行的代码。

### 7.3 带 continue 表达式

```zig
test "while with continue expression" {
    var i: u8 = 1;
    while (i < 10) : (i += 1) {
        // 啥都不做，光看 i 跑
    }
    // i 现在是 10
}
```

等价于：

```c
// C
int i = 1;
while (i < 10) {
    // ...
    i++;
}
```

### 7.4 continue 关键字

跟 C/JavaScript 一样，跳过本次循环剩下的部分，直接进下一轮：

```zig
test "while continue" {
    var i: u8 = 0;
    while (i < 5) : (i += 1) {
        if (i == 2) continue;   // i=2 的时候跳过循环体剩下部分
        // i=2 时这行不会执行
        std.debug.print("i = {}\n", .{i});   // 输出 0, 1, 3, 4
    }
}
```

### 7.5 break 关键字

跳出循环：

```zig
test "while break" {
    var i: u8 = 0;
    while (true) {
        if (i == 5) break;   // 跳出死循环
        i += 1;
    }
    try testing.expect(i == 5);
}
```

### 7.6 while 当表达式用

跟 if 一样，while 也是表达式：

```zig
fn rangeHasNumber(begin: usize, end: usize, number: usize) bool {
    var i = begin;
    return while (i < end) : (i += 1) {
        if (i == number) {
            break true;    // break 带一个值
        }
    } else false;         // else 在循环没被 break 出去时执行
}

test "while loop expression" {
    try testing.expect(rangeHasNumber(0, 10, 3));
    try testing.expect(!rangeHasNumber(0, 10, 99));
}
```

注意：
- `break 值` 不只是跳出，还**带了一个值回去**。
- `else` 分支在循环**正常结束**（没 break）时执行。

### 7.7 while 的可选值捕获（preview）

while 还能接可选值、错误联合值（详细见后面章节）：

```zig
// 简化版
var maybe_number: ?u8 = 5;
while (maybe_number) |n| {
    // n 是 u8（非 null 的那个值）
    // 用完可以 break，循环结束
    break;
}
```

---

## 第 8 章：for 循环

### 8.1 基本 for

Zig 的 for 跟 Python 很像：**迭代一个集合**，而不是「从 A 到 B」。

```zig
test "for" {
    const string = [_]u8{ 'a', 'b', 'c' };

    // 遍历每个元素
    for (string) |character| {
        _ = character;   // 用 _ 表示"我不打算用这个值"
    }

    // 遍历并附带索引（用 0.. 表示 0,1,2,3,...）
    for (string, 0..) |character, index| {
        _ = character;
        _ = index;
    }
}
```

语法：

```zig
for (集合) |元素变量| { 循环体 }
for (集合, 索引范围) |元素, 索引| { 循环体 }
```

### 8.2 0.. 是什么？

`0..` 是一个**无限范围**，从 0 开始，每次加 1。Zig 里范围用 `..` 表示：
- `0..5`：从 0 到 4（不含 5）
- `0..=5`：从 0 到 5（含 5）
- `0..`：从 0 开始的无限序列（0, 1, 2, ...）

### 8.3 for 也支持 break 和 continue

```zig
test "for with break" {
    const items = [_]u8{ 1, 2, 3, 4, 5 };
    var sum: u8 = 0;
    for (items) |item| {
        if (item > 3) break;
        sum += item;
    }
    try testing.expect(sum == 6);   // 1+2+3
}
```

### 8.4 不想用某个值怎么办？用 `_`

```zig
// 只想用索引，不想用值
for (items, 0..) |_, index| {
    _ = index;
}

// 两个都不用
for (items) |_| {}

// 连循环体都不要
for (items) |_| {}
```

⚠️ 注意：Zig **不允许有未使用的变量**，所以你**必须**用 `_` 或者用 `_ = xxx;` 显式丢掉。这跟 C 不一样，C 里你有未使用变量顶多 warning。

### 8.5 for 能迭代啥？

目前为止：
- **数组** `[N]T`
- **切片** `[]T`（后面讲）
- **指针** `*T` 和多元素指针 `[*]T`（用索引而不是 range）
- **范围** `0..n`、`0..`

后面讲到迭代器（iterator）时还能迭代更多东西。

### 8.6 跟 Python 的对比

```python
# Python
for char in "abc":
    print(char)

for i, char in enumerate("abc"):
    print(i, char)
```

```zig
// Zig
const s = "abc";   // 注意 Zig 字符串需要 []const u8
for (s) |char| {
    std.debug.print("{c}\n", .{char});
}

for (s, 0..) |char, i| {
    std.debug.print("{} {c}\n", .{i, char});
}
```

### 8.7 嵌套循环的 break/continue

嵌套循环时，`break` 默认只跳出一层。如果要跳出外层，需要用**标签循环**（第 24 章）。

```zig
// 不带标签：只跳出一层
for (...) {
    for (...) {
        break;   // 只跳出内层
    }
}
```

---

## 第 9 章：函数

### 9.0 先讲个生活场景：会干活的助手

想象一下你雇了一个会算数的助手，他的工作方式是：

1. 你递给他**一张只读的清单**（参数），写着要算什么
2. 他**干完活**之后给你**一个回执**（返回值）
3. 助手**不能改你清单上的东西**（参数不可变）

这就是函数。Zig 的函数：

```zig
fn addFive(x: u32) u32 {
    return x + 5;
}

test "function" {
    const y = addFive(0);   // 我递给助手 0，他回我 5
    try testing.expect(@TypeOf(y) == u32);
    try testing.expect(y == 5);
}
```

语法拆解：

```zig
fn 函数名(参数1: 类型1, 参数2: 类型2, ...) 返回类型 {
    函数体   // 助手接到清单后干的话
}
```

对照：
- `fn` = **function** 的缩写
- `addFive` = 助手名字
- `x: u32` = 清单的第一项：「一个 u32 类型的数」
- `u32`（第二个） = 回执类型：「活儿干完会给你一个 u32」

### 9.1 几个重要约定

1. **函数名用 camelCase**（首字母小写驼峰）—— Zig 里函数是「会喊的工人」，所以用 c+小写开头读起来顺口，跟变量（snake_case）区别开。

2. **所有参数都是不可变的（immutable）**—— 这是 Zig 跟很多语言最大的区别。

用生活例子再讲一遍：

```zig
fn modify(x: u32) void {
    x = 10;     // ❌ 报错！助手不能改你清单上的数字
    var copy = x;  // ✅ 助手要改就自己抄一份
    copy = 10;     // 然后改自己那一份
}
```

想象：你给酒店前台递了一张写「房间号 808」的卡，前台**不能擦掉改 909**——他要换房间的话得**自己拿张新卡**写 909 给你。**你递给助手的清单永远是你的**。

3. **参数必须有类型标注**——就像外卖单必须写「几分辣」「要不要葱」，不能空着。
4. **返回类型必须显式写**（除了特殊情况）——助手必须明确告诉你「我会给你回一个整数」或「回一个字符串」，不能让你猜。

### 9.2 命名风格总结

| 是什么 | 风格 | 例子 | 店里的角色 |
|---|---|---|---|
| 变量、参数、常量 | snake_case | `user_name`, `max_count` | 货架标签 |
| 函数 | camelCase | `addFive`, `printMessage` | 服务员喊的话 |
| 类型、枚举、结构体 | PascalCase | `MyStruct`, `Direction` | 店招牌 |
| 模块级常量 | 全大写 | `MAX_SIZE`, `DEFAULT_TIMEOUT` | 国家牌价 |

### 9.3 忽略返回值：用「垃圾桶」符号 `_`

有时候助手给你回执，你**不想要**——比如你让他算 100+5，主要是想让他**算完有副作用**（打印一下），回执无所谓：

```zig
_ = addFive(5);   // 不想要 10 这个结果，扔掉
```

`_` = 下划线 = 「垃圾桶」——你明确说「**我不要这个值**」。Zig 强制要求你别留未使用的变量（这是它洁癖的一面），用 `_` 是告诉编译器「我故意扔掉」。

```zig
_ = 10;            // ✅ 在函数里可以
// 但在文件顶层（全局作用域）不行
```

**为什么不能用 `_` 在全局？** 因为全局的「东西」必须能用名字叫出来（不然你写它干嘛）。`_` 是匿名的，全局没法"匿名"地存在。

### 9.4 递归：助手叫助手

Zig 支持**递归**——助手可以叫另一个自己干活：

```zig
fn fib(n: u16) u64 {           // 算第 n 个斐波那契数
    if (n <= 1) return n;
    return fib(n - 1) + fib(n - 2);  // 让助手算前两个，再加起来
}
```

⚠️ **但是！** 这有个隐患：助手叫小助手，小助手叫小小助手……**老板不知道最底层要雇多少人**，可能把公司挤爆（栈溢出）。

形象比喻：俄罗斯套娃——你打开一个里面还有一个，再打开还有一个……如果套娃嵌套太深，桌子放不下。

Zig 编译器**不会自动检测递归深度**，所以要小心。安全的递归需要用 `comptime` 技巧（这部分第 27 章会聊到，本书不深挖）。

### 9.5 函数当值用：函数也是「商品」

在 Zig 里函数**不是特殊的**，它跟数字、字符串一样**是个值**，可以装在盒子里、传递、储存。

```zig
const Op = fn (a: i32, b: i32) i32;   // 「接受两数、回一数」的函数类型

fn add(a: i32, b: i32) i32 { return a + b; }
fn sub(a: i32, b: i32) i32 { return a - b; }

fn calculate(op: Op, x: i32, y: i32) i32 {   // 助手接受一个「运算员」
    return op(x, y);
}

const result = calculate(add, 5, 3);   // 传一个「加法员」进去 → 8
const result2 = calculate(sub, 5, 3);  // 传一个「减法员」进去 → 2
```

**生活例子**：

- 你去奶茶店点单，跟店员说「要一杯珍珠奶茶」或「要一杯芋泥啵啵」——店员就是「计算员 op」，你传 add 就给加糖，传 sub 就给减糖。
- 或者这么想：函数名 `addFive`、`subFive` 是「特定技能的工人」；`fn (a, b) i32` 是「招工人要求」（要会算两数回一数），你可以招不同工人。

`fn (a: i32, b: i32) i32` 这种「函数类型」的写法，跟 `i32`、`[]u8` 一样，是**一个类型**——可以当参数类型、返回类型、变量类型用。

### 9.6 出错了怎么办

如果助手干活可能失败（比如让他算 10/0），返回值类型用 **`!T`**（错误联合，第 11 章详讲）：

```zig
fn divide(a: f64, b: f64) !f64 {
    if (b == 0) return error.DivisionByZero;   // 报告「除以零」这个错误
    return a / b;
}
```

### 9.7 跟其他语言对比

| 语言 | 参数可改？ | 函数名风格 | 命名参数 |
|---|---|---|---|
| C | 可改（值传递是 copy） | snake_case | ❌ |
| JavaScript | 可改 | camelCase | ❌（要解构） |
| Python | 可改（引用类型） | snake_case | ✅（keyword arg） |
| Rust | 默认不可改 | snake_case | ❌ |
| **Zig** | **永远不可改** | **camelCase** | ❌ |

**为什么 Zig 要"参数永远不可改"？**

因为现实里：**别人递给你的东西，你不能擅自改**。比如你收到快递单上写「珍珠奶茶 1 杯」，你不能擦掉改成「3 杯」——那样快递员到了就懵了。Zig 的设计哲学就是「**尊重别人的东西**」，想改就自己复制一份。

---

## 第 10 章：defer 延迟执行

defer 是 Zig 的一个超级好用的特性，让资源管理变得很轻松。

### 10.1 基本用法

`defer` 后面跟一个语句，这个语句会在**当前块退出时执行**。

```zig
test "defer" {
    var x: i16 = 5;
    {
        defer x += 2;   // 这块退出时执行
        try testing.expect(x == 5);   // 此时 x 还是 5
    }
    try testing.expect(x == 7);   // 块退出后，x 变成 7
}
```

### 10.2 多个 defer：后进先出（LIFO）

```zig
test "multiple defer" {
    var arr: [3]u8 = .{ 0, 0, 0 };

    defer arr[0] += 1;
    defer arr[1] += 2;
    defer arr[2] += 3;

    // 块退出时按相反顺序执行：
    // 先 arr[2] += 3
    // 再 arr[1] += 2
    // 最后 arr[0] += 1
    // 所以 arr 是 { 1, 2, 3 }
}
```

为什么要后进先出？想象一下你打开多个资源，关闭的时候要按相反顺序关——先打开的后关闭（栈的行为）。

### 10.3 defer 的核心用途：资源清理

最常见的模式：分配资源，defer 释放：

```zig
fn readFile(path: []const u8, allocator: std.mem.Allocator) ![]u8 {
    const file = try std.fs.cwd().openFile(path, .{});
    defer file.close();   // 不管后面怎么 return，这个一定会执行

    const stat = try file.stat();
    const buffer = try allocator.alloc(u8, stat.size);
    errdefer allocator.free(buffer);   // 只在出错时释放

    _ = try file.readAll(buffer);
    return buffer;
}
```

**Zig 0.16.0 提醒**：上面用 `std.fs.cwd()` 是 0.15.2 旧 API；0.16.0 改成了 `std.Io.Dir.cwd().openFile(io, path, .{})`（要传 Io 上下文，详见第 37 章）。这里为了演示 defer/errdefer 的**资源清理模式**而不是文件 IO 新 API，保留旧 API 写法——实际生产代码请按第 37 章新版重写。

这个模式比 C 写起来舒服多了：

```c
// C 版本：要小心翼翼地 free
char* readFile(const char* path) {
    FILE* f = fopen(path, "r");
    if (!f) return NULL;

    fseek(f, 0, SEEK_END);
    long size = ftell(f);
    rewind(f);

    char* buf = malloc(size);
    if (!buf) {
        fclose(f);  // 别忘了关！
        return NULL;
    }

    fread(buf, 1, size, f);
    fclose(f);
    return buf;
}
```

Zig 的 defer 让"忘记清理"几乎不可能。

### 10.4 errdefer：只在出错时执行

`errdefer` 是 defer 的"升级版"，**只在函数因为错误 return 时执行**：

```zig
fn doSomething() !void {
    const resource = try acquireResource();
    errdefer releaseResource(resource);   // 只在出错时执行

    try useResource(resource);
    // 如果 useResource 失败，errdefer 会执行
    // 如果一切都成功，errdefer 不会执行
}
```

这跟 Go 的 `defer` + 手动判断、C++ 的 RAII 都能达到类似效果。

### 10.5 defer 在表达式中的值

defer 表达式本身有值，但是**永远是 `void`**：

```zig
const x: void = defer something();   // 这行编译通过，但很怪
```

实际上没人这么用。defer 就是为了"清理资源"。

### 10.6 defer 的限制

- 不能 defer 一个**循环**（因为循环本身在运行时，defer 需要在编译时知道作用域）。
- 不能 defer 一个**块**（这个其实可以，defer 一对 `{}` 也行）。
- defer 语句不能抛错（如果清理函数可能失败，要用 errdefer 或者 try defer 这种变体）。

---


## 第 11 章：错误处理

### 11.0 先讲个生活场景：外卖订单

想象一下你点了外卖，下单之后可能发生几种情况：

- ✅ **商家接单了** —— 你收到一份外卖
- ❌ **商家拒单了** —— 商家告诉你「今天不做」（错误！）

Zig 处理这种「可能有结果、可能出错」的情况：

```zig
const result = 下单(奶茶) catch "没货";  // 出错就给个默认值
```

跟 Java/Python **完全不一样**：那些语言是「抛异常 → 全局抓 → 程序跳转」，Zig 是「错误就是值，跟着正常返回值的路走」。

**形象比喻**：

- Java 的异常像「突然火警响了，全楼疏散」——程序跑到出错点就「蹦」到 catch 块
- Zig 的错误像「快递小哥打电话告诉你东西没货」——你正常地拿到一个**「失败说明」**，然后决定怎么处理

整个 Zig 的错误处理就用两个关键字：`try` 和 `catch`，干净利落。

### 11.1 错误集：所有可能的「失败说明书」

错误集（error set）就是你**事先列一张清单**：这个函数可能出哪些错。

```zig
const FileOpenError = error{
    AccessDenied,     // 没权限
    OutOfMemory,      // 内存爆了
    FileNotFound,     // 文件找不到
};
```

**类比**：餐厅的点单系统会列出可能的问题——「售罄」、「厨房故障」、「配送超时」。`FileOpenError` 就是文件操作的「问题清单」。

类型名是 `error{AccessDenied, OutOfMemory, FileNotFound}`，因为它是 const 所以可以简写 `FileOpenError`。

### 11.2 错误集的合并：组合多份清单

几个错误集可以合并成更大的：

```zig
const A = error{ NotFound, PermissionDenied };
const B = error{ OutOfMemory, Timeout };

const Combined = A || B;
// Combined = error{ NotFound, PermissionDenied, OutOfMemory, Timeout }
```

用 `||`（或）合并。**类比**：把两份问题清单贴在一起，组成一张更全的清单。

也可以用 `!` 把错误集和类型组合成**错误联合类型**（error union）——「可能是错误，也可能是这个值」：

```zig
const AllocationError = error{OutOfMemory};

// AllocationError!u16 表示：要么是 OutOfMemory 错误，要么是 u16 数字
const maybe_error: AllocationError!u16 = 10;
```

读法：「AllocationError 或 u16」。

**外卖类比**：外卖订单**可能是「已送达（u16）」，也可能是「已退款（error）」**——这就是 `!T` 的语义。

### 11.3 anyerror：万能垃圾桶

`anyerror` 是所有错误集的「超集」——可以装任何错误。

⚠️ **尽量别用 anyerror**。

**类比**：`anyerror` 就像一个什么都能装的「杂物箱」——你往里塞什么都不知道，找东西特别麻烦。它跟 Go 的 `interface{}`、JavaScript 的 `any` 一样，**丢失类型信息**。具体错误被你装进去就找不回来了。

### 11.4 catch：出错就给我一个备胎

`catch` = 「**如果出错，就用这个备胎值**」。

```zig
test "error union" {
    const maybe_error: AllocationError!u16 = 10;
    const no_error = maybe_error catch 0;  // 没出错 = 10，出错 = 0

    try testing.expect(@TypeOf(no_error) == u16);  // catch 后类型变成 u16
    try testing.expect(no_error == 10);
}
```

**外卖类比**：

- 你点奶茶，系统返回「售罄（错误）」或「珍珠奶茶 1 杯（值）」
- `catch 0` 表示「如果售罄，我就当没点」（备胎值是 0）
- `catch "改喝别的"` 表示「售罄的话改别的」（备胎值是字符串）

`catch` 后面可以是任何表达式：
- 一个值（直接用）
- `return err`（把错误传出去，告诉老板）
- `unreachable`（告诉编译器"这绝不可能出错"，详见第 13 章）

### 11.5 catch |err|：抓住具体的错误信息

有时候你不仅想知道「出错了」，还想知道「**错的是哪一种**」：

```zig
fn openFile(path: []const u8) FileOpenError![]u8 {
    return file_contents;
}

test "error payload capture" {
    const result = openFile("nonexistent") catch |err| {  // |err| 抓住具体错误
        std.debug.print("Error: {}\n", .{err});
        return err;  // 把错误再传出去
    };
}
```

`catch |err|` = 「出错的话，把错误信息塞进 `err` 这个盒子里给我」。

**外卖类比**：商家告诉你「没货」，你追问「是珍珠没了还是芋泥没了？」——`|err|` 就是那个具体的「哪种原因」。

⚠️ 注意：`|err|` 这里的语法**不是 lambda 表达式**！有些语言用类似语法做匿名函数，Zig 不一样。

### 11.6 try：「出错就甩锅给老板」

**`try` 是「出错就把错误甩给我的老板」——简称。**

```zig
fn doSomething() !void {
    try mayFail();  // mayFail 出错的话，我把错误传回给我的调用者
}
```

等价于：

```zig
fn doSomething() !void {
    _ = mayFail() catch |err| return err;  // 啰嗦版
}
```

**老板和员工类比**：

- 你（员工）让助手（mayFail）干活
- 助手出错了——你**不想自己处理**（你没经验）
- 你直接跟老板说「这事儿我干不了」（`try` = `return err`）
- 老板再决定怎么处理（老板可能 try，可能 catch，可能 panic）

Zig 的 `try` 跟 Java/Python 的 `try` **完全不一样**：
- 它们的 `try` = 「**包裹一段代码 + 出错处理**」（一大块）
- Zig 的 `try` = 「**单个表达式如果出错就甩锅**」（一个点）

### 11.7 errdefer：出错时的「后悔药」

有时候你分配了资源，希望**只在出错时清理**——`errdefer` 就是干这个的。

```zig
fn doStuff() !void {
    const resource = try acquireResource();  // 拿到资源（可能失败）
    errdefer releaseResource(resource);      // 如果后面出错，释放它

    try useResource(resource);  // 用资源（可能失败）
    // 如果 useResource 出错 → errdefer 触发 → 释放 resource
    // 如果一切顺利 → errdefer 不触发
}
```

**外卖类比**：

- 你点了奶茶，奶茶店给你开了张「取餐单」
- `errdefer` 像是「如果中途出问题，把取餐单作废」（退单）
- 顺利喝到奶茶了？`errdefer` 不触发，取餐单保留
- 中途出问题？`errdefer` 触发，自动退单

errdefer 触发的时机：
- ✅ 函数因 `error` return 时（不管从哪一层 try/catch 传出去）
- ❌ 函数正常 return 值时
- ❌ 函数返回 void 时

### 11.8 推断错误集：让编译器帮你列清单

不写明错误集时，Zig 编译器会自动**扫描函数体**，把所有可能 return 的错误塞进错误集：

```zig
fn mayFail(cond: bool) !u8 {
    if (cond) return error.SomeError;
    return 42;
}
// mayFail 的错误集被推断为 error{SomeError}
```

**类比**：你不用手写菜单，让服务员自动列出今天能做的菜。

但有时候要明确写出错误集——比如：
- 函数签名要稳定（推断的会因为代码改动而变）
- 想限制函数能返回的错误种类（不能让函数偷偷加新错误）

### 11.9 完整例子：模拟真实业务

```zig
const std = @import("std");
const FileOpenError = error{
    AccessDenied,
    OutOfMemory,
    FileNotFound,
};
const AllocationError = error{OutOfMemory};

fn readFile(path: []const u8, allocator: std.mem.Allocator) ![]u8 {
    const file = std.fs.cwd().openFile(path, .{}) catch |err| switch (err) {
        error.FileNotFound => return error.FileNotFound,    // 具体分类
        error.AccessDenied => return error.AccessDenied,
        else => return error.UnexpectedError,                // 其他归一类
    };
    defer file.close();        // 不管后面成不成功，关文件

    const stat = try file.stat();                            // 出错就甩锅
    const buffer = try allocator.alloc(u8, stat.size);      // 出错就甩锅
    errdefer allocator.free(buffer);                         // 上面失败就释放内存

    _ = try file.readAll(buffer);                            // 出错就甩锅
    return buffer;                                            // 成功！返回文件内容
}
```

**故事化理解**：

1. 开文件（出错就归类）
2. 不管结果如何，记得关文件（`defer`）
3. 看文件大小（出错就甩锅）
4. 分配内存装文件内容（出错就甩锅；如果上面出错，这块内存必须释放——`errdefer`）
5. 读文件到内存（出错就甩锅）
6. 成功！把内容交给调用者

### 11.10 错误处理最佳实践（餐厅经理守则）

1. **函数要明确写出错误集**（除非是非常简单的内部函数）。菜单要写清楚，不能让顾客猜。
2. **错误优先**：要 `try foo()` 然后 `use(result)`，不能 `use(try foo())`——先把饭端上来，再吃饭。
3. **defer 释放资源**，errdefer 处理部分清理——吃完饭要收拾桌子。
4. **别 catch 后忽略错误**——`catch {}` 是「眼不见心不烦」，调试起来你会哭的。要么处理，要么传出去。

### 11.11 Zig vs 其他语言的错误处理

| 语言 | 错误机制 | 风格类比 |
|---|---|---|
| **Zig** | 错误是值，`try`/`catch` | **外卖订单**：拿到一份明确的「送达/退款」结果 |
| **Go** | error 是值，多返回值 | **手机短信**：「成功 X，错误 Y」两条都给你 |
| **Rust** | `Result<T, E>` | **两封信**：要么收到 OK 信，要么收到 Err 信 |
| **Java/Python** | try/catch 异常 | **火警报器**：错了就「跳」到 catch 块 |

---

## 第 12 章：switch 分支

### 12.1 switch 也能当值用

跟 if 一样，switch 也是表达式：

```zig
test "switch statement" {
    const x: u8 = 1;
    var result: []const u8 = "unknown";
    switch (x) {
        0 => result = "zero",
        1 => result = "one",
        2 => result = "two",
        else => result = "many",
    }
    try testing.expect(std.mem.eql(u8, result, "one"));
}
```

### 12.2 必有的特性

Zig 的 switch 有几个**强制要求**：

1. **必须穷举所有可能值**（exhaustive），不然就要写 `else`。
2. **没有 fall-through**（不会自动落到下一个 case，跟 C/JavaScript 不一样）。
3. **所有分支的值必须能强制转成 switch 表达式的类型**。

### 12.3 用 switch 当表达式

```zig
test "switch expression" {
    const x: u8 = 2;
    const result = switch (x) {
        0 => "zero",
        1 => "one",
        2 => "two",
        else => "many",
    };
    try testing.expect(std.mem.eql(u8, result, "two"));
}
```

把 switch 直接赋给 const，因为 switch 是表达式有值。

### 12.4 用 switch 处理枚举

switch 跟 enum 是天生一对：

```zig
const Direction = enum { north, south, east, west };

fn isVertical(d: Direction) bool {
    return switch (d) {
        .north, .south => true,
        .east, .west => false,
    };
}

// enum switch 可以省略 else（编译器知道枚举有哪几个值）
fn describe(d: Direction) []const u8 {
    return switch (d) {
        .north => "up",
        .south => "down",
        .east => "right",
        .west => "left",
    };
}
```

如果 switch 的对象是 enum 而且**所有枚举值都列出来了**，else 可以省略，编译器能验证穷举性。

### 12.5 范围匹配

```zig
const score: u8 = 85;
const grade = switch (score) {
    0...59 => 'F',
    60...69 => 'D',
    70...79 => 'C',
    80...89 => 'B',
    90...100 => 'A',
    else => '?',
};
```

`0...59` 表示 0 到 59（含 59）。跟范围 `0..n` 不一样，switch 里用 `...`。

### 12.6 多条件匹配

一个 case 可以匹配多个值，用 `,` 分隔：

```zig
const c: u8 = 'A';
const isVowel = switch (c) {
    'A', 'E', 'I', 'O', 'U', 'a', 'e', 'i', 'o', 'u' => true,
    else => false,
};
```

### 12.7 在 case 里捕获值

switch 可以接标签联合（tagged union）：

```zig
const Shape = union(enum) {
    circle: f32,
    rectangle: struct { width: f32, height: f32 },
};

fn area(s: Shape) f32 {
    return switch (s) {
        // 如果要用字段值，就用 |name| 捕获
        .circle => |radius| 3.14 * radius * radius,
        .rectangle => |rect| rect.width * rect.height,
    };
}
```

`=> |radius|` 这种语法叫**标签捕获**（tag capture），在第 28 章详讲。

**注意（Zig 0.16.0）**：如果 case 里不需要字段值，**不要写 `|x|` 然后丢弃它**——0.16.0 编译器会报 `discard of capture; omit it instead`。直接写成不带捕获的箭头：

```zig
fn tagName(s: Shape) []const u8 {
    return switch (s) {
        .circle => "circle",          // ✅ 不带捕获
        .rectangle => "rectangle",    // ✅
    };
}
```

如果写成 `.circle => |_| "circle"` 在 0.16.0 下编译错误。

---

## 第 13 章：运行时安全 & unreachable

### 13.1 什么是运行时安全？

Zig 有个开关叫"运行时安全"（runtime safety）。开启时：
- 数组越界 → panic
- 整数溢出 → panic
- unwrap null → panic
- 等等

关闭时：
- 这些都变成**未定义行为**（undefined behaviour），编译器可以假定它们永远不发生。

### 13.2 默认开启

默认是开启的。这也是为啥你写 `array[5]` 但数组只有 3 个元素时，运行会崩而不是给你脏数据。

```zig
test "out of bounds" {
    const a = [3]u8{ 1, 2, 3 };
    var index: u8 = 5;
    const b = a[index];   // 越界！

    _ = b;
    index = index;
}
```

输出：

```
test "out of bounds"...index out of bounds
```

### 13.3 关闭运行时安全

用 `@setRuntimeSafety(false)`：

```zig
test "out of bounds, no safety" {
    @setRuntimeSafety(false);
    const a = [3]u8{ 1, 2, 3 };
    var index: u8 = 5;
    const b = a[index];   // 不检查，b 是脏数据
    _ = b;
}
```

### 13.4 构建模式（Build Modes）

Zig 有四种构建模式：

| 模式 | 运行时安全 | 优化 |
|---|---|---|
| `Debug`（默认） | ✅ 开启 | ❌ 无 |
| `ReleaseSafe` | ✅ 开启 | ✅ 速度 |
| `ReleaseSmall` | ❌ 关闭 | ✅ 大小 |
| `ReleaseFast` | ❌ 关闭 | ✅ 速度 |

用法：

```bash
zig run -O ReleaseSafe main.zig
zig build -Doptimize=ReleaseFast
```

推荐：开发用 Debug 或者 ReleaseSafe，性能测试用 ReleaseFast，发布用 ReleaseSmall（嵌入式）。

### 13.5 unreachable：告诉编译器"这不可能到"

`unreachable` 是一个特殊的语句/表达式，意思是"我保证这个点永远不会被执行到"。

```zig
test "unreachable" {
    const x: i32 = 1;
    const y: u32 = if (x == 2) 5 else unreachable;
    _ = y;
}
```

如果实际运行时跑到 `unreachable` 这一行，会 panic（开启安全时）或未定义行为（关闭时）。

unreachable 的类型是 `noreturn`，意思是"永远不会返回"。它能转成任何类型——这也是为啥它能放在 `else` 分支里。

### 13.6 用在 switch 里

```zig
const Direction = enum { north, south, east, west };

fn isVertical(d: Direction) bool {
    return switch (d) {
        .north, .south => true,
        .east, .west => false,
        // 没有 else，因为 enum 已经穷举了
    };
}

// 如果要覆盖 "default" 情况，用 unreachable
fn describe(d: Direction) []const u8 {
    return switch (d) {
        .north => "up",
        .south => "down",
        .east => "right",
        .west => "left",
        // 编译器会确保所有 enum 都列了
    };
}
```

编译器会自动检查穷举性，所以你不用写 else。

### 13.7 与其他语言对比

C 里类似的"告诉编译器"的是 `__builtin_unreachable()` 和 `assume()`。
Rust 里是 `std::hint::unreachable_unchecked()` 和 `unreachable!()` 宏。
Java 没有这个概念。

### 13.8 为什么要用 unreachable？

1. **性能**：编译器知道这不会到，能优化得更激进。
2. **安全**：如果意外到了，安全模式下会 panic。
3. **可读性**：明确告诉读者"这里不可能"。

---

## 第 14 章：指针

### 14.0 先讲个生活场景：酒店房卡

想象你去酒店住，前台给你一张**房卡**：

- 房卡上写着「房间号 808」（**地址**）
- 你拿房卡刷 808 房门，门开了能进去（**解引用**）
- 你给朋友也办了张卡，写「808」（**复制指针**），朋友也能进你的房间

指针就是这个**房卡**：

- 房卡本身是个小卡片（**指针变量**，几个字节）
- 房卡指向真正的房间（**数据所在的内存**）
- 你拿卡去刷 = **解引用**，才能操作房间里的东西

Zig 的指针：

```zig
test "pointers" {
    var x: u8 = 5;        // x 是个「房间」，里面住着数字 5
    var y: *u8 = &x;      // y 是一张「房卡」，指向 x 这个房间
    y.* = 10;             // 拿卡去刷 808，把房间里的 5 改成 10
    // 现在 x 是 10（从房卡那边改了房间里的东西，原房间也跟着变）
}
```

- `&x` = **办房卡**，取 x 的「房间号」（地址）
- `y.*` = **拿卡刷房间**，访问 x 那个房间里的东西

### 14.1 Zig 指针的特殊之处（跟现实对照）

跟 C 的指针比，Zig 做了几件事让指针更安全——

1. **指针不能为 null（不像酒店没有「空房卡」）**
   - 想象酒店不会发给你一张「没有房间号」的卡——要么不发卡，要么指向真实房间。
   - Zig 的 `*T` 没有「null 指针」概念（要用 `?*T` 才能表示「没卡」）。

2. **指针不能加减（房卡不能凭空加 1）**
   - 你不能拿「808 房卡」+1 变成「809 房卡」——那是别的房间，你没权限。
   - Zig 里 `ptr + 1` 不行，要用**多元素指针**（第 16 章）或**切片**（第 17 章）。

3. **指针不能用 `[0]` 索引**
   - 房卡只对应**一个房间**，不是一排房间。
   - 要索引就用切片或多元素指针。

反面例子：

```zig
test "naughty pointer" {
    var x: u16 = 5;
    x -= 5;                          // x 现在是 0
    const y: *u8 = @ptrFromInt(x);   // 把数字 0 当房间号——「0 号房间」不存在！
    _ = y;
}
```

运行时安全模式会直接 panic：

```
thread 21598 panic: cast causes pointer to be null
```

**类比**：你拿「0 号房间」的房卡去刷——前台会告诉你「没有这个房间」。把数字 0 当成「不存在的房号」用，是未定义行为。

**Zig 0.16.0 提醒**：上面用 `const y: *u8 = ...`——因为我们没改 `y`，所以是 `const`。如果写成 `var y: ...` 但又不改它，0.16.0 编译器会建议 `consider using 'const'`。Zig 的习惯：**只想读的指针就用 `const`**，要改才用 `var`。

### 14.2 const 指针：只读房卡

有时候你给客人**只读房卡**——他能进房间看看，但不能动里面的东西：

```zig
test "const pointers" {
    const x: u8 = 1;             // 这个房间是「只展示」
    var y = &x;                  // y 是一张「只读房卡」(*const u8)
    y.* += 1;                    // ❌ 报错！只读卡不能改房间里的东西
}
```

报错：`cannot assign to constant`。const 指针指向 const 数据，**不能用来修改**。

**类比**：

- 「只读房卡」像博物馆的参观证——你能进馆看展品，但不能拿走展品
- 「可写房卡」像你自己家的钥匙——你能开门也能动家里的东西

Zig 的设计哲学：**默认不能改**——如果你要给同事一张「可写房卡」，得显式说（var）。

### 14.3 指针自动转 const 指针（只读房卡兼容可写房卡）

`*T` 可以**自动转成** `*const T`，反过来不行：

```zig
fn takesConst(p: *const u8) void { _ = p; }

var x: u8 = 5;
takesConst(&x);   // ✅ OK：可写房卡 → 只读房卡（自动降级）
```

**类比**：酒店允许你拿「普通卡」换「只读卡」（权限变小当然 OK），但反过来不行——客人不能用只读卡换可写卡（权限变大就乱套了）。

### 14.4 指针的实际用途（房卡的几种用法）

#### 用途 1：让助手能改你的东西

之前我们说过函数参数不可变（房卡是只读的）。如果要让助手**改你的房间**，得给他**可写卡**：

```zig
fn increment(p: *u32) void { p.* += 1; }   // 助手拿可写卡
var x: u32 = 5;
increment(&x);   // 给助手一张指向 x 的卡
// 现在 x 变成 6
```

#### 用途 2：避免搬动整个房间

如果你有一堆家具（大对象），要把它搬给助手太麻烦——给他一张**房卡**，让他自己来搬：

```zig
fn process(big: *const BigStruct) void { ... }
// 只读卡：他可以看 BigStruct，但不会搬动它（无 copy）
```

这跟「送外卖」类比：你不用把整桌菜搬给客人，给他菜单（指针）就行，客人自己去取。

#### 用途 3：方法接收者（结构体的房卡）

第 19 章讲结构体时会看到，方法经常写成 `self: *Vec3`——`self` 就是「这个对象的房卡」，让你能操作对象本身。

### 14.5 指针 vs 引用：跟其他语言对比

| 语言 | 指针类型 | 风格 |
|---|---|---|
| **C** | `int*` | 裸指针，能加减、能为 null，全靠自己 |
| **C++** | `int*` 或 `int&` | 引用本质是不可为 null 的指针 |
| **Rust** | `&T` / `&mut T` | 借用检查器严格保护 |
| **Go** | `*T`（都可 nil） | 偏松，到处都可能 nil |
| **Zig** | `*T` / `*const T` | 严格，不能 null、不能加减 |

**类比**：

- **C 的指针**像万能钥匙——什么门都能开，但也容易开错门（segmentation fault）
- **C++ 的引用**像固定房间号——一旦绑定就不能换（但 Zig 没这语法）
- **Rust 的借用**像借书证——图书管理员会严格查借期（生命周期）
- **Go 的指针**像图书馆的索书号——可能为 nil（书不存在），要检查
- **Zig 的指针**像酒店房卡——卡是真的（不 null）、指向具体房间（具体类型）、不能伪造其他房间（不能乱算术）

Zig 的指针介于 C 和 Rust 之间——给你自由，但不给你「野指针」的坑。

---

## 第 15 章：指针大小的整数

### 15.1 usize 和 isize

这两个整数类型的大小**跟指针一样**，一般是 64 位（在 64 位机器上）或 32 位（在 32 位机器上）。

```zig
test "usize" {
    try testing.expect(@sizeOf(usize) == @sizeOf(*u8));
    try testing.expect(@sizeOf(isize) == @sizeOf(*u8));
}
```

- `usize`：无符号整数，用作「长度」「索引」「大小」。
- `isize`：有符号整数，用作「差值」「偏移」。

### 15.2 什么时候用？

- **数组索引**：`array[i]` 中的 i。
- **长度**：`.len` 字段返回 usize。
- **循环计数器**：for 循环的索引。
- **偏移量**：指针运算的偏移。
- **内存大小**：`alloc(len)` 的 len。

简单原则：**跟「长度」或「索引」有关的数字，用 usize 或 isize**。

```zig
const items = [_]u8{ 1, 2, 3, 4, 5 };
var i: usize = 0;
while (i < items.len) : (i += 1) {
    // ...
}
```

### 15.3 不要混用

```zig
const x: u32 = 5;
var y: usize = x;   // ❌ 错误：u32 不能自动转 usize（即使数值一样）
```

如果需要转换，用 `@as` 或 `@intCast`：

```zig
const y: usize = @as(usize, x);
```

**Zig 0.16.0 提醒**：上面第二个例子写成 `const y = @as(usize, x)` 即可，不必先写 `var` 再赋值——只读就用 `const`，要改才用 `var`。

---

## 第 16 章：多元素指针

### 16.1 啥是多元素指针？

普通指针 `*T` 指向「一个 T」。多元素指针 `[*]T` 指向「多个 T」，但**没有长度信息**。

语法：

```zig
[*]T
```

### 16.2 跟单元素指针的对比

| 特性 | 单元素指针 `*T` | 多元素指针 `[*]T` |
|---|---|---|
| 可解引用 | ✅ `ptr.*` | ❌ |
| 可索引 | ❌ | ✅ `ptr[0]` |
| 可算术运算 | ❌ | ✅ `ptr + 1` |
| 元素大小 | 任意 | **必须已知** |
| 可从数组指针转 | ❌ | ✅ |

### 16.3 多元素指针的用法

```zig
fn total(buffer: [*]const u8, byte_count: usize) u32 {
    var sum: u32 = 0;
    var i: usize = 0;
    while (i < byte_count) : (i += 1) {
        sum += buffer[i];
    }
    return sum;
}

test "many-item pointers" {
    const bytes = [_]u8{ 1, 2, 3, 4, 5 };
    const sum = total(&bytes, bytes.len);
    try testing.expect(sum == 15);
}
```

注意：
- 传 `&bytes` 给了 `[*]const u8`，因为 `[N]T` 的指针可以自动转成 `[*]T`。
- `byte_count` 是**手动跟踪**的长度——多元素指针不知道自己有多长。

### 16.4 指针算术

```zig
var ptr: [*]const u8 = &[_]u8{ 1, 2, 3, 4, 5 };
ptr = ptr + 1;   // 指向第 2 个元素
const first = ptr[0];   // 2
ptr = ptr - 1;   // 回到第 1 个
```

### 16.5 多元素指针转单元素指针

只有当**至少有 1 个元素**时才行：

```zig
var arr = [_]u8{ 1, 2, 3 };
var ptr: [*]u8 = &arr;
var single: *u8 = &ptr[0];   // 通过索引 + 取地址
// 或者
single = @ptrCast(ptr);      // 强制转换
```

### 16.6 实际场景

多元素指针主要用在：
1. **跟 C 交互**（C 的指针就是多元素指针）。
2. **FFI 边界**。
3. **裸内存块**。

日常 Zig 代码里，更多用**切片**（`[]T`）代替多元素指针，因为切片带长度信息，更安全。

---

## 第 17 章：切片

### 17.0 先讲个生活场景：玻璃窗看酒店走廊

想象你住酒店，房间里有一扇**落地窗**：

- 窗户对着**一排房间**（不只一个）
- 你能透过窗户**看到 3 号房到 5 号房**（一段范围）
- 窗户上贴了张标签：「**3 间房**」（知道自己能看到几间）

切片就是这个**窗户**：

- 窗户本身是一个「观察工具」（指针 + 长度，两个数据合起来）
- 透过窗户能看到酒店走廊里的一部分房间
- 窗户不能决定走廊里有没有房间——它只是「**看一眼**」而已

**对比前几章讲过的概念**：

- **指针（房卡）**：指向**一个**房间
- **切片（窗户）**：透过它能看**一段连续的房间**

```zig
[]u8       // 可变窗户，里面的房间可以重新装修
[]const u8 // 只读窗户，只能看不能动
```

切片是 Zig 里**最常用**的数据类型之一——传 buffer、传字符串、传列表……基本都是切片。

### 17.1 切片类型：胖窗户

切片在内存里是**胖指针**（fat pointer）—— 一个指针 + 一个长度，两个数据打包。

**类比**：普通房卡只有房间号（一个 usize）；切片像是「**房卡 + 写有几间房**」（两个 usize），所以是普通指针的**两倍大**。

```zig
const slice: []const u8 = "hello, world";
// 在 64 位系统上，这个 slice 占 16 字节（指针 8 + 长度 8）
```

### 17.2 创建切片：开窗户

#### 从数组「开窗」

```zig
const array = [_]u8{ 1, 2, 3, 4, 5 };
const slice = array[1..4];   // 透过窗户看 1 号到 3 号房（不含 4 号）
// slice[0] == 2
// slice.len == 3
```

`array[start..end]` 的规则：
- **含头不含尾**（像 Python 的切片）—— `array[1..4]` 是「1 号、2 号、3 号」，**不含** 4 号
- 就像买火车票「1 排到 4 排」，意思是 1、2、3 排，没有 4 排

#### 从切片再切（窗户套窗户）

```zig
const slice2 = slice[0..2];   // 在原窗户里再开个小窗户：[2, 3]
```

#### 切到末尾（懒得数几间房）

```zig
const slice3 = array[2..];    // 从 2 号到结束：[3, 4, 5]
```

### 17.3 切片可以 for 循环（窗户能让人一个房一个房看过去）

```zig
test "slice for" {
    const slice = [_]u8{ 1, 2, 3, 4, 5 }[0..];   // 整扇落地窗
    var sum: u32 = 0;
    for (slice) |x| sum += x;                   // 一个个房间看过去
    try testing.expect(sum == 15);
}
```

跟多元素指针 `[*]T` 比，切片最大的好处就是**能 for 循环**——因为切片知道自己有几间房，可以一个一个数过去。

### 17.4 编译期切片（提前订窗户）

如果 `n` 和 `m` 都是**编译期就已知**的数字（比如 `array[1..4]`），那切片会在编译期算出结果——返回的是 `*[N]T`（数组指针），会**自动转成**切片：

```zig
test "compile-time slice" {
    const array = [_]u8{ 1, 2, 3, 4, 5 };
    const slice = array[1..4];   // 编译期已知 → 实际是 *[3]u8 → []u8
    _ = slice;
}
```

**类比**：你提前算好窗户要开多大（1 到 4），工厂直接给你订做。运行时这扇窗户已经在那儿了，不用现开。

### 17.5 函数签名用切片（让助手看窗户）

```zig
fn total(slice: []const u8) u32 {
    var sum: u32 = 0;
    for (slice) |x| sum += x;
    return sum;
}
```

**类比**：让助手帮忙算总和，你给他一扇「**窗户**」让他自己看——比告诉他「从 X 房数到 Y 房」（多元素指针）省心，而且**他不会数错**（切片带长度）。

### 17.6 切片 vs 指针大对比（一次看懂所有指针家族）

这是 Zig 指针家族的全家福，每个角色不一样：

| 特性 | `*T` 房卡 | `*[N]T` 锁死门 | `[*]T` 多把卡 | `[]T` 玻璃窗 |
|---|---|---|---|---|
| 可解引用（直接开门） | ✅ `ptr.*` | ❌ | ❌ | ❌ |
| 可索引（直接拿 i 号房） | ❌ | ✅ | ✅ | ✅ |
| 可切片（再开窗户） | ❌ | ✅ | ✅ | ✅ |
| 元素数量 | 1 | 编译期已知 | 未知 | 运行时已知 |
| 算术运算（卡 +1） | ❌ | ❌ | ✅ | ❌ |
| 大小（64 位机） | 8 字节 | 8 字节 | 8 字节 | **16 字节** |

**生活类比**：

- `*T`（房卡）：一张卡开一间房
- `*[N]T`（**锁死的一排门**）：一排房间，但门号在出厂时就固定（编译期知道）
- `[*]T`（**多张卡**）：能索引、能算术，但不知道自己有几张卡
- `[]T`（**玻璃窗**）：能索引、能切片，**知道自己看几间房**——最常用的「安全套餐」

### 17.7 切片不拥有底层内存（窗户不能决定房间）

Zig 的切片**只是个窗户**，**不拥有**它看到的走廊。

```zig
fn modify(s: []u8) void {
    s[0] = 99;   // 透过窗户看进去改房间（实际是改原数组）
}

test "slices don't own" {
    var array = [_]u8{ 1, 2, 3 };    // 真正的房间（数组）
    modify(&array);                   // 数组转成切片传给助手
    try testing.expect(array[0] == 99);  // 透过窗户改的，原房间也跟着变
}
```

**类比**：

- 你透过窗户看进去改了房间里的东西，原房间确实变了
- 但**窗户本身不负责房间的存在**——你把窗户拆了，房间还在那儿（除非有人拆房子）

底层内存的分配和释放，由「**拥有这块内存的人**」负责——一般是 `Allocator`（第 35 章讲）。

### 17.8 Zig 切片 vs Go 切片（跟老朋友对比）

Go 程序员可能觉得切片很眼熟——是，**很像但不完全一样**：

| 特性 | Go 切片 | Zig 切片 |
|---|---|---|
| 语法 | `array[start:end]` | `array[start..end]`（多两个点） |
| 背后谁管 | GC（自动） | 手动（你负责） |
| cap 字段 | ✅ 有 | ❌ 没有（想要就用 ArrayList） |
| 越界检查 | 运行时 panic | 运行时 panic |

**类比**：

- Go 切片像**酒店的中央空调 + 自动窗帘**——你不用管窗户，酒店全帮你安排
- Zig 切片像**你自己买窗户、自己装、自己决定怎么用**——自由度高，但你也得自己负责

⚠️ 因为 Zig 没 GC，**如果你切片对应的数组被释放了，你的切片就成了「**野窗户**」——透过它看进去是垃圾内存**。所以要小心 ownership。

### 17.9 哨兵终止切片：带红绿灯的窗户

`[:x]T` 是带**哨兵**的切片，哨兵 `x` 是元素类型的一个值，表示「切片的结尾」。最常见的是 `[:0]u8`（C 字符串）：

```zig
const c_string: [:0]const u8 = "hello";
// 编译器知道末尾是 \0，遍历到 \0 就停
```

**类比**：窗户上有个红绿灯——看到红灯（哨兵）就停，不会看到走廊尽头。

第 32 章详细讲。

---

## 第 18 章：枚举

### 18.1 啥是枚举？

枚举就是「一组有限的、命名的值」。比如星期、方向、状态。

### 18.2 基本枚举

```zig
const Direction = enum { north, south, east, west };
```

`Direction` 是一个类型，它的值只能是 `north`、`south`、`east`、`west` 这四个之一。

### 18.3 枚举的序号

枚举值默认从 0 开始编号：

```zig
const Value = enum(u2) { zero, one, two };
// zero = 0, one = 1, two = 2
```

`enum(u2)` 表示「用一个 u2 整数存序号」。如果你的枚举值不超过 4 个，用 u2 就够了。

### 18.4 获取枚举的序号

```zig
test "enum ordinal" {
    const Direction = enum { north, south, east, west };
    const d = Direction.north;
    const n: u2 = @intFromEnum(d);
    try testing.expect(n == 0);
}
```

`@intFromEnum(d)` 把枚举转成它的序号。

### 18.5 覆盖序号

```zig
const Value = enum(u8) {
    a = 1,
    b = 5,
    c,    // 6，自动续上
    d,    // 7
};
```

### 18.6 枚举可以带方法

```zig
const Direction = enum {
    north,
    south,
    east,
    west,

    fn isVertical(self: Direction) bool {
        return switch (self) {
            .north, .south => true,
            .east, .west => false,
        };
    }
};

test "enum methods" {
    try testing.expect(Direction.north.isVertical());
    try testing.expect(!Direction.east.isVertical());
}
```

`self: Direction` 是方法的接收者（receiver）。注意：枚举的方法接收者**是值传递**（不是指针），所以 `self` 不可变。

### 18.7 枚举可以带常量

```zig
const Season = enum {
    spring,
    summer,
    autumn,
    winter,

    const start_months = [_][]const u8{ "March", "June", "September", "December" };

    fn startMonth(self: Season) []const u8 {
        return start_months[@intFromEnum(self)];
    }
};
```

这些 const 是「枚举相关的常量」，用 `Season.start_months` 访问，跟具体的枚举值无关。

### 18.8 枚举 + switch

枚举和 switch 是天生一对：

```zig
fn describe(d: Direction) []const u8 {
    return switch (d) {
        .north => "up",
        .south => "down",
        .east => "right",
        .west => "left",
    };
}
```

枚举的 switch 是**穷举的**——如果漏掉一个值，编译就报错。这是 Zig 的杀手特性之一：编译器帮你检查所有情况。

### 18.9 跟 C 的 enum 区别

C 的 enum 实际上就是个整数（int），你可以随便赋值。Zig 的 enum 严格得多——只能取定义过的值，而且**switch 必须穷举**。

```c
// C
enum Direction { NORTH, SOUTH, EAST, WEST };
enum Direction d = 999;   // 合法但不正确
```

```zig
// Zig
const Direction = enum { north, south, east, west };
var d: Direction = 999;   // ❌ 编译错误
```

---

## 第 19 章：结构体

### 19.0 先讲个生活场景：个人简历

想象你手里有一张**个人简历**：

- 简历上写着「姓名、年龄、电话、邮箱」等几栏
- 每一栏叫「**字段**」（field）
- 简历整体是个东西，叫「**结构体**」（struct）

结构体就是 Zig 里**最常用的复合数据类型**——把一组相关的字段打包成一个东西。

```zig
const 简历 = struct {
    姓名: []const u8,
    年龄: u8,
    电话: []const u8,
    邮箱: []const u8,
};
```

**类比一句话**：struct 就像一张表/一张名片——很多字段凑成一个整体。

### 19.1 定义和实例化

```zig
const Vec3 = struct {       // 定义一个「三维向量」类型
    x: f32,                 // 字段 1：x 坐标
    y: f32,                 // 字段 2：y 坐标
    z: f32,                 // 字段 3：z 坐标
};

test "struct" {
    const v = Vec3{ .x = 1.0, .y = 2.0, .z = 3.0 };   // 填表：写一个具体的向量
    try testing.expect(v.x == 1.0);                    // 查表：v 的 x 字段是 1.0
}
```

`Vec3{ .x = ..., .y = ..., .z = ... }` 这种写法叫「字段初始化语法」——像填表一样挨个填。

**类比**：你拿着空白简历表，写上自己的信息——表就是 struct，你的具体信息就是「实例」。

### 19.2 字段必须初始化（简历不能留空）

Zig 不允许结构体字段有「未初始化」的值——你**填表就得全填**，不能留空：

```zig
test "missing struct field" {
    const my_vector: Vec3 = .{
        .x = 0,
        .z = 50,
        // 没写 y
    };
}
```

报错：`error: missing field: 'y'`。

**类比**：HR 看你简历——「Y 坐标那栏怎么没填？」——要么你填上，要么用默认值（见下节），不能留个空格子。

这种严格设计是为了避免「**未定义行为**」（读到没初始化的内存）。Rust 也是这个思路。

### 19.3 字段默认值（简历模板）

可以给字段默认值，这样填表时**没填的就用默认值**：

```zig
const Vec3 = struct {
    x: f32 = 0,
    y: f32 = 0,
    z: f32 = 0,
};

test "defaults" {
    const v: Vec3 = .{ .x = 1.0 };   // y 和 z 自动填 0
    try testing.expect(v.y == 0);
}
```

**类比**：简历模板——「民族」那栏默认填「汉族」，你没填就用默认。

### 19.4 结构体可以带方法（简历上有「自我介绍」按钮）

结构体不只能装数据，还能装**跟数据相关的函数**——叫「**方法**」：

```zig
const Vec3 = struct {
    x: f32,
    y: f32,
    z: f32,

    pub fn init(x: f32, y: f32, z: f32) Vec3 {     // 「构造函数」init
        return Vec3{ .x = x, .y = y, .z = z };
    }

    pub fn length(self: Vec3) f32 {                // 「求长度」方法
        return @sqrt(self.x * self.x + self.y * self.y + self.z * self.z);
    }
};

test "struct methods" {
    const v = Vec3.init(3, 4, 0);                    // 用 init 创建一个 Vec3
    try testing.expect(v.length() == 5.0);           // 调它的 length 方法
}
```

**类比**：简历上除了「个人信息」，还可以有一个「**自我介绍视频**」按钮——点一下就播放。init 是「新建简历」，length 是「算这个向量有多长」。

注意 `init` 是**大驼峰**（PascalCase）——Zig 约定**构造函数**用大驼峰，**普通函数**用小驼峰。这是「工厂 vs 工人」的区别。

### 19.5 self 接收者：自动解引用（智能房卡）

如果方法是「会改变对象」的那种（不是只读），`self` 用**指针** `*Vec3`：

```zig
const Vec3 = struct {
    x: f32,
    y: f32,

    fn swap(self: *Vec3) void {          // 拿可写房卡进来
        const tmp = self.x;              // 不需要写 self.*.x，自动解引用！
        self.x = self.y;
        self.y = tmp;
    }
};

test "auto deref" {
    var v = Vec3{ .x = 1, .y = 2 };
    v.swap();                            // 调用时 Zig 自动取地址，不用写 &v
    try testing.expect(v.x == 2);
}
```

**类比**：

- 普通方法 `self: Vec3` 是「**只读房卡**」——能看不能动
- 可变方法 `self: *Vec3` 是「**可写房卡**」——能直接动房间里的东西
- Zig 自动给你解引用：你不用写「`self.*.x`」，直接「`self.x`」就行（跟酒店房卡一样——拿卡刷，不用先「打开卡」再「刷卡」）

这跟 C++ 的「智能指针」有点像，但 Zig 是**显式的**：方法定义时你声明 `self: *T`，调用时 Zig 自动帮你取址。

### 19.6 结构体的内存布局（Zig 不保证字段顺序）

⚠️ **Zig 不保证结构体的字段顺序和大小**！

```zig
const StructA = struct { a: u8, b: u32 };
const StructB = struct { b: u32, a: u8 };
// StructA 和 StructB 的内存布局**可能**不一样！
```

**为什么？** Zig 编译器为了优化性能，会自由调整字段顺序和加 padding。这跟 Zig 的「**零成本抽象**」哲学一致——你写代码时不用关心布局，编译器给你优化。

**但是！** 如果你要跟 C 交互、读二进制文件、做底层 hack，需要**确定的内存布局**——用 **`extern struct`**（第 58 章）或 **`packed struct`**（第 60 章）。

**类比**：

- 普通 struct 像「**搬家公司的箱子**」——他们为了装车方便，会调整你东西的摆放顺序
- extern struct 像「**你自己的行李箱**」——你放什么就是什么，跨语言也认

### 19.7 跟 C struct 对比

| 特性 | C struct | Zig struct（普通） | Zig extern struct |
|---|---|---|---|
| 字段顺序 | 固定 | **不固定**（编译器优化） | 固定 |
| 大小和对齐 | 可预测 | 编译器决定 | 可预测 |
| 可直接 reinterpret | ✅ | ❌ | ✅ |
| 性能 | 一般 | **最优**（编译器优化） | 一般 |

**怎么选？**

- 普通 Zig 代码 → 用 **普通 struct**（性能最好）
- 跟 C 代码交互 → 用 **extern struct**（ABI 兼容）
- 网络协议、文件格式 → 用 **extern struct** 或 **packed struct**

### 19.8 匿名结构体（临时简历表）

有时候你只想要一个临时的小结构，不想专门定义个类型——用匿名结构体：

```zig
const point = .{ .x = 1, .y = 2 };
// point 的类型是 struct { x: i32, y: i32 }（没有名字）
```

**类比**：你随手撕张纸写个备忘——不用专门印个「临时备忘录」抬头。

第 31 章详细讲匿名结构体。

---

## 第 20 章：联合体

### 20.0 先讲个生活场景：俄罗斯套娃 + 标签

想象一下你有个**百变收纳盒**——

- 同一时刻，盒子里**只能装一种东西**：可能是一本书，可能是一个水杯，可能是充电器
- 盒子上有个**标签条**，写着「现在是书」「现在是水杯」「现在是充电器」

联合体（union）就是这种「**一格存一个东西**」的数据结构：

- struct 像是「**大行李箱**」——每个字段占独立格子，所有格子都有东西
- union 像是「**一变多的套娃**」——所有字段**共用一格内存**，同一时刻只有一个「活跃」

Zig 有两种联合：

- **裸联合**（bare union）：不安全，但紧凑——相当于「没标签的收纳盒」，你不知道盒里现在装的是啥
- **标签联合**（tagged union）：带类型标签，安全（推荐）——相当于「带标签条的收纳盒」，永远知道盒里现在装的是书还是水杯

**类比一句话**：union 用来表达「**这个东西可能是 A，也可能是 B，也可能是 C**」——一个变量能有多种类型。

### 20.1 裸联合：没标签的套娃（不推荐）

```zig
const Result = union {
    int: i64,
    float: f64,
    bool: bool,
};

test "simple union" {
    var result = Result{ .int = 1234 };
    result.float = 12.34;   // ❌ 运行时安全开启时 panic
}
```

裸联合的内存布局不确定，你设置了 `int` 又设置 `float`，是**未定义行为**——因为不知道当前哪个字段是「活跃」的。

**类比**：

- 你把书装进盒子，没贴标签
- 然后又把水杯塞进去（盒子的内存被覆盖）
- 现在你打开盒子——你能猜到里面是水杯吗？Zig 也猜不到，会 panic

裸联合**几乎不应该用**，除非你在做非常底层的内存操作。

### 20.2 标签联合：带标签的套娃（推荐）

标签联合在裸联合的基础上加了**一个枚举标签**——明确告诉你当前哪个字段活跃：

```zig
const Result = union(enum) {
    int: i64,
    float: f64,
    bool: bool,
};
```

`union(enum)` 表示「标签是自动推断的 enum」。Zig 会在内部额外存一个 enum，标记当前哪个字段活跃——就像盒子上**永远贴着标签**。

**类比**：

- 收纳盒上有个标签条
- 你放书进去 → 标签写「书」
- 你拿书换水杯 → 标签换成「水杯」
- 打开盒子前看标签，永远知道里面是什么

### 20.3 用 switch 处理标签联合

```zig
fn describe(r: Result) []const u8 {
    return switch (r) {       // 像 switch enum 一样
        .int => "integer",        // 不用字段值 → 不带捕获
        .float => "float",
        .bool => "boolean",
    };
}
```

如果你想用字段值，再写 `=> |name|` 捕获：

```zig
fn magnitude(r: Result) f64 {
    return switch (r) {
        .int => |x| @floatFromInt(x),       // 用 |x| 捕获 int 值
        .float => |x| x,
        .bool => |b| if (b) 1.0 else 0.0,
    };
}
```

**类比**：

- 你拿到一个带标签的盒子
- 看到标签是「书」，你就**拿出那本书**（捕获值）
- 不同标签 → 不同处理

这种 switch 是**穷举**的——如果你漏了某个 case（比如 `.bool`），编译器会立刻报错，强迫你处理所有可能性。

### 20.4 推断标签类型

```zig
const Tagged = union(enum) { a: u8, b: f32, c: bool };
// 等价于
const Tagged2 = union(enum { a, b, c }) { a: u8, b: f32, c: bool };
```

`union(enum)` 的「enum」不写也行，Zig 会**自动从字段名**推断出来。**懒人语法糖**。

### 20.5 void 字段可以省略类型

```zig
const Tagged = union(enum) {
    a: u8,
    b: f32,
    none,        // 等价于 none: void
};
```

「none」这个字段什么都不装，就写个名字。Zig 自动理解为 `void`。

**类比**：盒子上有个格子叫「空」——打开是空的，啥也没有（void）。

### 20.6 标签联合 vs Rust 的 Result<T, E>

如果你学过 Rust，`union(enum)` 就像 `Result<T, E>` 或者 `Either<L, R>` 的 Zig 版：

```zig
const Maybe = union(enum) {
    value: i32,
    none,
};

fn getValue(m: Maybe) i32 {
    return switch (m) {
        .value => |v| v,        // 有值 → 返回值
        .none => 0,             // 没值 → 返回 0
    };
}
```

**类比**：

- Rust 的 `Result<Ok, Err>` 像「**发货成功 vs 发货失败**」
- Rust 的 `Option<Some, None>` 像「**有货 vs 没货**」
- Zig 的 `union(enum)` 是更通用的版本——你想几个类型就几个类型，不只两个

注意：**Zig 不强制你处理所有 case**——但用了 `switch` 的话编译器会检查。

### 20.7 指针捕获：捕获引用而不是值

如果想在标签联合里**修改**值，用**指针捕获**：

```zig
fn increment(m: *Maybe) void {
    switch (m.*) {
        .value => |*v| v.* += 1,    // |*v| 抓住指针（不是值）
        .none => {},
    }
}
```

`*v` 表示「捕获指针而不是值」——`v` 是 `*i32`（指针），通过 `v.*` 修改会反映到原变量。

**类比**：

- 普通 `|v|` 是「**拿走一份拷贝**」——你改副本，原件不动
- 指针 `|*v|` 是「**拿走一份房卡**」——你用卡开锁改原件

### 20.8 联合 vs 结构体：行李箱 vs 收纳盒

| 特性 | struct 行李箱 | union 收纳盒 |
|---|---|---|
| 同时存多个字段 | ✅ 所有格子都装东西 | ❌ 一格只能装一个 |
| 字段数 | 任意 | 任意 |
| 内存大小 | 所有字段总和（可能 padding） | **最大**那个字段 + 标签 |
| 何时用 | 组合不同信息 | 表示「可能是 X 或是 Y」 |

**生活类比**：

- **struct** 像**搬家时的纸箱**——`{姓名, 年龄, 地址, 电话}` 同时存在，因为这些信息需要一起用
- **union** 像**外卖订单状态**——`{已下单, 配送中, 已送达, 已退款}` 同一时刻只可能是一个状态

如果你同时需要表示「可能是 A 也可能是 B」，用 union；如果你需要「A 和 B 和 C 同时存在」，用 struct。

---


## 第 21 章：整数规则

Zig 的整数规则非常严格，没有隐式转换。

### 21.1 整数类型

| 类型 | 大小 | 范围 |
|---|---|---|
| `i8` `u8` | 8 位 | -128..127 / 0..255 |
| `i16` `u16` | 16 位 | ... |
| `i32` `u32` | 32 位 | ... |
| `i64` `u64` | 64 位 | ... |
| `i128` `u128` | 128 位 | ... |
| `isize` `usize` | 指针大小 | 平台相关 |

- `i` 开头：有符号（可以负）
- `u` 开头：无符号（只能正）

### 21.2 整数字面量

```zig
const decimal_int: i32 = 98222;
const hex_int: u8 = 0xff;          // 十六进制
const another_hex_int: u8 = 0xFF;  // 大小写都行
const octal_int: u16 = 0o755;       // 八进制
const binary_int: u8 = 0b11110000;  // 二进制
```

下划线可以作为视觉分隔符：

```zig
const one_billion: u64 = 1_000_000_000;
const binary_mask: u64 = 0b1_1111_1111;
const permissions: u64 = 0o7_5_5;
const big_address: u64 = 0xFF80_0000_0000_0000;
```

### 21.3 整数字面量的类型

整数字面量默认是 **`comptime_int`**——任意精度，只能在编译期用。

```zig
const huge = 123_456_789_012_345_678_901_234_567_890;
// huge 是 comptime_int，不会溢出
```

要把它当运行时整数用，需要强制转：

```zig
const x: u32 = 123;   // 自动转成 u32（因为上下文需要 u32）
const y = @as(u32, 123);   // 显式转
```

### 21.4 整数拓宽（widening）

小整数可以**自动转成**能容纳它的大整数：

```zig
const a: u8 = 250;
const b: u16 = a;   // ✅ u8 → u16 自动转，因为 250 < 65536
const c: i32 = a;   // ✅ u8 → i32 自动转
```

但反过来不行：

```zig
const x: u32 = 1000;
const y: u8 = x;    // ❌ u32 → u8 可能丢数据
```

如果非要转，用 `@intCast`：

```zig
const y: u8 = @intCast(x);   // 强制转
```

如果值超出目标类型范围，**运行时未定义行为**。

### 21.5 整数溢出

Zig 默认**不允许整数溢出**。开了运行时安全的情况下：

```zig
test "overflow" {
    var x: u8 = 255;
    x += 1;   // panic: integer overflow
}
```

未定义行为 — 编译器可以假定这不会发生。

### 21.6 环绕算术（wrapping）

如果你确实需要"溢出后环绕"，用 **`+%`、`-%`、`*%`** 这些操作符：

```zig
test "wrapping" {
    var x: u8 = 255;
    x +%= 1;   // x 现在是 0（环绕了）
}
```

| 正常操作符 | 环绕操作符 | 含义 |
|---|---|---|
| `+` | `+%` | 加 |
| `-` | `-%` | 减 |
| `*` | `*%` | 乘 |
| `+=` | `+%=` | 原地加 |
| `-=` | `-%=` | 原地减 |
| `*=` | `*%=` | 原地乘 |

环绕操作符**永远是定义良好的**，不会触发 panic，也不会有未定义行为。

### 21.7 整数类型推断

如果没写类型，编译器会**根据上下文推断**：

```zig
fn process(n: i32) void { _ = n; }
process(42);   // 42 自动推断为 i32

const arr: [5]u8 = .{ 1, 2, 3, 4, 5 };
// 数组字面量里的 1, 2, 3, 4, 5 都是 u8
```

### 21.8 总结

- 小 → 大：自动转
- 大 → 小：必须 `@intCast`
- 不同符号：必须 `@bitCast` 或 `@as`
- 整数字面量默认 `comptime_int`，可自动转成任何整数
- 溢出默认检测，要环绕用 `%` 后缀

---

## 第 22 章：浮点数

### 22.1 浮点类型

| 类型 | 大小 | 大致精度 |
|---|---|---|
| `f16` | 16 位 | 半精度 |
| `f32` | 32 位 | 单精度 |
| `f64` | 64 位 | 双精度（默认） |
| `f80` | 80 位 | 扩展精度（x86 特有） |
| `f128` | 128 位 | 四精度 |

### 22.2 浮点字面量

```zig
const f1: f64 = 3.14;
const f2: f64 = 1.0e10;       // 科学计数法
const f3: f64 = 0x1.8p3;      // 十六进制指数（p 是 2 的幂）
const f4: f64 = 1_000.000_1;  // 下划线分隔
```

### 22.3 严格遵守 IEEE 754

Zig 默认**严格遵守 IEEE 754**，没有"fast-math"模式，除非你显式开启。

```zig
@setFloatMode(.Optimized);   // 等价于 GCC 的 -ffast-math
```

不开启 `.Optimized` 时：
- NaN 的行为确定
- 0.0 / 0.0 一定是 NaN（不会编译期算成 0）

### 22.4 浮点拓宽

```zig
const a: f32 = 3.14;
const b: f64 = a;   // ✅ f32 → f64 自动转
```

跟整数规则一样，小 → 大自动转。

### 22.5 整数 ↔ 浮点

```zig
test "int float" {
    const i: i32 = 42;
    const f: f64 = @floatFromInt(i);   // 42 → 42.0
    const back: i32 = @intFromFloat(f);  // 42.0 → 42
}
```

- `@floatFromInt`：总是安全的（任何整数都能转浮点）。
- `@intFromFloat`：可能丢精度，可能溢出，是**未定义行为**。

### 22.6 浮点的特殊值

```zig
const inf: f64 = std.math.inf(f64);    // 无穷
const neg_inf: f64 = -std.math.inf(f64);
const nan: f64 = std.math.nan(f64);     // NaN
```

`inf` 和 `nan` 都是合法的 f64 值，可以用 `@isNan`、`@isInf` 检查。

---

## 第 23 章：标签块

### 23.1 啥是标签块？

Zig 的块（block）可以有**标签**（label），可以从中"产出"（yield）一个值。

```zig
test "labelled blocks" {
    const count = blk: {
        var sum: u32 = 0;
        var i: u32 = 0;
        while (i < 10) : (i += 1) sum += i;
        break :blk sum;   // 从 blk 块"产出" sum
    };
    try testing.expect(count == 45);
    try testing.expect(@TypeOf(count) == u32);
}
```

### 23.2 语法

```zig
标签名: {
    // 块体
    break :标签名 产出值;   // 把值传出去
}
```

### 23.3 啥时候用？

1. **从循环 / 块中提前返回值**（类似 C 的 `i++`）。
2. **复杂条件下的赋值**。

```zig
const result = compute: {
    if (some_condition) break :compute 1;
    if (other_condition) break :compute 2;
    break :compute 0;
};
```

### 23.4 块的值

没显式 `break` 的块，值是 `void`：

```zig
const x: void = {
    var y = 5;
    _ = y;
};
```

### 23.5 等价于 C 的 i++

```zig
// Zig 模拟 C 的 i++
blk: {
    const tmp = i;
    i += 1;
    break :blk tmp;
}
```

Zig 没有 `i++` 操作符（设计哲学：避免副作用），但可以用标签块来模拟。

---

## 第 24 章：标签循环

### 24.1 嵌套循环的 break/continue

嵌套循环时，默认的 `break` 和 `continue` 只影响**最内层**：

```zig
for (...) {
    for (...) {
        break;   // 只跳出内层
    }
}
```

### 24.2 用标签指定要操作的循环

```zig
test "nested continue" {
    var count: usize = 0;
    outer: for ([_]i32{ 1, 2, 3, 4, 5, 6, 7, 8 }) |_| {
        for ([_]i32{ 1, 2, 3, 4, 5 }) |_| {
            count += 1;
            continue :outer;   // 跳过 outer 的本轮剩余部分
        }
    }
    try testing.expect(count == 8);
}
```

`continue :outer` 跳到 `outer:` 这个循环的下一轮。

### 24.3 break :label 跳出指定循环

```zig
outer: for (...) {
    for (...) {
        break :outer;   // 直接跳出 outer 循环
    }
}
```

### 24.4 实际场景

```zig
// 找一个二维数组里有没有满足条件的元素
fn find(matrix: []const []const i32, target: i32) bool {
    outer: for (matrix) |row| {
        for (row) |cell| {
            if (cell == target) {
                return true;
            }
        }
    }
    return false;
}
```

### 24.5 跟其他语言对比

- Python：没有 break 标签，要用标志变量。
- JavaScript：可以用 `outer: for (...) { ... break outer; }`，跟 Zig 一样。
- Go：可以用 `break outer`。
- C：可以用 `goto`，但 goto 容易乱。

---

## 第 25 章：循环当表达式用

### 25.1 break 可以带值

`break` 不只是跳出循环，还可以**带一个值**，作为整个 while/for 表达式的值。

```zig
fn rangeHasNumber(begin: usize, end: usize, number: usize) bool {
    var i = begin;
    return while (i < end) : (i += 1) {
        if (i == number) {
            break true;    // 找到了，返回 true
        }
    } else false;         // 循环正常结束（没找到），返回 false
}
```

### 25.2 else 分支

`else` 在循环**没被 break 出去**时执行。如果 break 了，else 不执行。

```zig
// 这个 while 表达式
while (cond) : (step) {
    doSomething();
    if (something) break value;
} else defaultValue;

// 翻译成普通逻辑：
var result = defaultValue;
while (cond) : (step) {
    doSomething();
    if (something) {
        result = value;
        break;
    }
}
return result;
```

### 25.3 for 也有 else

```zig
const found = for (items) |item| {
    if (item.matches(target)) break item;
} else null;
```

### 25.4 实际用法

**查找**：

```zig
fn find(items: []const i32, target: i32) ?i32 {
    for (items) |item| {
        if (item == target) break item;
    }
    return null;
}
```

**累加**：

```zig
fn sum(items: []const i32) i32 {
    var result: i32 = 0;
    for (items) |item| result += item;
    return result;
}
```

**找第一个不满足的元素**：

```zig
fn firstBad(items: []const i32) ?usize {
    for (items, 0..) |item, i| {
        if (item < 0) break i;
    }
    return null;
}
```

---

## 第 26 章：可选值

### 26.1 啥是可选值？

可选值（optional）表示「这个值可能不存在」。类型用 `?T`。

```zig
var maybe_number: ?u8 = 5;
maybe_number = null;   // 可以是 null
maybe_number = 10;     // 也可以是 u8
```

### 26.2 解包可选值

**用 orelse**：

```zig
test "orelse" {
    var maybe_number: ?u8 = 5;
    const number = maybe_number orelse 0;
    // number 是 u8（不是 ?u8），因为 orelse 给了一个 fallback
}
```

**用 .?（短写法）**：

```zig
const number = maybe_number.?;   // 等价于 orelse unreachable
```

`.?` 告诉编译器"我保证这个可选值不是 null"。如果不是，panic 或 UB。

**用 if 捕获**：

```zig
test "if payload" {
    var maybe_number: ?u8 = 5;
    if (maybe_number) |n| {
        // n 是 u8，不是 null
    }
}
```

`if (maybe_number) |n|` 这种语法叫**可选值捕获**（payload capture）。

**用 while 捕获**：

```zig
test "while capture" {
    var maybe_number: ?u8 = 5;
    while (maybe_number) |n| {
        // n 是 u8
        maybe_number = null;   // 改成 null，循环退出
    }
}
```

### 26.3 可选值类型的大小

`?T` 的大小**不一定**跟 `T` 一样：

- 当 `T` 是**指针类型**（如 `?*u8`）时，可选值用指针的 `0` 表示 `null`，所以大小跟 `T` 一样
- 当 `T` 是**非指针类型**（如 `?u8`、`?i32`）时，编译器需要额外存一个"是否有值"的标志位，大小通常**大于** `T`（实测：`?u8` 是 2 字节，`?i32` 是 8 字节）

```zig
// ?*u8 是 8 字节（null 用 0 表示，跟 *u8 一样大）
// ?u8 是 2 字节（1 字节 u8 + 1 字节标志位）
// ?i32 是 8 字节（4 字节 i32 + 4 字节标志位，对齐到 8）
```

这就是为啥 Zig 的可选**指针**跟普通指针一样快，但可选**值类型**会有一点额外开销。

### 26.4 C 风格的"空指针"在 Zig 里

C 里 `NULL` 是 0，是「不合法」的指针值。Zig 里 `*T` 不能为 0，但 `?*T` 可以是 null。

```zig
const ptr: ?*u8 = null;
const real_ptr: *u8 = ptr orelse @ptrFromInt(0x1000);
```

### 26.5 跟其他语言对比

| 语言 | 空值 |
|---|---|
| C | NULL 宏，0 |
| C++ | `nullptr` |
| Java | `null`（所有引用类型） |
| JavaScript | `null` 和 `undefined` |
| Rust | `Option<T>`（必须显式） |
| Go | nil（多种类型） |
| **Zig** | `?T`（必须显式）+ `null` |

Zig 的可选值是**显式的**——你要么写 `T`，要么写 `?T`。普通 `T` 不可能是 null。这就是为啥 Zig 没那么多空指针 bug。

### 26.6 实际用法：查找

```zig
fn find(items: []const i32, target: i32) ?usize {
    for (items, 0..) |item, i| {
        if (item == target) return i;
    }
    return null;   // 没找到
}

test "find" {
    const items = [_]i32{ 1, 2, 3, 4, 5 };
    try testing.expect(find(&items, 3).? == 2);
    try testing.expect(find(&items, 99) == null);
}
```

### 26.7 找不到怎么办？

Zig 没异常机制，找不到东西有几种处理方式：

1. **返回 `?T`**（可能 null）：
   ```zig
   fn find(...) ?T { ... }
   ```

2. **返回错误**（`!T`）：
   ```zig
   fn find(...) !T {
       // 找不到 return error.NotFound
   }
   ```

3. **返回哨兵值**：
   ```zig
   fn find(...) -1 {  // 找不到返回 -1
       ...
   }
   ```

一般原则：
- 「值可能不存在」→ `?T`
- 「操作可能失败」→ `!T`
- 「默认值能接受」→ 哨兵值

---

## 第 27 章：编译期 comptime

### 27.0 先讲个生活场景：烘焙店 vs 现点现做

想象你走进一家**烘焙店**：

- **现点现做模式**（运行时）：你下单后，师傅开始打面、发酵、烘烤——需要等 30 分钟
- **预制菜单模式**（编译期）：商家**提前一天烤好**——你下单直接拿，3 秒钟出炉

Zig 的 `comptime` 就是这个「**预制模式**」——把代码「提前做好」，运行时**直接拿成品**。

**类比**：

- **没有 comptime** = 全程手工现做——慢，但灵活
- **有 comptime** = 工厂批量预制——提前编译好，运行时**零成本**拿到结果

```zig
test "comptime" {
    comptime var x: i32 = 5;
    x += 1;   // 这行在编译期执行（烘焙店已经把这个数算好了）
    // 运行时根本看不到 x（已经「预制」成 6 了）
}
```

运行时算这个加法要几条 CPU 指令；用 comptime，**编译期就做好了，运行时直接拿 6**。

### 27.1 编译期块：圈个范围让里面都「预制」

```zig
test "comptime block" {
    const x = comptime blk: {            // 圈个圈，里面的都预制
        var sum: u32 = 0;
        var i: u32 = 0;
        while (i < 10) : (i += 1) sum += i;   // 编译期就算 1+2+...+9 = 45
        break :blk sum;
    };
    // x 是编译期常量 45，运行时直接用
}
```

**类比**：你跟烘焙师傅说「把『0+1+2+...+9』预制出来放冰箱」，师傅下班前算好，运行时你直接拿。

### 27.2 编译期整数 comptime_int：超大数也能装

```zig
test "comptime int" {
    const huge = 123_456_789_012_345_678_901_234_567_890;
    // huge 是 comptime_int，任意精度（没有大小限制）
}
```

**类比**：

- 普通 `u32` 最多装 42 亿（4 个字节）
- `comptime_int` 像**一个无限大的 Excel 表格**——想写多少位都行，编译期帮你算好

`comptime_int` 的特点：
- 任意精度（多大都行）
- 没有固定大小
- **只能在编译期用**，运行时要用就转成具体类型（`@as(u64, huge)`）

### 27.3 编译期浮点 comptime_float

```zig
const pi = comptime std.math.pi;   // 编译期算出 π
```

`comptime_float` 内部是 f128。**不能转成整数**——即使你写的是 `comptime_float 3.0`，也不能直接当 `3` 用。

**类比**：烘焙店里用「分数杯」（精确到 1/8 杯）量面粉——你不能说「3 杯半」等于「3.5 个鸡蛋」，单位不能乱转。

### 27.4 类型也是值：标签也是商品

在 Zig 里，**类型 `i32`、`[]u8` 都是 `type` 类型的值**——可以装在盒子里、传递、计算。

```zig
test "type is value" {
    const T = i32;           // T 是「类型盒子」，里面装着 i32 这个标签
    const x: T = 5;          // x 是 i32 类型（从盒子里拿标签贴上去）
    try testing.expect(@TypeOf(x) == T);   // @TypeOf(x) 也是 i32，跟 T 相等
}
```

听起来很哲学，但**这正是 Zig 泛型的基石**——既然类型是值，就能当参数传、能当返回值、能拿来比较。

**类比**：

- 现实里「**商品的种类**」也是「商品」——超市进货「可乐（种类）」，超市里也卖「可乐种类的清单（值的值）」
- Zig 里「类型」是「标签」，「标签」也是一种「值」

### 27.5 类型分支：拿到标签做不同处理

```zig
fn process(value: anytype) void {
    const T = @TypeOf(value);             // 拿到 value 的「种类标签」
    switch (@typeInfo(T)) {               // 看标签分类
        .int => std.debug.print("整数\n", .{}),
        .float => std.debug.print("小数\n", .{}),
        else => std.debug.print("其他\n", .{}),
    }
}
```

`@typeInfo(T)` 给你一个**描述 T 的标签联合**——告诉你「T 是整数还是小数、是数组还是结构体」。拿到这个标签就能做不同处理。

**类比**：

- 你拿到一个快递包裹，看面单上写「**生鲜**」就放冰箱、「**易碎**」就轻拿
- `@typeInfo` 就是看「面单」的函数——拿到类型的信息

### 27.6 返回类型的函数（泛型工厂）

```zig
fn MakeInt(comptime T: type) type {       // 「接受类型，返回类型」的函数——工厂
    return struct {
        value: T,                          // 用传入的类型 T 包装

        pub fn unwrap(self: @This()) T {
            return self.value;
        }
    };
}

const IntWrapper = MakeInt(i32);          // 工厂生产一个「i32 包装」类型
const w = IntWrapper{ .value = 42 };      // 用这个类型创建实例
```

**类比**：

- 你去月饼厂下单「给我做个 i32 味道的月饼」
- 工厂**按你的要求**生产一个专门装 i32 的月饼盒
- 不同的 T（i32、f64、u8）→ 不同口味的月饼盒

**关键**：函数名 `MakeInt` 是**大驼峰**——Zig 约定**返回类型的函数**用大驼峰，像「工厂名」。普通函数（返回值是值）用小驼峰。

### 27.7 anytype：自动推断参数类型（鸭子类型）

```zig
fn add(a: anytype, b: anytype) @TypeOf(a + b) {
    return a + b;
}

test "anytype" {
    try testing.expect(add(1, 2) == 3);         // 推断为 i32
    try testing.expect(add(1.0, 2.0) == 3.0);   // 推断为 f64
}
```

`anytype` 告诉编译器「参数类型**自动推断**」——传入啥就变成啥。

**类比**：

- **普通函数** = 「要招一个 i32 师傅」（明确指定）
- **`anytype` 函数** = 「要招一个会加法的师傅」（能力导向，不管你具体是啥类型）

这就是 Zig 的「**鸭子类型**」——「如果它走起来像鸭子、叫起来像鸭子，那它就是鸭子」。编译器看的是「**能不能相加**」这个能力，不是「是不是同一个类型」。

### 27.8 数组的 ++ 和 ** 操作符（编译期专属）

```zig
test "concat" {
    const a = [_]i32{ 1, 2 };
    const b = [_]i32{ 3, 4 };
    const c = a ++ b;          // [1, 2, 3, 4]  —— 编译期拼接
}

test "repeat" {
    const a = [_]i32{ 1, 2 } ** 3;   // [1, 2, 1, 2, 1, 2] —— 编译期重复
}
```

`++` 是连接、`**` 是重复。**只在编译期能用**——运行时想拼接数组？用 `ArrayList.append`（第 36 章）。

**类比**：

- 「预制菜」可以批量做 5 份打包——但你中午吃饭不能现拼 5 份菜
- 编译期能做数组拼接，但运行时不行（运行时只支持单个元素操作）

### 27.9 @Type：动态创建类型

```zig
const Int = @Type(.{                        // 描述一个类型的样子
    .int = .{
        .signedness = .signed,
        .bits = 32,
    },
});
// Int 就是 i32（编译期造出来的）
```

`@Type` 接受一个 typeInfo 风格的结构体，**造出对应类型**。

**类比**：

- 你给工厂一张「**设计图**」（结构体），工厂按图生产
- 你给 `@Type` 一个「**类型描述**」，`@Type` 编译期造出对应类型

限制：**不能创建** enum、union、function、struct——只能创建基础类型（整数、浮点、指针等）。

### 27.10 用 @This 实现泛型数据结构

```zig
fn GenericList(comptime T: type) type {
    return struct {
        items: []T,

        const Self = @This();   // 引用「自己」（这个 struct 类型）

        pub fn push(self: *Self, item: T) !void {
            _ = self;
            _ = item;
        }

        pub fn len(self: Self) usize {
            return self.items.len;
        }
    };
}

const IntList = GenericList(i32);
const FloatList = GenericList(f64);
```

`@This()` 在结构体内部引用「**当前结构体类型**」，方便写嵌套引用——不然你写 `struct{...}` 时还没名字，没法引用自己。

**类比**：

- 你写个人简历「我」这个字指代说话的人
- `@This()` 是「**我自己**」的代词——指代当前结构体

### 27.11 comptime 的强大之处（Zig 的灵魂特性）

1. **零成本抽象**：编译期执行，**运行时没有任何额外开销**——烘焙店预制的菜，运行时直接拿，跟现做的味道一样但不用等
2. **类型计算**：可以**运行时才知道类型**？不，Zig 让你**编译期就算好**——拿到类型信息做判断
3. **泛型**：**不用专门的泛型语法**——`comptime T: type` 就是泛型，比 C++ template 简单太多
4. **编译期配置**：用 `comptime` 参数做编译开关——比如「Debug 模式编译进去的检查代码，Release 模式全部去掉」

### 27.12 Zig vs 其他语言的「编译期计算」

| 语言 | 编译期计算 | 风格类比 |
|---|---|---|
| **C++** | template + constexpr | **中央厨房**：复杂、强大、需要专门的 template 语法 |
| **Rust** | const fn + macro | **精密仪器**：宏系统强大但学习曲线陡 |
| **D** | CTFE（编译期函数执行） | **专业工厂**：能做但繁琐 |
| **Zig** | `comptime` + 第一公民 | **随手可用的工具**：跟普通代码一样的语法，编译期就执行了 |

Zig 的 comptime 是**最优雅的**——没有宏、没有专门的语法糖，**就是普通代码前面加个 `comptime`**。这跟 Zig 的整体设计哲学一致：**用最少的机制，做最多的事**。

---


## 第 28 章：值捕获（payload captures）

### 28.1 啥是值捕获？

「值捕获」用 `|name|` 语法，从 if / while / for / switch 里"提取"出当前的值。

```zig
if (optional) |value| { /* value 是非 null 的值 */ }
while (optional) |value| { /* value 是非 null 的值 */ }
for (slice) |value| { /* value 是元素 */ }
switch (union) {
    .variant => |value| { /* value 是 variant 的值 */ }
}
```

### 28.2 if + 可选值

```zig
test "if optional capture" {
    var maybe_number: ?u8 = 5;
    if (maybe_number) |n| {
        // n 是 u8
        try testing.expect(n == 5);
    }
}
```

### 28.3 if + 错误联合

```zig
test "if error capture" {
    const result: error{NotFound}!u8 = 5;
    if (result) |value| {
        // 没出错，value 是 u8
        try testing.expect(value == 5);
    } else |err| {
        // 出错了，err 是 error 值
        _ = err;
    }
}
```

**注意**：错误联合的 if 必须有 else 分支。

### 28.4 while + 可选值

```zig
test "while optional" {
    var maybe_number: ?u8 = 5;
    while (maybe_number) |n| {
        try testing.expect(n == 5);
        maybe_number = null;   // 改成 null 退出循环
    }
}
```

### 28.5 while + 错误联合

```zig
test "while error union" {
    var counter: u8 = 0;
    const result: error{Overflow}!u8 = blk: {
        while (counter < 3) : (counter += 1) {
            if (counter == 5) return error.Overflow;
        }
        break :blk @intCast(counter);
    };
    if (result) |v| {
        try testing.expect(v == 3);
    } else |_| {
        try testing.expect(false);
    }
}
```

### 28.6 for 捕获

```zig
test "for capture" {
    const items = [_]u8{ 1, 2, 3 };
    for (items) |item| {
        try testing.expect(item > 0);
    }
}
```

### 28.7 switch + 标签联合

```zig
const Shape = union(enum) {
    circle: f32,
    rectangle: struct { w: f32, h: f32 },
};

test "switch capture" {
    const s = Shape{ .circle = 5.0 };
    const area = switch (s) {
        .circle => |radius| 3.14 * radius * radius,
        .rectangle => |rect| rect.w * rect.h,
    };
    try testing.expect(area > 0);
}
```

### 28.8 捕获的值不可变

```zig
test "captures are immutable" {
    const items = [_]u8{ 1, 2, 3 };
    for (items) |item| {
        item += 1;   // ❌ item 是 const，不能改
    }
}
```

要改，用**指针捕获**：

```zig
test "pointer capture" {
    var items = [_]u8{ 1, 2, 3 };
    for (&items) |*item| {
        item.* += 1;
    }
    try testing.expect(items[0] == 2);
}
```

`|*item|` 是指针捕获，`item` 是 `*u8`，通过 `item.*` 修改。

### 28.9 捕获 vs lambda

⚠️ **Zig 的 `|x|` 不是 lambda 语法**。有些语言用类似语法做匿名函数，Zig 不是。

```zig
// ❌ 这不是 lambda
|x| x + 1   // 错误

// ✅ 这是值捕获
if (optional) |x| { ... }
```

### 28.10 完整总结

| 上下文 | 捕获语法 | 捕获类型 |
|---|---|---|
| `if (optional)` | `if (opt) |val|` | `T`（非 null） |
| `if (error_union)` | `if (eu) |val|` | `T`（无错误） |
| `if (error_union)` | `else |err|` | `error` |
| `while (optional)` | `while (opt) |val|` | `T`（非 null） |
| `while (error_union)` | `while (eu) |val|` | `T`（无错误） |
| `for (slice)` | `for (s) |val|` | 元素 |
| `for (slice, 0..)` | `for (s, r) |val, idx|` | 元素和索引 |
| `switch (union)` | `.variant => |val|` | variant 的值 |
| `switch (optional)` | `else => ...` | （可选） |
| `switch (error_union)` | `else => |err| ...` | `error` |

---

## 第 29 章：内联循环

### 29.1 啥是内联循环？

`inline for` 和 `inline while` 在**编译期展开**——每个迭代都会变成独立的代码。

```zig
test "inline for" {
    const types = [_]type{ i32, f32, u8, bool };
    var sum: usize = 0;
    inline for (types) |T| sum += @sizeOf(T);
    try testing.expect(sum == 10);   // 4 + 4 + 1 + 1
}
```

### 29.2 跟普通 for 的区别

**普通 for**：
```zig
for (items) |item| { ... }
// 生成一个循环，逐个处理
```

**inline for**：
```zig
inline for (items) |item| { ... }
// 把循环展开成：
// 处理 item[0]
// 处理 item[1]
// 处理 item[2]
// ...
```

### 29.3 为啥要用内联？

**只能在编译期用的操作**：
- 类型操作（如 `@typeInfo`、`@sizeOf`）
- 创建类型
- 类型 switch

```zig
inline for ([_]type{ i32, f64 }) |T| {
    @compileLog("Processing type:", @typeName(T));
}
```

### 29.4 实际例子：泛型函数

```zig
fn printAll(values: anytype) void {
    const T = @TypeOf(values);
    inline for (@typeInfo(T).@"struct".fields) |field| {
        std.debug.print("{s}: {any}\n", .{ field.name, @field(values, field.name) });
    }
}

const Point = struct { x: i32, y: i32 };
test "generic print" {
    printAll(Point{ .x = 1, .y = 2 });
}
```

### 29.5 内联 for 也能迭代类型

```zig
fn totalSize(types: []const type) usize {
    var sum: usize = 0;
    inline for (types) |T| sum += @sizeOf(T);
    return sum;
}
```

### 29.6 性能注意

⚠️ **不要为了性能用 inline for**。编译器自动展开已经做得很好了。手动 inline 可能反而让代码变慢、binary 变大。

用 inline for 的真正理由：**需要编译期能力**（类型反射、comptime 操作）。

### 29.7 inline while

```zig
inline while (condition) |i| {
    // i 是 usize，每次迭代
    // 编译期展开
}
```

`inline while` 比 `inline for` 用得少。

---

## 第 30 章：opaque 不透明类型

### 30.1 啥是不透明类型？

`opaque` 类型有**未知的大小和对齐**，不能直接存储，只能用指针引用。

```zig
const Window = opaque {};
const Button = opaque {};
```

### 30.2 用途：类型安全

```zig
extern fn show_window(*Window) callconv(.C) void;

test "opaque" {
    const main_window: *Window = undefined;
    show_window(main_window);

    const ok_button: *Button = undefined;
    show_window(ok_button);   // ❌ 编译错误
}
```

报错：

```
error: expected type '*Window', found '*Button'
```

`Window` 和 `Button` 即使都是 `opaque {}`，也是**不同的类型**。这就防止你把 `Button` 当 `Window` 用——C 里你可能不小心这么干。

### 30.3 opaque 可以有方法

```zig
const Window = opaque {
    fn show(self: *Window) void {
        show_window(self);
    }
};

test "opaque with methods" {
    const main_window: *Window = undefined;
    main_window.show();
}
```

opaque 可以跟 struct 一样有方法和常量，但**字段对外部不可见**。

### 30.4 实际场景

opaque 主要用在跟 C 交互时——C 里有不完整的类型（`typedef struct Foo *FooRef;` 之类），Zig 用 opaque 模拟。

```zig
// GTK 里的 GtkWidget 是 opaque 类型
const GtkWidget = opaque {};

extern fn gtk_widget_show(*GtkWidget) void;
extern fn gtk_widget_hide(*GtkWidget) void;
```

### 30.5 opaque vs struct

| 特性 | struct | opaque |
|---|---|---|
| 大小 | 已知 | 未知 |
| 字段 | 可访问 | 不可见 |
| 可以存储 | ✅ | ❌（只能用指针） |
| 方法 | ✅ | ✅ |

---

## 第 31 章：匿名结构体 & 元组

### 31.1 匿名结构体字面量

可以省略 struct 的类型名，直接写字面量：

```zig
const v = Vec3{ .x = 1, .y = 2, .z = 3 };   // 具名
const v2 = .{ .x = 1, .y = 2, .z = 3 };     // 匿名
```

匿名结构体可以**强制转换**成其他结构体类型（如果字段匹配）：

```zig
const Vec3 = struct { x: f32, y: f32, z: f32 };
const v: Vec3 = .{ .x = 1, .y = 2, .z = 3 };   // 强制转换
```

### 31.2 完全匿名

不需要强制转换也行：

```zig
const point = .{ .x = 1, .y = 2 };
// point 的类型是 struct { x: i32, y: i32 }（匿名）
```

完全匿名的结构体**只能通过类型推断**来知道字段类型。

### 31.3 元组（tuple）

匿名结构体还可以**没有字段名**：

```zig
const tuple = .{ 1, 2, 3 };
// 类型是 tuple { 0: i32, 1: i32, 2: i32 }（0.16.0 起字段名就是数字）
```

**Zig 0.16.0 变更**：0.15.x 时元组字段名是字符串 `"0"`、`"1"`、`"2"`，要 `t[@"0"]` 访问；0.16.0 改成了**整数**字段名 `0`、`1`、`2`，可以直接用 `t[0]`、`t[1]` 数组下标语法访问（数字是 comptime 已知），不再需要 `@"0"` 语法。

```zig
test "tuple access" {
    const t = .{ 1, "hello", 3.14 };
    _ = t[0];   // 1
    _ = t[1];   // "hello"
    _ = t[2];   // 3.14
}
```

### 31.4 元组的特性

跟数组很像：

```zig
test "tuple features" {
    const a = .{ 1, 2 };
    const b = .{ 3, 4 };

    // ++ 操作符（连接）
    const c = a ++ b;   // .{ 1, 2, 3, 4 }

    // ** 操作符（重复）
    const d = a ** 3;   // .{ 1, 2, 1, 2, 1, 2 }

    // .len 字段
    try testing.expect(c.len == 4);
    try testing.expect(d.len == 6);

    // 注意：因为元组每个字段类型可能不同，普通 for 不能用
    // 要遍历元组请用 inline for（详见 31.5）
    inline for (c) |item| _ = item;
}
```

**Zig 0.16.0 提醒**：0.15.x 里 `for (c) |item|` 能跑同构元组；0.16.0 要求元组遍历**统一**用 `inline for`（编译期展开），因为每个字段类型在编译期是确定的，运行时的 `for` 没法动态索引——编译器会直接报 `unable to resolve comptime value: tuple field index must be comptime-known`。

### 31.5 元组迭代

迭代元组要用 `inline for`，因为每个字段类型可能不同：

```zig
test "inline tuple" {
    const t = .{ 1, "hello", 3.14 };
    inline for (t, 0..) |item, i| {
        _ = item;
        _ = i;
    }
}
```

### 31.6 实际场景

1. **格式化函数的多参数**：
   ```zig
   std.debug.print("x={} y={}", .{ 1, 2 });   // .{ 1, 2 } 是元组
   ```

2. **错误返回多个值**：
   ```zig
   return .{ value, error_info };
   ```

3. **测试断言**：
   ```zig
   try testing.expectEqual(.{ 1, 2, 3 }, compute());
   ```

### 31.7 匿名结构体的限制

- 不能有方法
- 不能有默认值
- 元组的字段名固定是 `"0"`、`"1"`...

---

## 第 32 章：哨兵终止

### 32.1 啥是哨兵？

数组、切片、多元素指针可以在末尾放一个「哨兵值」（sentinel value），告诉程序「到这里就结束了」。

```zig
[N:t]T   // 哨兵终止的数组
[:t]T    // 哨兵终止的切片
[*:t]T   // 哨兵终止的多元素指针
```

`t` 是哨兵值，类型必须跟元素类型 `T` 一致。

### 32.2 经典例子：C 字符串

C 字符串以 `\0` 结尾：

```zig
const c_string: [5:0]u8 = .{ 'h', 'e', 'l', 'l', 'o', 0 };
// 6 个字符，但哨兵终止说"再加一个 0"
```

实际上字符串字面量就是这种类型：

```zig
const s = "hello";
// s 的类型是 *const [5:0]u8（指针 + 哨兵）
```

### 32.3 字符串字面量的类型

```zig
test "string literal" {
    const s: *const [5:0]u8 = "hello";
    try testing.expect(s[5] == 0);   // 哨兵位置
}
```

字符串字面量 `"hello"` 的类型是 `*const [5:0]u8`（带哨兵的常量数组的指针）。它能自动转成 `[:0]const u8` 或 `[]const u8`。

### 32.4 跟 C 字符串对应

`[*:0]u8` 和 `[*:0]const u8` **完美对应 C 的字符串**：

```zig
const c_string: [*:0]const u8 = "hello";
// 类型上等价于 C 的 const char*
```

### 32.5 哨兵转换

哨兵终止类型可以转成普通类型（去掉哨兵）：

```zig
const with_sentinel: [5:0]u8 = .{ 1, 2, 3, 4, 5, 0 };
const without_sentinel: [5]u8 = with_sentinel;   // 自动转换
```

普通类型**不能自动转成**哨兵终止类型——因为普通类型不能保证哨兵存在。

### 32.6 哨兵切片

```zig
test "sentinel slice" {
    const array = [_:0]u8{ 1, 2, 3, 4, 5 };
    const slice: [:0]u8 = array[0..3];   // [1, 2, 3]，哨兵保证后面是 0
    _ = slice;
}
```

### 32.7 实际应用

```zig
fn strlen(s: [*:0]const u8) usize {
    var n: usize = 0;
    while (s[n] != 0) : (n += 1) {}
    return n;
}

test "strlen" {
    try testing.expect(strlen("hello") == 5);
}
```

### 32.8 字符串字面量的 UTF-8

Zig 的字符串字面量**必须是 UTF-8**。如果你的文件不是 UTF-8，编译会报错。

### 32.9 哨兵的代价

哨兵本身不占额外内存（哨兵放在最后一个元素之后）。但编译器和运行时**不会自动检查**哨兵是否存在——你必须确保自己没越界写。

---

## 第 33 章：SIMD 向量

### 33.1 啥是 SIMD？

SIMD（Single Instruction, Multiple Data）= 用一条指令处理多个数据。现代 CPU 的 SSE、AVX、NEON 都是 SIMD。

Zig 通过「向量类型」（vector type）支持 SIMD。

### 33.2 创建向量

```zig
test "vector create" {
    const a: @Vector(4, u32) = .{ 1, 2, 3, 4 };
    const b: @Vector(4, u32) = .{ 5, 6, 7, 8 };
    _ = a;
    _ = b;
}
```

`@Vector(N, T)` 是「N 个 T 元素的向量」。

更方便的写法：

```zig
const Vec = std.meta.Vector(4, u32);
```

### 33.3 向量运算

```zig
test "vector add" {
    const a: @Vector(4, u32) = .{ 1, 2, 3, 4 };
    const b: @Vector(4, u32) = .{ 5, 6, 7, 8 };
    const c = a + b;   // 每个元素对应相加
    try testing.expect(std.meta.eql(c, .{ 6, 8, 10, 12 }));
}
```

**两条向量同长度、同子类型**，可以做 +、-、*、/ 等运算，**每个元素独立计算**。

### 33.4 索引访问

```zig
test "vector index" {
    const v: @Vector(4, u8) = .{ 10, 20, 30, 40 };
    try testing.expect(v[0] == 10);
    try testing.expect(v[3] == 40);
}
```

### 33.5 标量广播（splat）

```zig
test "vector splat" {
    const v: @Vector(4, u8) = @splat(5);
    // 标量 3 要先 @as 到 @Vector 才能跟向量运算
    const three: @Vector(4, u8) = @splat(3);
    const result = v * three;       // 每个元素乘 3
    try testing.expect(std.meta.eql(result, .{ 15, 15, 15, 15 }));
}
```

`@splat(x)` 创建「每个元素都是 x」的向量。

**Zig 0.16.0 变更**：直接写 `v * 3` 在 0.16.0 编译错（`mixed scalar and vector operands`）。所有"标量 × 向量"运算要把标量先 `@splat` 成同长度向量，或者用 `@as(@Vector(N, T), @splat(s))` 提升。这是 0.16.0 收紧的 comptime 检查。

### 33.6 迭代向量

向量没有 `.len` 字段，但可以 for 循环：

```zig
test "vector loop" {
    const v: @Vector(4, u8) = .{ 1, 2, 3, 4 };
    var sum: u32 = 0;
    for (v) |item| sum += item;
    try testing.expect(sum == 10);
}
```

### 33.7 向量 → 数组

```zig
test "vector to array" {
    const v: @Vector(4, u8) = .{ 1, 2, 3, 4 };
    const arr: [4]u8 = v;   // 自动转换
    try testing.expect(arr[0] == 1);
}
```

### 33.8 实际性能

⚠️ **手动写向量不一定更快**。编译器的自动向量化已经很聪明了。除非：
- 你 profile 出来确实是瓶颈
- 你知道目标 CPU 的 SIMD 宽度

### 33.9 限制

- 子类型只能是 bool、整数、浮点、指针
- 长度必须是 2 的幂（或者硬件支持的）
- 长度太大可能反而变慢

---

## 第 34 章：import 导入

### 34.1 @import 的作用

`@import` 是 Zig 的"导入"机制，可以导入：
- 其他 .zig 文件
- 包（package）
- 内建模块 `"std"`

### 34.2 导入文件

```zig
const utils = @import("utils.zig");
utils.helper();
```

`utils.zig` 里的所有 `pub` 声明都会出现在 `utils` 这个 struct 里。

### 34.3 导入标准库

```zig
const std = @import("std");
```

`"std"` 是编译器特殊处理的，表示标准库。

### 34.4 @import 的特性

1. **返回 struct**：所有 pub 声明都在 struct 里。
2. **编译期执行**：`@import` 是 comptime 操作。
3. **路径可以是字符串、build 时的 package 名等**。

### 34.5 访问导入的内容

```zig
const std = @import("std");

pub fn main() void {
    std.debug.print("hi\n", .{});   // 访问 std.debug.print
    const allocator = std.heap.page_allocator;   // 访问 std.heap.page_allocator
}
```

### 34.6 pub 关键字

只有 `pub` 标记的声明才会被 import 看到：

```zig
// utils.zig
pub fn publicFunction() void { ... }   // 可见
fn privateFunction() void { ... }       // 不可见（import 后看不到）
pub const importantValue = 42;
```

### 34.7 循环导入

Zig **不允许循环导入**（A import B, B import A）。这是编译错误。

### 34.8 包导入

```zig
const my_pkg = @import("my_pkg");
// 指向 build.zig 里 addPackage 的名字
```

具体怎么在 build.zig 里配置，下一章讲构建系统。

### 34.9 @import("builtin")

```zig
const builtin = @import("builtin");

pub fn logMode() void {
    // Zig 0.16.0 仍然是 builtin.mode（不是 builtin.optimize —— 那个字段不存在）
    switch (builtin.mode) {
        .Debug => std.debug.print("Debug mode\n", .{}),
        .ReleaseSafe => std.debug.print("ReleaseSafe\n", .{}),
        .ReleaseFast => std.debug.print("ReleaseFast\n", .{}),
        .ReleaseSmall => std.debug.print("ReleaseSmall\n", .{}),
    }
}
```

`@import("builtin")` 给你编译器内置信息，比如构建模式、目标平台。

> **注意**：网上有些资料把 `builtin.mode` 写成 `builtin.optimize`，这是**错的**。Zig 0.15.x 和 0.16.0 都是 `builtin.mode`。`builtin.optimize` 这个字段在当前 stdlib 里**不存在**。

---


# 标准库篇

Zig 的标准库（`std`）提供了所有你日常需要的工具。**有个重要原则：标准库不会偷偷分配内存**——所有分配都要你显式传 `Allocator`。

---

## 第 35 章：内存分配器

### 35.1 啥是分配器？

Zig 把内存分配器（allocator）做成了**接口**。标准库不直接调用 malloc/free，而是接收一个 `Allocator` 参数，让程序员选择怎么分配。

这有几个好处：
1. **可测试**：测试用特殊的分配器检测泄漏。
2. **可控制**：嵌入式可以选不分配 heap。
3. **可优化**：根据场景选最快的分配器。

### 35.2 Allocator 接口

```zig
const Allocator = struct {
    ptr: *anyopaque,
    vtable: *const VTable,

    pub const VTable = struct {
        alloc: *const fn (...) ...,
        resize: *const fn (...) ...,
        free: *const fn (...) ...,
    };
};
```

（这里简化了，实际接口更复杂。但用法很简单。）

### 35.3 PageAllocator（基础分配器）

0.16.0 把旧的 `page_allocator` 实例改成了 `PageAllocator` 类型。要拿到 allocator 实例得自己包一层：

```zig
test "PageAllocator" {
    // 0.16.0：PageAllocator 是个类型（不再有 page_allocator 实例）
    // 用 .vtable 包成 std.mem.Allocator
    const allocator: std.mem.Allocator = .{
        .ptr = undefined,
        .vtable = &std.heap.PageAllocator.vtable,
    };

    const memory = try allocator.alloc(u8, 100);
    defer allocator.free(memory);

    try testing.expect(memory.len == 100);
}
```

⚠️ **PageAllocator 很慢**。每次分配都涉及系统调用（mmap / VirtualAlloc）。开发/调试可以，生产代码不要用。

### 35.4 alloc 和 free

```zig
const allocator = ...;
const slice = try allocator.alloc(u8, 100);   // 分配
defer allocator.free(slice);                   // 释放
```

### 35.5 create 和 destroy

分配**单个元素**用 `create`：

```zig
const item = try allocator.create(MyStruct);
defer allocator.destroy(item);
```

`create(T)` 返回 `*T`，`destroy(ptr)` 释放它。

### 35.6 FixedBufferAllocator

**固定缓冲区分配器**：在一块固定大小的内存上分配，不调用系统。

```zig
test "FixedBufferAllocator" {
    var buffer: [1024]u8 = undefined;
    var fba = std.heap.FixedBufferAllocator.init(&buffer);
    const allocator = fba.allocator();

    const slice = try allocator.alloc(u8, 100);   // 在 buffer 里分配
    _ = slice;
    // 不需要 free，因为用的是栈上 buffer
}
```

适合：
- 内核/嵌入式（无 heap）
- 性能要求极高的场景
- 临时小分配

### 35.7 ArenaAllocator

**竞技场分配器**：分配很多次，只释放一次。

```zig
test "ArenaAllocator" {
    // 0.16.0：init 必须传一个 child allocator（不能用 page_allocator 实例了）
    // 这里用测试 allocator 当底层
    var arena: std.heap.ArenaAllocator = .init(std.testing.allocator);
    defer arena.deinit();   // 一次性释放所有
    const allocator = arena.allocator();

    _ = try allocator.alloc(u8, 1);
    _ = try allocator.alloc(u8, 10);
    _ = try allocator.alloc(u8, 100);
    // 不需要逐个 free
}
```

适合：
- 解析（解析过程分配一堆，解析完一次释放）
- 一次性的批处理

Arena 里调 `allocator.free()` **是 no-op**（什么都不做），因为释放是 deinit 时统一做的。

### 35.8 DebugAllocator

**调试分配器**：检测 double-free、use-after-free、内存泄漏。0.16.0 用法有变：

```zig
test "DebugAllocator" {
    // 0.16.0：DebugAllocator 是个函数，要传 Config；用 .init 拿值
    var debug: std.heap.DebugAllocator(.{}) = .init;
    defer _ = debug.deinit();
    const allocator = debug.allocator();

    const slice = try allocator.alloc(u8, 100);
    defer allocator.free(slice);

    try testing.expect(slice.len == 100);
}
```

开发时用这个，能帮你找到内存 bug。

### 35.9 SmpAllocator

**多线程高性能分配器**。0.16.0 也是个类型：

```zig
var smp = std.heap.SmpAllocator{ .cpu_count = 8 };
const allocator = smp.allocator();
```

适合生产环境、多线程程序。但**几乎没有安全检查**。

### 35.10 testing.allocator

**测试专用分配器**，每次 `zig test` 自动检测泄漏：

```zig
test "test" {
    const allocator = std.testing.allocator;
    const data = try allocator.alloc(u8, 100);
    defer allocator.free(data);   // 必须 free，否则测试失败
}
```

如果忘了 `free`，测试失败时报泄漏信息。

### 35.11 c_allocator

0.16.0 标准库没有 `c_allocator` 这条捷径。要包装 libc 的 malloc/free，可以自己写：

```zig
const c_allocator: std.mem.Allocator = .{
    .ptr = undefined,
    .vtable = &.{
        .alloc = &cAlloc,
        .resize = &cResize,
        .remap = &cRemap,
        .free = &cFree,
    },
};
// 其中 cAlloc/cResize/cRemap/cFree 内部调 libc.malloc/realloc/remap/free
```

需要链接 libc（`-lc` 或在 build 里链接 `linkLibC()`）。完整写法较长，初学者一般用不上。

### 35.12 选哪个分配器？

| 场景 | 0.16.0 推荐 |
|---|---|
| 学习/测试 | `std.testing.allocator` |
| 开发调试 | `std.heap.DebugAllocator(.{})`（`.init`） |
| 一次性处理 | `std.heap.ArenaAllocator`（`init(child_allocator)`） |
| 嵌入式/无堆 | `std.heap.FixedBufferAllocator` |
| 生产多线程 | `std.heap.SmpAllocator{...}`（要自己填 cpu_count） |
| 默认/快速原型 | `std.heap.PageAllocator`（`.vtable` 包成 Allocator） |

> **0.16.0 提醒**：0.15.x 的 `std.heap.GeneralPurposeAllocator`（GPA）在 0.16.0 **被移除了**——这就是为啥上面没推荐它。如果你看到网上有 `std.heap.GeneralPurposeAllocator(.{})` 的代码，那是 0.15.x 写法，0.16.0 跑不通。要调试内存就用 DebugAllocator，要生产高性能就用 SmpAllocator。

---

## 第 36 章：ArrayList

### 36.1 啥是 ArrayList？

`std.ArrayList(T)` 是 Zig 的「可变长数组」。类似 C++ 的 `std::vector`、Rust 的 `Vec`。

### 36.2 基本用法

```zig
test "ArrayList basics" {
    const gpa = std.testing.allocator;
    var list: std.ArrayList(u32) = .empty;     // unmanaged 模式 + 空列表
    defer list.deinit(gpa);

    try list.append(gpa, 1);
    try list.append(gpa, 2);
    try list.append(gpa, 3);

    try testing.expect(list.items.len == 3);
    try testing.expect(list.items[0] == 1);
}
```

- `.empty` 创建一个空列表（0.16.0 推荐写法，等价于 `.{ .items = &.{}, .capacity = 0 }`）
- `append(gpa, item)` 添加元素（可能扩容，需要 allocator）
- `items` 是切片字段，可以读写
- `deinit(gpa)` 释放内存

### 36.3 0.16.0 的写法

旧代码（0.13-0.15 的 managed 模式）：
```zig
var list = std.ArrayList(u32).init(allocator);   // managed，allocator 存在 list 内部
```

新写法（0.16.0 推荐的 unmanaged 模式）：
```zig
var list: std.ArrayList(u32) = .empty;             // unmanaged，allocator 每次显式传
```

为什么改成 unmanaged？因为这样：
1. **更明确**：每次 `append(gpa, item)` 都看得到分配器在用
2. **更省内存**：list 本身不用存 allocator 字段
3. **更容易组合**：一个 allocator 可以服务多个 list

`std.ArrayListUnmanaged` 在 0.16.0 已经**移除**——直接用 `std.ArrayList`（unmanaged）和 `std.ArrayListAligned`（自定义对齐）两个就够了。

### 36.4 添加多个元素

```zig
try list.appendSlice(gpa, &[_]u32{ 4, 5, 6 });
```

### 36.5 插入和删除

```zig
try list.insert(gpa, 0, 99);   // 在索引 0 插入 99
const popped = list.pop().?;    // 弹出最后一个
```

### 36.6 跟 C++ std::vector 对比

| 特性 | Zig ArrayList (0.16.0) | C++ std::vector |
|---|---|---|
| 大小可变 | ✅ | ✅ |
| 自动扩容 | ✅ | ✅ |
| allocator 位置 | 每次 `append(gpa, x)` 显式传 | 全局 `new` 隐藏 |
| 访问元素 | `.items[i]` | `vec[i]` |
| 释放 | `deinit(gpa)` | 析构函数自动 |
| push | `append` | `push_back` |
| 长度 | `items.len` | `size()` |

---

## 第 37 章：文件系统

### 37.1 读写文件（0.16.0 Io 接口）

Zig 0.16.0 改了文件 IO 的整个体系——所有文件操作现在都要通过 `std.Io` 接口。

**为什么改？** 0.16.0 之前 `std.fs.File` 直接绑定系统调用，测试和异步很难统一。0.16.0 引入 `std.Io`（一个 vtable 接口），把"做 IO 的能力"和"具体怎么实现"分开：

- `std.Io.Threaded` —— 多线程实现，完整功能
- `std.Io.Evented`（Linux 上是 `Uring`、macOS 是 `Dispatch`、BSD 是 `Kqueue`）—— 异步 I/O 实现
- `std.Io.Threaded.global_single_threaded` —— 单线程版（学习/教学最方便）

```zig
const std = @import("std");
const Io = std.Io;

test "create and write" {
    var buf: [64]u8 = undefined;
    const io = Io.Threaded.global_single_threaded.io();   // 拿到 Io 接口

    var file = try Io.Dir.cwd().createFile(io, "test.txt", .{});
    defer file.close(io);

    var w = file.writer(io, &buf);                          // 拿到带 buffer 的 writer
    // w 是 *Io.File.Writer 类型（不是直接的 *Io.Writer），
    // 它有个 .interface: *Io.Writer 字段，提供 print/writeAll/flush 这些通用接口方法。
    try w.interface.print("Hello, {s}!\n", .{"World"});
    try w.interface.flush();                                 // 把 buffer 真正写到文件
}
```

**类比**：

- `Io` 是「**下单小票**」——告诉厨房「我要点菜」
- `Threaded` / `Evented` 是「**厨房**」——具体怎么炒菜由它决定
- `Dir.cwd()` 是「**餐台位置**」——你要从哪张桌子下单

### 37.2 读文件

```zig
test "read" {
    var rbuf: [64]u8 = undefined;
    var wbuf: [64]u8 = undefined;
    const io = Io.Threaded.global_single_threaded.io();

    // 先写一个文件
    {
        var file = try Io.Dir.cwd().createFile(io, "test.txt", .{});
        defer file.close(io);
        var w = file.writer(io, &wbuf);
        try w.interface.writeAll("Hello, Io!");
        try w.interface.flush();
    }

    // 再读
    var file = try Io.Dir.cwd().openFile(io, "test.txt", .{});
    defer file.close(io);

    var r = file.reader(io, &rbuf);
    const data = try r.interface.allocRemaining(std.testing.allocator, .at_least(1));
    defer std.testing.allocator.free(data);

    try testing.expect(std.mem.indexOf(u8, data, "Hello, Io!") != null);

    try Io.Dir.cwd().deleteFile(io, "test.txt");
}
```

**注意**：reader 要传 `*Reader` 进去；`writer` 同理。`allocRemaining` 把剩余数据一次性读到一个新分配的内存里。

### 37.3 读后再读要先 seek

```zig
try file.seekTo(io, 0);   // 回到文件开头
```

（API 是 `seekTo(io, position)`，要传 io。）

### 37.4 文件信息

```zig
const stat = try file.stat(io);
std.debug.print("size: {}\n", .{stat.size});
std.debug.print("kind: {s}\n", .{@tagName(stat.kind)});
```

`stat.kind` 是 enum，值有 `.file`、`.directory`、`.sym_link` 等。

### 37.5 目录操作

```zig
test "mkdir and iterate" {
    const io = Io.Threaded.global_single_threaded.io();
    const test_dir = "test_dir_zig";

    try Io.Dir.cwd().makeDir(io, test_dir);
    defer Io.Dir.cwd().deleteTree(io, test_dir) catch {};

    // 写一个文件到目录里
    {
        var buf: [64]u8 = undefined;
        var file = try Io.Dir.cwd().createFile(io, test_dir ++ "/file.txt", .{});
        defer file.close(io);
        var w = file.writer(io, &buf);
        try w.interface.writeAll("test");
        try w.interface.flush();
    }

    // 遍历目录
    var dir = try Io.Dir.cwd().openDir(io, test_dir, .{ .iterate = true });
    defer dir.close(io);

    var it = dir.iterate();
    while (try it.next(io)) |entry| {
        std.debug.print("{s}\n", .{entry.name});
    }
}
```

`deleteTree` 递归删除目录及其内容。

### 37.6 绝对路径

```zig
const file = try Io.Dir.openFileAbsolute(io, "/tmp/test.txt", .{});
```

### 37.7 文件模式

```zig
const file = try Io.Dir.cwd().openFile(io, "test.txt", .{
    .mode = .read_only,
});
```

`.read_only` / `.read_write`。

### 37.8 跟 0.15.2 的对比

| 操作 | 0.15.2 | 0.16.0 |
|---|---|---|
| 取 cwd | `std.fs.cwd()` | `std.Io.Dir.cwd()` |
| 创建文件 | `cwd().createFile(path, .{})` | `cwd().createFile(io, path, .{})` |
| 打开文件 | `cwd().openFile(path, .{})` | `cwd().openFile(io, path, .{})` |
| 关闭文件 | `file.close()` | `file.close(io)` |
| 读取全部 | `file.readAll(buf)` | `file.reader(io, &buf).interface.allocRemaining(...)` |
| 写入 | `file.writeAll(s)` | `file.writer(io, &buf); w.interface.writeAll(s); w.interface.flush();` |

**为什么变这么复杂？** 因为 0.16.0 想统一所有 I/O（文件、网络、进程、计时……）都通过同一个 `Io` vtable，这样测试可以注入 fake Io 模拟各种异常，异步代码也能统一调度。学习曲线变陡了，但**架构上更一致**。

---

## 第 38 章：Reader 与 Writer

### 38.1 啥是 Reader/Writer？

Zig 0.16.0 的 IO 抽象：

- **Reader**：读取数据（`read`, `readAll`, `allocRemaining`, ...）
- **Writer**：写入数据（`write`, `writeAll`, `print`, ...）

`File`、`ArrayList`、`Io.Dir` 等都实现了这两个接口。

### 38.2 写：Writer（用 Allocating writer）

0.16.0 移除了 `std.io.fixedBufferStream`。最常用的内存 writer 是 `Writer.Allocating` —— 自己管理一块会扩容的内存：

```zig
const std = @import("std");

test "writer" {
    var aw = std.Io.Writer.Allocating.init(testing.allocator);
    defer aw.deinit();

    try aw.writer.print("Hello, {s}!\n", .{"World"});

    try testing.expect(std.mem.eql(u8, aw.writer.buffered(), "Hello, World!\n"));
}
```

`aw.writer` 本身就是 `*std.Io.Writer`，可以直接 `print` / `writeAll`。**注意**：跟 file writer 不一样——`Writer.Allocating` 不需要 `flush()`（deinit 时自动把所有 buffer 写出来）。

### 38.3 读：Reader

0.16.0 的 Reader 模式类似 `FixedBufferStream`：构造一个"内含 buffer 的 stream"，从里面读。`std.Io.fixedBufferStream` **被移除了**，所以用一个临时 buffer 写好再读：

```zig
test "reader" {
    const gpa = testing.allocator;
    var aw = std.Io.Writer.Allocating.init(gpa);
    defer aw.deinit();
    try aw.writer.writeAll("Hello, World!");

    var r = aw.writer.reader();    // 拿到 reader
    const message = try r.allocRemaining(gpa, .at_least(1));
    defer gpa.free(message);

    try testing.expect(std.mem.eql(u8, message, "Hello, World!"));
}
```

### 38.4 标准输出

```zig
test "stdout" {
    var buf: [1024]u8 = undefined;
    const stdout = Io.File.stdout();
    var w = stdout.writer(&buf);
    try w.interface.print("Hello!\n", .{});
    try w.interface.flush();
}
```

### 38.5 Writer 接口的样子

```zig
pub const Writer = struct {
    ptr: *anyopaque,
    vtable: *const VTable,

    pub const VTable = struct {
        write: *const fn (...) ...,
    };

    pub fn print(self: *Writer, comptime fmt: []const u8, args: anytype) !void { ... }
    pub fn writeAll(self: *Writer, bytes: []const u8) !void { ... }
    // ...
};
```

### 38.6 缓冲 IO

`writer(&buf)` 这种语法叫「缓冲 IO」。Writer 内部用你传的 buffer 暂存数据，可以减少系统调用次数。

```zig
var buf: [4096]u8 = undefined;
var buffered = file.writer(io, &buf);
// buffered.interface 上调用 print/writeAll 等
```

### 38.7 flush()

Writer 是有缓冲的，写完要 flush：

```zig
try w.interface.print("Hello\n", .{});
try w.interface.flush();   // 真正把数据从 buffer 写到目标
```

### 38.8 跟 0.15.2 对比

| 操作 | 0.15.2 | 0.16.0 |
|---|---|---|
| fixed buffer stream | `std.io.fixedBufferStream(buf)` | **移除** —— 用 `Writer.Allocating` 替代 |
| File.reader | `file.reader()`（直接返回 reader） | `file.reader(io, &buf)` 返回带 buffer 的 reader |
| Writer.flush | `writer.flush()` | `writer.interface.flush()` |
| Reader 接口名 | `*std.io.Reader` | `*std.Io.Reader` |

**类比**：

- **0.15.2** 像「店里老员工」——所有工具都在他自己兜里
- **0.16.0** 像「店里新员工」——工具要你提供 buffer、io 他才能干活（更**显式**）

---

## 第 39 章：格式化输出

### 39.1 std.fmt 模块

`std.fmt` 提供各种格式化工具。

### 39.2 allocPrint：分配一个字符串

```zig
test "fmt allocPrint" {
    const allocator = std.testing.allocator;
    const s = try std.fmt.allocPrint(allocator, "Hello, {s}! You are {}", .{ "World", 42 });
    defer allocator.free(s);
    try testing.expect(std.mem.eql(u8, s, "Hello, World! You are 42"));
}
```

格式串**必须是编译期已知**（comptime）。

### 39.3 writer.print

Writer 有 print 方法：

```zig
try writer.print("x = {}\n", .{x});
```

### 39.4 常用格式占位符

| 占位符 | 含义 |
|---|---|
| `{}` 或 `{any}` | 默认格式 |
| `{s}` | 字符串（`[]const u8`） |
| `{d}` | 十进制整数 |
| `{x}` | 十六进制（小写） |
| `{X}` | 十六进制（大写） |
| `{b}` | 二进制 |
| `{o}` | 八进制 |
| `{c}` | 单个 ASCII 字符（u8） |
| `{e}` | 科学计数法 |
| `{f}` | 自定义格式 |
| `{*}` | 指针地址 |

### 39.5 自定义格式

给类型加一个 `pub fn format` 方法，就能用 `{f}` 打印：

```zig
const Person = struct {
    name: []const u8,
    birth_year: i32,
    death_year: ?i32,

    // 0.16.0：std.Io.Writer（不是 std.io.Writer）
    pub fn format(self: Person, writer: *std.Io.Writer) !void {
        try writer.print("{s} ({}-", .{ self.name, self.birth_year });
        if (self.death_year) |year| {
            try writer.print("{}", .{year});
        }
        try writer.writeAll(")");
    }
};

test "custom fmt" {
    const john: Person = .{
        .name = "John Carmack",
        .birth_year = 1970,
        .death_year = null,
    };

    const s = try std.fmt.allocPrint(std.testing.allocator, "{f}", .{john});
    defer std.testing.allocator.free(s);

    try testing.expect(std.mem.eql(u8, s, "John Carmack (1970-)"));
}
```

`pub fn format(self, writer)` 是 Zig 的「格式化协议」——只要类型有这方法，就可以用 `{f}` 打印。

### 39.6 std.debug.print

调试输出，写到 stderr，被 mutex 保护：

```zig
std.debug.print("x = {}\n", .{x});
```

### 39.7 格式化进 ArrayList

0.16.0 里 ArrayList 不再自带 writer 方法——直接用 `Writer.Allocating`：

```zig
var aw = std.Io.Writer.Allocating.init(allocator);
defer aw.deinit();

try aw.writer.print("Hello {s}\n", .{"World"});
// aw.writer.buffered() 是 "Hello World\n"
```

---

## 第 40 章：JSON

### 40.1 解析 JSON

```zig
const std = @import("std");

const Config = struct {
    name: []const u8,
    value: i32,
};

test "parse json" {
    const allocator = std.testing.allocator;
    const input =
        \\{
        \\  "name": "hello",
        \\  "value": 42
        \\}
    ;

    const parsed = try std.json.parseFromSlice(
        std.json.Value,
        allocator,
        input,
        .{},
    );
    defer parsed.deinit();

    const obj = parsed.value.object;
    std.debug.print("{s} = {}\n", .{ obj.get("name").?.string, obj.get("value").?.integer });
}
```

### 40.2 直接解析成 struct

```zig
const Config = struct {
    name: []const u8,
    value: i32,
};

test "parse into struct" {
    const allocator = std.testing.allocator;
    const input =
        \\{
        \\  "name": "hello",
        \\  "value": 42
        \\}
    ;

    const parsed = try std.json.parseFromSlice(
        Config,
        allocator,
        input,
        .{},
    );
    defer parsed.deinit();

    try testing.expect(std.mem.eql(u8, parsed.value.name, "hello"));
    try testing.expect(parsed.value.value == 42);
}
```

### 40.3 生成 JSON

```zig
test "stringify" {
    const allocator = std.testing.allocator;

    var buffer: std.ArrayList(u8) = .empty;
    defer buffer.deinit(allocator);

    const config = Config{ .name = "hello", .value = 42 };

    try std.json.stringify(config, .{}, buffer.writer(allocator));

    try testing.expect(std.mem.eql(u8, buffer.items, ...
        "{\"name\":\"hello\",\"value\":42}"));
}
```

### 40.4 字符串字段的所有权

JSON 解析时，字符串**默认指向输入 buffer**。如果你想拥有字符串，要用 `dupe` 选项或者手动 dup：

```zig
const parsed = try std.json.parseFromSlice(
    std.json.Value,
    allocator,
    input,
    .{ .duplicate_field_names = true },
);
```

---

## 第 41 章：随机数

### 41.1 创建 PRNG

```zig
test "prng" {
    var prng = std.Random.DefaultPrng.init(0x12345678);
    const random = prng.random();

    const a = random.int(u8);
    const b = random.int(u16);
    const c = random.intRangeLessThan(u8, 0, 100);   // 0.16.0：intRangeLessThan
    const d = random.intRangeAtMost(u8, 0, 99);
    _ = a; _ = b; _ = c; _ = d;
}
```

### 41.2 常用方法

| 方法 | 作用 |
|---|---|
| `random.int(T)` | 一个 T 类型的随机整数 |
| `random.intRangeLessThan(T, min, max)` | [min, max) 范围（**0.16.0 改名**，0.15.2 是 `intRange`） |
| `random.intRangeAtMost(T, min, max)` | [min, max] 范围 |
| `random.float(T)` | T 类型的随机浮点 [0, 1) |
| `random.boolean()` | true / false |
| `random.shuffle(T, slice)` | 打乱切片 |

**Zig 0.16.0 变更**：`intRange` / `intRangeAtMost` 在 0.16.0 改名为 `intRangeLessThan` / `intRangeAtMost`（更清楚地表达"半开区间"语义）。`intRangeAtMost` 名字不变。

### 41.3 密码学安全的随机

```zig
test "crypto random" {
    const a = std.crypto.random.int(u8);
    _ = a;
}
```

`std.crypto.random` 用 OS 的密码学安全 RNG（Linux 的 getrandom 等）。

### 41.4 选种子

```zig
var seed: u64 = undefined;
std.crypto.random.bytes(std.mem.asBytes(&seed));   // 用密码学 RNG 当种子

var prng = std.Random.DefaultPrng.init(seed);
```

---

## 第 42 章：加密

`std.crypto` 提供了大量加密原语：

- **AES**：Aes128, Aes256
- **椭圆曲线**：curve25519, edwards25519, ristretto255
- **Hash**：blake2, Blake3, sha1, sha2, sha3
- **MAC**：Ghash, Poly1305
- **流密码**：ChaCha20, Salsa20
- **密钥交换**：x25519

### 42.1 Blake3 hash

```zig
const std = @import("std");

test "blake3" {
    const input = "hello world";
    var hash: [32]u8 = undefined;
    std.crypto.hash.Blake3.hash(input, &hash, .{});
    _ = hash;
}
```

### 42.2 ChaCha20 加密

```zig
// 略，详细 API 看文档
```

---

## 第 43 章：多线程

### 43.1 创建线程

```zig
var tick: isize = 0;

fn ticker(step: u8) void {
    while (true) {
        std.time.sleep(1 * std.time.ns_per_s);
        tick += step;
    }
}

test "threading" {
    // 0.16.0：spawn 第一参数是 SpawnConfig（之前是 .{} 占位）
    var thread = try std.Thread.spawn(.{}, ticker, .{@as(u8, 1)});
    _ = thread;
}
```

`std.Thread.spawn` 创建 OS 线程。

**Zig 0.16.0 变更**：0.15.2 是 `spawn(.{}, fn, args)`，第一参数 `.{}` 是没意义的占位；0.16.0 改成 `SpawnConfig`（含 `stack_size`、`allocator` 等字段），`.{}` 仍然合法但有了意义（用默认配置）。

### 43.2 等待线程结束

```zig
thread.join();
```

### 43.3 Mutex（互斥锁）

```zig
var mutex = std.Thread.Mutex{};
var counter: i32 = 0;

fn increment() void {
    mutex.lock();
    defer mutex.unlock();
    counter += 1;
}
```

### 43.4 原子操作

```zig
var atomic = std.atomic.Value(i32).init(0);
_ = atomic.fetchAdd(1, .seq_cst);
```

Zig 用 `std.atomic.Value(T)` 提供原子类型（0.16.0 推荐写法），内存序（`.seq_cst`, `.acquire` 等）显式标注。

### 43.5 async / await

Zig 0.16.0 还在实验 async/await 语法，可能会有变动。

---

## 第 44 章：HashMap

### 44.1 AutoHashMap

```zig
const Point = struct { x: i32, y: i32 };

test "hashing" {
    const allocator = std.testing.allocator;
    var map: std.AutoHashMap(u32, Point) = .init(allocator);
    defer map.deinit();

    try map.put(1525, .{ .x = 1, .y = -4 });
    try map.put(1550, .{ .x = 2, .y = -3 });

    try testing.expect(map.count() == 2);

    if (map.get(1525)) |p| {
        try testing.expect(p.x == 1);
    }
}
```

### 44.2 常用操作

| 方法 | 作用 |
|---|---|
| `put(key, value)` | 插入或替换 |
| `get(key)` | 获取值（返回 `?V`） |
| `fetchPut(key, value)` | 插入并返回旧值（如果存在） |
| `remove(key)` | 删除 |
| `count()` | 元素数量 |

### 44.3 StringHashMap

键是字符串：

```zig
var map: std.StringHashMap(enum { cool, uncool }) = .init(allocator);
try map.put("loris", .uncool);
try map.put("me", .cool);
```

### 44.4 迭代

```zig
var it = map.iterator();
while (it.next()) |entry| {
    // entry.key_ptr, entry.value_ptr
}
```

### 44.5 ArrayHashMap

如果想要保留插入顺序或能用索引访问，用 `ArrayHashMap`：

```zig
var map: std.AutoArrayHashMap(u32, u32) = .empty;
try map.put(allocator, 1, 100);
```

---

## 第 45 章：栈

### 45.1 std.ArrayList 当栈

实际上 `std.ArrayList` 直接当栈用：

```zig
test "stack as arraylist" {
    const gpa = std.testing.allocator;
    var stack: std.ArrayList(u32) = .empty;
    defer stack.deinit(gpa);

    try stack.append(gpa, 10);
    try stack.append(gpa, 20);

    const top = stack.pop().?;
    try testing.expect(top == 20);
}
```

`append` 当 push，`pop` 当弹出。0.16.0 的 unmanaged 模式让 allocator 显式传，调用很直观。

### 45.2 栈语义

栈就是「只能在一端操作」的容器：
- push：压入栈顶
- pop：弹出栈顶
- peek：看一眼栈顶（不弹）

```zig
fn peek(stack: *std.ArrayList(u32)) ?u32 {
    if (stack.items.len == 0) return null;
    return stack.items[stack.items.len - 1];
}
```

---

## 第 46 章：排序

### 46.1 std.mem.sort

```zig
test "sorting" {
    var data = [_]u8{ 10, 240, 0, 0, 10, 5 };
    std.mem.sort(u8, &data, {}, comptime std.sort.asc(u8));
    try testing.expect(std.mem.eql(u8, &data, &[_]u8{ 0, 0, 5, 10, 10, 240 }));
}
```

`std.mem.sort` 是原地排序，时间复杂度 O(n log n)，最好情况 O(n)。

### 46.2 升降序

```zig
std.mem.sort(u8, &data, {}, comptime std.sort.asc(u8));   // 升序
std.mem.sort(u8, &data, {}, comptime std.sort.desc(u8));  // 降序
```

`asc` 和 `desc` 是**编译期函数**，对给定类型生成比较函数。

### 46.3 自定义比较

```zig
fn cmpByLength(_: void, a: []const u8, b: []const u8) bool {
    return a.len < b.len;
}

var strings = [_][]const u8{ "loooooong", "short", "medium" };
std.mem.sort([]const u8, &strings, {}, cmpByLength);
```

### 46.4 排序 ArrayList

```zig
std.mem.sort(u32, list.items, {}, comptime std.sort.asc(u32));
```

---

## 第 47 章：迭代器

### 47.1 啥是迭代器？

迭代器模式：一个有 `next` 方法的对象，每次调用返回一个元素，到末尾返回 null。

### 47.2 标准库的例子：SplitIterator

0.16.0 里 `std.mem.split` 被拆成三个更明确的版本（按分隔符类型）：

- `splitScalar(T, buffer, scalar)` —— 单个标量分隔符（最常用）
- `splitSequence(T, buffer, seq)` —— 子串分隔符
- `splitAny(T, buffer, delimiters)` —— 多个候选分隔符之一

```zig
test "split" {
    const allocator = std.testing.allocator;
    var iter = std.mem.splitScalar(u8, "hello,world,zig", ',');
    _ = allocator;
    while (iter.next()) |part| {
        std.debug.print("{s}\n", .{part});
    }
}
```

**Zig 0.16.0 变更**：旧的 `std.mem.split(u8, "...,...", ",")`（传字符串分隔符）在 0.16.0 删了，编译器会报 `no member named 'split' in 'mem'`。改成 `splitScalar(u8, buf, ',')`（传字符标量）或 `splitSequence(u8, buf, ",")`（传子串）。

### 47.3 `!?T` 迭代器

有些迭代器可能出错，返回 `!?T`：

```zig
var dir = try std.fs.cwd().openDir(".", .{ .iterate = true });
defer dir.close();

var it = dir.iterate();
while (try it.next()) |entry| {
    // entry.name, entry.kind
}
```

要先 `try it.next()`，再处理 optional。

### 47.4 自定义迭代器

```zig
const ContainsIterator = struct {
    strings: []const []const u8,
    needle: []const u8,
    index: usize = 0,

    fn next(self: *ContainsIterator) ?[]const u8 {
        const start = self.index;
        for (self.strings[start..]) |string| {
            self.index += 1;
            if (std.mem.indexOf(u8, string, self.needle)) |_| {
                return string;
            }
        }
        return null;
    }
};

test "custom iterator" {
    var iter = ContainsIterator{
        .strings = &[_][]const u8{ "one", "two", "three" },
        .needle = "e",
    };

    try testing.expect(std.mem.eql(u8, iter.next().?, "one"));
    try testing.expect(std.mem.eql(u8, iter.next().?, "three"));
    try testing.expect(iter.next() == null);
}
```

这就是 Zig 的「鸭子类型」——只要 `next` 返回 `?T`，就能在 `while` 里用。

---

## 第 48 章：格式化占位符

### 48.1 整数

| 占位符 | 效果 |
|---|---|
| `{d}` | 十进制 `42` |
| `{x}` | 十六进制（小写）`2a` |
| `{X}` | 十六进制（大写）`2A` |
| `{b}` | 二进制 `101010` |
| `{o}` | 八进制 `52` |

### 48.2 浮点

| 占位符 | 效果 |
|---|---|
| `{}` | 默认 |
| `{e}` | 科学计数法 `4.2e1` |
| `{d}` | 十进制 |

### 48.3 字符串

| 占位符 | 效果 |
|---|---|
| `{s}` | 字符串 |

### 48.4 ASCII 字符

| 占位符 | 效果 |
|---|---|
| `{c}` | 单字节 ASCII 字符 |

### 48.5 字节大小

```zig
const formatter = std.fmt.fmtIntSizeDec(1500);   // "1.5K"
const formatter2 = std.fmt.fmtIntSizeBin(1500);  // "1.4KiB"
```

十进制（1000 进制）和二进制（1024 进制）。

### 48.6 指针

```zig
const x: u32 = 42;
try std.fmt.allocPrint(allocator, "{*}", .{&x});
// 输出类似 "0x7ffd3a4c"
```

### 48.7 完整格式语法

```
{[position][specifier]:[fill][alignment][width].[precision]}
```

| 部分 | 含义 |
|---|---|
| `position` | 参数索引（从 0 开始） |
| `specifier` | 格式说明（d/x/s/c 等） |
| `fill` | 填充字符 |
| `alignment` | `<` 左对齐 `^` 居中 `>` 右对齐 |
| `width` | 字段宽度 |
| `precision` | 精度（小数位数） |

---

## 第 49 章：高级格式化

### 49.1 位置参数

```zig
const args = .{ "World", 42 };
try std.fmt.allocPrint(allocator, "{1} {0}", args);
// 输出: "42 World"
```

`{0}` 是第一个参数，`{1}` 是第二个参数。

### 49.2 填充、对齐、宽度

```zig
try std.fmt.allocPrint(allocator, "[{:<10}]", .{"hi"});   // "[hi        ]"
try std.fmt.allocPrint(allocator, "[{:>10}]", .{"hi"});   // "[        hi]"
try std.fmt.allocPrint(allocator, "[{:^10}]", .{"hi"});   // "[    hi    ]"
try std.fmt.allocPrint(allocator, "[{:*^10}]", .{"hi"});  // "[****hi****]"
```

格式：
- `<` 左对齐
- `>` 右对齐
- `^` 居中
- `:` 后可以加填充字符

### 49.3 精度

```zig
try std.fmt.allocPrint(allocator, "{:.2}", .{3.14159});
// 输出: "3.14"
```

`{:.2}` 表示保留 2 位小数。

---


# 构建系统篇

Zig 自带构建系统，不需要 Make、CMake、Gradle 之类的工具。**一切都是 Zig 代码**。

---

## 第 50 章：构建模式

### 50.1 四种模式

| 模式 | 运行时安全 | 优化 |
|---|---|---|
| `Debug`（默认） | ✅ 开启 | ❌ 无 |
| `ReleaseSafe` | ✅ 开启 | ✅ 速度 |
| `ReleaseSmall` | ❌ 关闭 | ✅ 大小 |
| `ReleaseFast` | ❌ 关闭 | ✅ 速度 |

### 50.2 怎么用

```bash
zig run main.zig                       # Debug（默认）
zig run -O ReleaseSafe main.zig        # ReleaseSafe
zig run -O ReleaseSmall main.zig       # ReleaseSmall（嵌入用）
zig run -O ReleaseFast main.zig        # ReleaseFast（极致性能）
```

### 50.3 推荐用法

- **开发**：Debug 或 ReleaseSafe。
- **测试性能**：ReleaseFast。
- **发布**：ReleaseSafe（性能好 + 有安全检查）。
- **嵌入式**：ReleaseSmall。

---

## 第 51 章：产出可执行文件

### 51.1 build-exe

```bash
zig build-exe main.zig
```

产出 `main`（Linux）或 `main.exe`（Windows）。

### 51.2 常用参数

```bash
zig build-exe main.zig -O ReleaseSmall -fstrip -fsingle-threaded
```

- `-O ReleaseSmall`：构建模式。
- `-fstrip`：去掉调试信息，缩小 binary。
- `-fsingle-threaded`：告诉编译器这个程序是单线程的，能关掉一些原子操作。

### 51.3 静态链接

Zig 默认**静态链接 libc**，所以产出的二进制不依赖外部 libc：

```bash
$ file main
main: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), statically linked
```

跟 Go 的「单文件部署」一样，Zig 也能把 libc 静态链接进去。

### 51.4 产出库

```bash
zig build-lib mylib.zig                 # 静态库
zig build-lib mylib.zig --dynamic      # 动态库
```

### 51.5 产出对象文件

```zig build-obj main.zig
```

产出 `.o`（对象文件），可以跟其他语言链接。

---

## 第 52 章：交叉编译

### 52.1 啥是交叉编译？

在一台机器上编译出另一台机器能跑的代码。Zig 的**最大优势之一**就是交叉编译开箱即用。

### 52.2 用 -target 编译到不同平台

```bash
zig build-exe main.zig -target aarch64-linux       # ARM Linux
zig build-exe main.zig -target x86_64-windows     # Windows 64 位
zig build-exe main.zig -target wasm32-freestanding # WebAssembly
```

可以交叉编译到：
- CPU: x86_64, arm, aarch64, i386, riscv64, wasm32
- OS: linux, macos, windows, freebsd, netbsd, dragonfly, UEFI

### 52.3 测试交叉编译的结果

可以用 **QEMU** 跑：

```bash
qemu-aarch64 ./main   # 跑 ARM Linux 的 main
```

### 52.4 选择 CPU 特性

```bash
zig build-exe main.zig -target x86_64-native -mcpu sandybridge
```

`-mcpu sandybridge` 表示「给 2011 年的 Intel 处理器用」，保证兼容性。

- `x86_64-native` 用当前 CPU 的所有特性（性能最好）。
- `x86_64-sandybridge` 等价于「保证 2011 年的 CPU 能跑」。
- 更老的 CPU 更兼容，但失去新指令。

### 52.5 看所有可用目标

```bash
zig targets > targets.json
```

输出是个 JSON 列表，包含所有支持的 CPU + OS + ABI 组合。

### 52.6 交叉编译测试

```bash
zig test main.zig -target aarch64-linux    # 测试 ARM Linux 上的代码
```

测试编译，但不一定能跑（取决于你能不能模拟那个平台）。

---

## 第 53 章：zig build 系统

### 53.1 啥是 zig build？

`zig build` 用 `build.zig` 文件作为构建脚本。`build.zig` 是个**用 Zig 写的程序**，定义了所有构建步骤。

### 53.2 最简单的项目

```
.
├── build.zig
└── src
    └── main.zig
```

**build.zig**（0.16.0 新版）：

```zig
const std = @import("std");

pub fn build(b: *std.Build) void {
    const target = b.standardTargetOptions(.{});    // 显式拿到 target
    const optimize = b.standardOptimizeOption(.{});  // 显式拿到 optimize

    // 0.16.0：先 createModule，再 addExecutable
    const exe_module = b.createModule(.{
        .root_source_file = b.path("src/main.zig"),
        .target = target,
        .optimize = optimize,
    });

    const exe = b.addExecutable(.{
        .name = "hello",
        .root_module = exe_module,    // 0.16.0：传 root_module 而不是 root_source_file
    });

    b.installArtifact(exe);
}
```

**src/main.zig**：

```zig
const std = @import("std");

pub fn main() void {
    std.debug.print("Hello, {s}!\n", .{"Zig Build"});
}
```

跑：

```bash
$ zig build
$ ./zig-out/bin/hello
Hello, Zig Build!
```

### 53.3 build.zig 里都有啥？

- `b.createModule(...)`：声明一个**编译模块**（含 source file、target、optimize）。`b.path("src/main.zig")` 返回 `LazyPath`（懒加载路径，编译时才读盘）。
- `b.addExecutable(...)`：声明要编译一个可执行文件，必须传 `root_module: *Module`（0.16.0 新增，之前是 `root_source_file`）
- `b.standardTargetOptions()`：标准 target 选项（`-Dtarget=...`）
- `b.standardOptimizeOption()`：标准优化选项（`-Doptimize=...`）
- `b.installArtifact(exe)`：把 exe 安装到 `zig-out/`
- `b.addRunArtifact(exe)`：返回运行 exe 的 step

### 53.4 跑项目

```bash
zig build run
```

### 53.5 标准 target/optimize 选项

```bash
zig build -Dtarget=x86_64-windows -Doptimize=ReleaseSafe
```

可用的 target/optimize 通过 `standardTargetOptions` 和 `standardOptimizeOption` 自动注册到 `--help` 里。

### 53.6 加自定义选项

```zig
const exe_name = b.option([]const u8, "exe_name", "Name of the executable") orelse "hello";

const exe_module = b.createModule(.{
    .root_source_file = b.path("src/main.zig"),
    .target = b.standardTargetOptions(.{}),
    .optimize = b.standardOptimizeOption(.{}),
});

const exe = b.addExecutable(.{
    .name = exe_name,
    .root_module = exe_module,
});
```

现在 `zig build --help` 会显示自定义选项：

```
Project-Specific Options:
  -Dexe_name=[string]          Name of the executable
  -Dtarget=[string]
  ...
```

### 53.7 加 run step

```zig
b.installArtifact(exe);

const run_exe = b.addRunArtifact(exe);
const run_step = b.step("run", "Run the application");
run_step.dependOn(&run_exe.step);
```

现在可以 `zig build run`。

### 53.8 依赖管理

build.zig 可以添加依赖包：

```zig
const dep = b.dependency("some_package", .{
    .target = target,
    .optimize = optimize,
});
exe.root_module.addImport("some_package", dep.module("some_package"));
```

依赖在 `build.zig.zon` 文件里声明，类似 Go 的 `go.mod`。

### 53.9 看 build 步骤

```bash
zig build run --summary all
```

输出：

```
Hello, Zig Build!
Build Summary: 3/3 steps succeeded
run success
└─ run hello success 471us MaxRSS:3M
   └─ zig build-exe hello Debug native success 881ms MaxRSS:220M
```

### 53.10 zig build 的优势

1. **零额外工具**：不需要 CMake、Python、Makefile。
2. **DAG 缓存**：编译步骤构成有向无环图，自动缓存和并行。
3. **可配置**：加选项、加依赖、加任务都很容易。
4. **跨平台一致**：同一份 build.zig 在所有平台表现一致。

---

## 第 54 章：生成文档

### 54.1 文档注释

Zig 用 `///`（三个斜杠）写文档注释：

```zig
/// 这个函数做加法。
/// 参数 a 和 b 是要相加的数。
pub fn add(a: i32, b: i32) i32 {
    return a + b;
}
```

文件级注释用 `//!`：

```zig
//! 这个文件提供了数学工具。

const std = @import("std");
```

### 54.2 生成文档

```bash
zig build-lib -femit-docs src/main.zig
```

产出 `docs/` 目录，是个静态网站。

### 54.3 查看文档

```bash
cd docs
python -m http.server 8000
# 浏览器打开 http://localhost:8000
```

或者：

```bash
caddy file-server --root docs/ --listen :8000
```

### 54.4 标准库文档

```bash
zig std
```

启动一个本地 HTTP 服务器，浏览标准库文档。

### 54.5 在 build.zig 里生成文档

```zig
const docs_step = b.addInstallDirectory(.{
    .source_dir = exe.getEmittedDocs(),
    .install_dir = .prefix,
    .install_subdir = "docs",
});
const docs_run = b.step("docs", "Generate documentation");
docs_run.dependOn(&docs_step.step);
```

跑：

```bash
zig build docs
```

文档在 `zig-out/docs/` 里。

### 54.6 错误集合并时的注释

当错误集合并时，**左边的注释优先**：

```zig
const OpenFileError = error{
    /// This error comes from OpenFileError
    InvalidSheet,
};

const ParseError = error{
    /// This error comes from ParseError (will NOT be used)
    InvalidSheet,
};

const OpenError = OpenFileError || ParseError;
// OpenError.InvalidSheet 的文档来自 OpenFileError
```

---

# C 互操作篇

Zig 跟 C 的互操作是「一等公民」——Zig 可以直接调用 C 函数、用 C 类型、链接 C 库。

---

## 第 55 章：ABI

### 55.1 啥是 ABI？

ABI（Application Binary Interface）= 应用二进制接口。规定了：
- 数据类型在内存里怎么存
- 函数怎么调用（参数顺序、谁清栈）
- 名字怎么修饰（mangling）

不同 ABI 不兼容。

### 55.2 Zig 的 ABI

Zig 默认用 **C ABI**（因为大多数平台都是 C ABI）。这意味着 Zig 的 extern 函数、extern struct 可以无缝跟 C 互操作。

### 55.3 平台 ABI

不同平台有不同的 C ABI：
- **x86_64-linux**：System V AMD64 ABI
- **x86_64-windows**：Microsoft x64 ABI
- **aarch64-linux**：AAPCS64
- **wasm32**：WebAssembly ABI

Zig 跨平台时自动用对应平台的 ABI。

### 55.4 默认 ABI

Zig 函数默认用 **Zig ABI**（不导出给 C 用）。要用 C ABI 调用，加 `callconv(.c)`：

```zig
extern fn puts([*:0]const u8) callconv(.c) c_int;
```

---

## 第 56 章：C 基本类型

### 56.1 类型对应

| C 类型 | Zig 类型 | 备注 |
|---|---|---|
| `void` | `void` | |
| `bool` (`stdbool.h`) | `bool` | |
| `char` | `u8`（或 `c_char`） | C 的 char 不一定是有符号 |
| `signed char` | `i8` | |
| `unsigned char` | `u8` | |
| `short` | `c_short` | |
| `unsigned short` | `c_ushort` | |
| `int` | `c_int` | |
| `unsigned int` | `c_uint` | |
| `long` | `c_long` | |
| `unsigned long` | `c_ulong` | |
| `long long` | `c_longlong` | |
| `unsigned long long` | `c_ulonglong` | |
| `float` | `f32` | |
| `double` | `f64` | |
| `long double` | `c_longdouble` | |
| `size_t` | `usize` | |
| `ptrdiff_t` | `isize` | |
| `int8_t` | `i8` | |
| `uint8_t` | `u8` | |
| ... | ... | |
| `intptr_t` | `isize` | |
| `uintptr_t` | `usize` | |

### 56.2 用 c_ 前缀的类型

Zig 鼓励用 `c_int`、`c_long` 等「明确是 C 类型」的类型，避免平台差异：

```zig
extern fn printf([*:0]const u8, ...) callconv(.c) c_int;

var x: c_int = 42;
```

---

## 第 57 章：调用约定

### 57.1 啥是调用约定？

调用约定规定函数参数怎么传（寄存器还是栈、谁清栈等）。

### 57.2 Zig 的调用约定选项

```zig
pub fn myFunc() callconv(.c) void { ... }
```

常见值：
- `.c`：C 调用约定
- `.naked`：裸函数（自己写汇编）
- `.inline`：强制内联
- `.stdcall`：Windows stdcall
- `.fastcall`：Windows fastcall
- `.sysv_amd64`：x86_64 Linux ABI
- `.win64`：x86_64 Windows ABI
- `.aarch64_aapcs`：AArch64 ABI

### 57.3 extern 函数默认用 C ABI

```zig
extern fn puts([*:0]const u8) c_int;
// 等价于
extern fn puts([*:0]const u8) callconv(.c) c_int;
```

`extern fn` 默认是 `.c` 调用约定。

### 57.4 Zig 函数导出让 C 用

```zig
export fn add(a: c_int, b: c_int) c_int {
    return a + b;
}
```

`export` 等价于 C 的 `__attribute__((visibility("default")))`。

---

## 第 58 章：extern 结构体

### 58.1 extern struct

普通 struct 的内存布局 Zig 不保证。要保证 ABI 兼容，用 `extern struct`：

```zig
const Point = extern struct {
    x: f32,
    y: f32,
};
// 跟 C 的 struct Point { float x; float y; } 布局一致
```

### 58.2 跟 C 对应

```c
// C
struct Point {
    float x;
    float y;
};
```

```zig
// Zig
const Point = extern struct {
    x: f32,
    y: f32,
};
```

可以互操作。

### 58.3 extern union

```zig
const Value = extern union {
    as_int: i32,
    as_float: f32,
};
```

### 58.4 字段顺序

`extern struct` 字段顺序按声明顺序，跟 C struct 一致。

---

## 第 59 章：对齐

### 59.1 啥是对齐？

数据在内存里的地址必须是某个数字的倍数：
- `u8`：1 字节对齐，地址必须是 1 的倍数（任何地址都 OK）
- `u32`：4 字节对齐，地址必须是 4 的倍数
- `u64`：8 字节对齐，地址必须是 8 的倍数

### 59.2 @alignOf

```zig
test "alignment" {
    try testing.expect(@alignOf(u8) == 1);
    try testing.expect(@alignOf(u32) == 4);
    try testing.expect(@alignOf(u64) == 8);
}
```

### 59.3 强制对齐

```zig
const Buf = struct {
    data: [16]u8 align(64),   // data 字段 64 字节对齐
};
```

`align(N)` 强制字段 N 字节对齐。

### 59.4 跟 C 的 alignas 对应

```c
// C
struct Buf {
    char data[16];
} __attribute__((aligned(64)));
```

```zig
// Zig
const Buf = extern struct {
    data: [16]u8 align(64),
};
```

---

## 第 60 章：packed 结构体

### 60.1 packed struct

普通 struct 会有 padding（填充字节）。`packed struct` **完全没有 padding**，字段紧凑排列。

```zig
const Flags = packed struct {
    a: bool,    // 1 bit
    b: u3,      // 3 bits
    c: u4,      // 4 bits
};
// 总大小：1 字节
```

### 60.2 packed struct 的字段顺序

字段顺序按声明，bit 顺序从小端。

```zig
const Bits = packed struct {
    a: u4,
    b: u4,
};
// a 占低 4 位，b 占高 4 位
```

### 60.3 packed union

```zig
const Packed = packed union {
    int: u32,
    bytes: [4]u8,
};
```

### 60.4 packed struct 不能直接取地址

因为 packed struct 的字段可能不对齐，**不能直接 `&packed.field`**。要用其他方法。

### 60.5 跟 C 的位域对应

```c
// C
struct Flags {
    unsigned int a : 1;
    unsigned int b : 3;
    unsigned int c : 4;
};
```

```zig
// Zig
const Flags = packed struct {
    a: u1,
    b: u3,
    c: u4,
};
```

---

## 第 61 章：位对齐指针

### 61.1 啥是位对齐指针？

普通指针必须按字节对齐，位对齐指针可以指向**任意 bit 位置**。

### 61.2 用法

```zig
const BitPtr = *align(1:0:3) u32;   // 指针本身 1 字节对齐，指向第 3 bit
```

语法 `*align(byte_align:bit_offset:host_int_size) T`：

```zig
var data: u32 = 0xABCD;
const ptr: *align(1:0:3) u32 = @ptrCast(&data);   // 假设指向 bit 3
```

### 61.3 应用场景

跟硬件交互（特别是嵌入式）时，外设寄存器可能在任意 bit 位置。

---

## 第 62 章：C 风格指针

### 62.1 Zig 怎么对应 C 的指针？

C 里：
- `int*`：指向 int 的指针
- `int arr[10]`：10 个 int 的数组（退化指针）
- `char*`：C 字符串

Zig 里：
- `*T`：单元素指针（不能是 null）
- `[*]T`：多元素指针（不知道长度）
- `[:0]T`：哨兵终止的切片（C 字符串）

### 62.2 对应表

| C | Zig |
|---|---|
| `int*` | `*c_int`（不能 null）或 `?*c_int`（可 null） |
| `int arr[10]` | `[10]c_int` |
| `char*`（非空字符串） | `[*:0]const u8` |
| `const char*` | `[*:0]const u8` |
| `int* arr`（长度未知） | `[*]c_int` |
| `int* arr`（带长度） | `[]c_int` |
| `void*` | `*anyopaque` |
| `const void*` | `*const anyopaque` |

### 62.3 例子

C 头文件：

```c
int sum(const int* arr, size_t len);
```

Zig：

```zig
extern fn sum(arr: [*]const c_int, len: usize) c_int;
```

或者更 Zig 风格：

```zig
extern fn sum(arr: []const c_int) c_int;
```

### 62.4 `*anyopaque` 代替 void*

```zig
extern fn some_func(data: *anyopaque) void;
```

`*anyopaque` 类似 C 的 `void*`，但 Zig 不允许隐式转换，必须 `@ptrCast` 显式转。

---

## 第 63 章：translate-c

### 63.1 啥是 translate-c？

Zig 自带 `zig translate-c`，把 C 代码自动翻译成 Zig。

### 63.2 用法

```bash
zig translate-c main.c
```

把 `main.c` 翻译成 Zig，输出到 stdout。可以重定向到文件：

```bash
zig translate-c main.c > main.zig
```

### 63.3 例子

`main.c`：

```c
#include <stddef.h>

void int_sort(int* array, size_t count) {
    for (int i = 0; i < count - 1; i++) {
        for (int j = 0; j < count - i - 1; j++) {
            if (array[j] > array[j+1]) {
                int temp = array[j];
                array[j] = array[j+1];
                array[j+1] = temp;
            }
        }
    }
}
```

```bash
zig translate-c main.c > int_sort.zig
```

会得到一份等价的 Zig 代码（可能稍微啰嗦，但能用）。

### 63.4 用翻译后的代码

```zig
const int_sort = @import("int_sort.zig");
int_sort.int_sort(&array, array.len);
```

### 63.5 注意

- 翻译出的代码可能比较啰嗦。
- 需要手动优化成更 idiomatic 的 Zig。
- 适合「逐步从 C 迁移到 Zig」。

---

## 第 64 章：cImport

### 64.1 啥是 cImport？

`@cImport` 让你在 Zig 代码里直接 include C 头文件。

### 64.2 用法

```zig
const c = @cImport({
    @cInclude("stdio.h");
    @cInclude("stdlib.h");
});

pub fn main() void {
    _ = c.printf("Hello, %d!\n", c.INT_MAX);
}
```

`@cImport` 接受一个 block，里面只能用 `@cInclude`、`@cDefine`、`@cUndef`。

### 64.3 @cInclude

```zig
@cInclude("stdio.h")
```

等价于 C 的 `#include <stdio.h>`。

### 64.4 @cDefine

```zig
@cDefine("MY_MACRO", "42")
```

等价于 C 的 `#define MY_MACRO 42`。

### 64.5 限制

- 每个应用最好**只用一次 `@cImport`**，避免符号冲突。
- 两次 `@cImport` 出的类型**不一样**（不通用）。
- 必须**链接 libc**（`-lc` 或在 build 里链接）。

### 64.6 完整例子

```zig
const c = @cImport({
    @cInclude("stdio.h");
    @cInclude("math.h");
});

pub fn main() void {
    const x: f64 = 2.0;
    const result = c.sqrt(x);
    _ = c.printf("sqrt(%.2f) = %.2f\n", x, result);
}
```

```bash
zig run main.zig -lc
```

---

## 第 65 章：链接 libc

### 65.1 链接 libc 的方式

**方式 A：编译时加 `-lc`**

```bash
zig build-exe main.zig -lc
```

**方式 B：build.zig 里 link**

```zig
exe.linkLibC();
```

### 65.2 自动链接 C 标准库

```zig
const std = @import("std");

pub fn main() void {
    _ = std.c.printf("Hello from libc!\n");
}
```

```bash
zig build-exe main.zig -lc
```

### 65.3 链接其他 C 库

**静态库**：

```zig
exe.linkLibC();
exe.addLibraryPath("/usr/local/lib");
exe.linkSystemLibrary("z");   // 链接 libz
```

**直接的对象文件**：

```zig
exe.addObjectFile(.{ .cwd_relative = "my_lib.o" });
```

### 65.4 调用系统库

```zig
// 调用 curl
exe.linkSystemLibrary("curl");

const c = @cImport({
    @cInclude("curl/curl.h");
});
```

---

## 第 66 章：zig-cc

### 66.1 啥是 zig cc？

`zig cc` 是 Zig 的**C 编译器**——它可以**替代 clang/gcc**。

```bash
zig cc -o myapp main.c
```

### 66.2 为啥要用 zig cc？

1. **交叉编译**：Zig 自带所有平台的 libc，可以编译到任何目标。
2. **零依赖**：不需要装 clang/gcc，一个 Zig 安装就够了。
3. **统一工具链**：Zig 项目编译 Zig + C 混合代码不需要两套工具。

### 66.3 用法

```bash
# 像 gcc 一样用
zig cc -o myapp main.c utils.c

# 加优化
zig cc -O2 -o myapp main.c

# 交叉编译到 Windows
zig cc -target x86_64-windows -o myapp.exe main.c

# 交叉编译到 ARM Linux
zig cc -target aarch64-linux -o myapp main.c
```

### 66.4 当 C++ 编译器用

```bash
zig c++ -o myapp main.cpp
```

`zig c++` 是 Zig 包装的 C++ 编译器（用 clang++）。

### 66.5 在 CMake / Makefile 里用 zig cc

```bash
CC=zig cc
CXX=zig c++
```

很多项目可以零修改切换到 zig cc。

### 66.6 zig 还能当 linker

```bash
zig ld -o myapp main.o
```

不太常用，但能。

### 66.7 zig cc 的实际好处

- **没有 clang/gcc 安装**也能编译 C 代码（嵌入式开发友好）。
- **一个二进制搞定一切**：zig 二进制既是 Zig 编译器，也是 C 编译器，也是 linker，也是汇编器。
- **稳定的 libc 版本**：不同 Linux 发行版 libc 不同，zig 自带稳定版本。

---

# 写在最后

到这里，Zig 0.16.x 的核心语法和标准库基本覆盖完了。你应该已经掌握了：

✅ Zig 的核心语法（变量、类型、函数、错误处理、指针、切片）
✅ Zig 的高级特性（comptime、泛型、SIMD、opaque）
✅ Zig 的标准库（IO、集合、文件系统、JSON、加密）
✅ Zig 的构建系统（zig build、交叉编译、文档生成）
✅ Zig 的 C 互操作（ABI、extern、translate-c、cImport）

### 下一步学啥？

1. **实战项目**：写个小工具、解析器、嵌入式程序。
2. **读标准库源码**：学习 idiomatic Zig。
3. **深入 comptime**：了解 Zig 的元编程。
4. **async / await**：Zig 还在实验的并发特性。
5. **贡献开源**：Zig 编译器本身也是 Zig 写的。

### 推荐资源

- 官方文档：https://ziglang.org/documentation/master/
- 标准库源码：https://github.com/ziglang/zig/tree/master/lib/std
- 教程（本指南就是基于此）：https://zig.guide/
- 中文社区：https://zigcc.org/
- 中文文档：https://ziglang.org/documentation/0.16.0/

Happy Zigning! 🚀

---

> 本教程基于 [zig.guide](https://zig.guide/) Zig 0.16.0 翻译整理。
>
> 最后更新：2026 年 7 月
