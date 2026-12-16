# 四年级小学生 Python 趣味学习计划

**（C++ 基础迁移 · 详细讲义版）**

> 适用对象：四年级，已掌握 C++ 常用语法（变量、输入输出、if、循环、数组、函数）
> 核心思路：用 C++ 知识打底，只学 Python 不一样的地方；每课配小游戏，边玩边练
> 总课时：12 课，每课 40 分钟（约 25 分钟学 + 15 分钟练）
> 学习频率：每周 3 课，约 1 个月完成 Python 基础
> 推荐工具：IDLE（Python 自带）或 Replit 网页版（免安装）

---

## 开课前准备（家长 5 分钟搞定）

1. 安装 Python 3（安装时勾选 Add Python to PATH），在开始菜单找到 **IDLE**。
2. 打开 IDLE 后，点 `File → New File` 新建文件，写好代码后按 `F5` 运行，第一次运行会提示保存，文件名用英文，例如 `game1.py`。
3. 带 `>>>` 的窗口是交互模式，可以一行一行“试语法”；写完整程序请用新建的文件窗口。
4. 本讲义约定：
   - ★ 基础题、★★ 进阶题、★★★ 挑战题；
   - “→” 表示程序的输出结果；
   - 代码里 `#` 后面是注释，不影响运行。

## 课程地图

| 阶段 | 课次 | 主题 | 对应 C++ 知识 | 新学 Python 语法 | 小游戏 |
| --- | --- | --- | --- | --- | --- |
| 一、入门迁移 | 第1课 | 输入输出与变量 | cin / cout、变量定义 | `print` `input`、变量、f-string | 名字打招呼机器人 |
|  | 第2课 | 数字运算与类型转换 | 算术运算符、强制类型转换 | `/` `//` `%` `**`、`int()` `str()` | 猜数字计算器 |
|  | 第3课 | 布尔值与 if 分支 | if / else if / else、`&&` `\|\|` `!` | `if` `elif` `else`、`and` `or` `not` | 成绩等级机器人 |
| 二、循环 | 第4课 | while 循环 | while、break | `while`、`break`、`continue` | 倒计时火箭发射 |
|  | 第5课 | for 循环与 range | for 循环 | `for ... in range()` | 星星塔 |
|  | 第6课 | 循环进阶 | 嵌套循环、标记变量 | 嵌套循环、累加计数模式 | 幸运数字、九九乘法表 |
| 三、列表 | 第7课 | 列表基础 | 一维数组 | `[]`、下标、`append` `pop` | 我的宝藏清单 |
|  | 第8课 | 列表进阶 | 遍历、排序、查找 | `in`、`sort`、切片 | 猜宝藏、成绩排行榜 |
|  | 第9课 | 列表综合与 random | rand() 随机数 | `import random`、`choice` `shuffle` | 班级抽奖机 |
| 四、函数 | 第10课 | 自定义函数 | 函数定义与调用、返回值 | `def`、`return`、默认参数 | 函数版计算器 |
| 五、综合实战 | 第11课 | 石头剪刀布 | — | 综合运用 | 石头剪刀布 |
|  | 第12课 | 数字猜谜 | — | 综合运用 | 数字猜谜（结业） |

## 学习规则（给家长和孩子）

1. **先想 C++，再看 Python**：每课先看“C++ 对照”，相同的逻辑直接跳过，只记不一样的地方。
2. **先写中文思路，再写代码**：延续 C++ 的习惯，先写 3～5 行中文步骤，再翻译成 Python。
3. **报错不可怕**：Python 的红色报错会告诉你是第几行、什么错误，学会读报错是重要能力。
4. **多敲少背**：语法不用背，同一段代码至少亲手敲 2 遍，可以改一改再运行。
5. **由浅入深**：每课先把 ★ 题做完，再挑 ★★ 或 ★★★，做不出来先看“易错点”。
6. **一次 40 分钟**：时间到了就停，保持兴趣比一次学很多更重要。

---

# 第 1 阶段 入门迁移（第 1～3 课）

本阶段目标：熟悉 Python 的“长相”——不用分号、不用大括号、不用写类型，学会输入输出和分支。

## 第 1 课 输入、输出与变量

### 本课目标

- 会写 `print()` 输出、`input()` 输入；
- 知道 Python 变量不用写类型，会起变量名；
- 会用 `+` 拼接字符串，会用 f-string 把变量嵌进文字里。

### C++ 对照

| 功能 | C++ 写法 | Python 写法 |
| --- | --- | --- |
| 输出 | `cout << "你好" << name;` | `print("你好", name)` |
| 输入 | `cin >> name;`（需要先声明变量） | `name = input()` |
| 变量 | `int a = 10;` | `a = 10` |
| 字符串 | `string s = "hi";` | `s = "hi"` |
| 结束语句 | 每句后面要写 `;` | **不写分号** |

### 语法详解

**1. print() 输出**

```python
print("你好")                 # 输出：你好
print("你好", "小明")          # 输出：你好 小明（逗号会变成空格）
print("A", "B", sep="-")      # 输出：A-B（sep 决定中间用什么分隔）
print("正在进行", end="")      # 输出后不换行（默认 end 是换行）
print("...完成")              # 接在上一行后面：正在进行...完成
print("你好" * 3)             # 输出：你好你好你好（字符串可以乘）
```

转义字符：`\n` 表示换行，`\t` 表示一个制表位（对齐用）。

```python
print("第一行\n第二行")
print("A\tB")
```

**2. input() 输入**

```python
name = input("请输入你的名字：")
print("你好，" + name + "！")
```

要点：`input()` 括号里的文字会显示在屏幕上当提示；**它拿回来的永远是字符串**，哪怕你输入的是 `9`，拿到的也是文字 `"9"`。要当数字用，必须转换（第 2 课详细学）。

**3. 变量**

```python
a = 10            # 整数 int
price = 3.5       # 小数 float
name = "小明"      # 字符串 str
ok = True         # 布尔值 bool（第 3 课学）
print(type(a))    # → <class 'int'>，type() 可以查看类型
```

- **不用写类型**：`int a = 10;` 在 Python 里就是 `a = 10`，Python 自己认。
- **命名规则**：只能用字母、数字、下划线；不能数字开头；区分大小写；不能用关键字；不要用 `list`、`sum`、`input`、`print` 这些自带名字当变量名。
- **一次给多个变量赋值**：

```python
x, y = 3, 5
x, y = y, x       # 交换两个变量，不用临时变量
print(x, y)       # → 5 3
```

**4. 字符串拼接与 f-string**

```python
name = "小明"
age = 9
print(name + "今年" + str(age) + "岁")   # 老办法：数字要先 str() 变成字符串
print(f"{name}今年{age}岁")              # 新办法：f-string，最推荐
```

f-string 的写法：引号前面加一个字母 `f`，变量用 `{}` 括起来，`{}` 里还能直接算：`f"明年{age + 1}岁"`。

### 示例：把 C++ 程序翻译成 Python

C++ 版本：

```cpp
#include <iostream>
using namespace std;

int main() {
    string name;
    cout << "请输入你的名字：";
    cin >> name;
    cout << "你好，" << name << "！" << endl;
    return 0;
}
```

Python 版本：

```python
name = input("请输入你的名字：")
print("你好，" + name + "！")
```

对比一下：没有了 `#include`、`using namespace`、`int main()`、分号、`return 0`，程序短了一大半。

### 易错点

1. **`input()` 拿到的是字符串**：`age = input()` 后写 `age + 3` 会报 `TypeError`，要写 `age = int(input())`。
2. **数字和文字不能直接加**：`"我" + 9` 会报错，要写 `"我" + str(9)` 或 `f"我{9}"`。
3. **标点必须是英文半角**：`print（"你好"）` 里的中文括号会报 `SyntaxError`。
4. **大小写敏感**：`Name` 和 `name` 是两个不同的变量；`Print`、`Input` 也不认识。
5. **不要在程序最外层乱缩进**：顶格写的代码前面多了空格会报 `IndentationError`。
6. **`=` 是赋值不是相等**：`a = 5` 是把 5 放进 a；判断相等是 `==`（第 3 课学）。

### 🎮 闯关练习

**★ 第 1 关：读程序说结果**

```python
print("Hello", "Python", sep="~")
print(3 * 2)
print("哈" * 2)
```
说出输出是什么，再上机验证。

**★ 第 2 关：自我介绍 v1**
输入名字和班级，输出：`我是三年级二班的XXX`（把班级和名字拼起来）。

**★★ 第 3 关：年龄计算器**
输入名字和年龄，输出：`XXX今年X岁，再过3年你X岁`。

**★★ 第 4 关：宠物名片**
输入宠物名字、品种和年龄，输出三行介绍，例如：
```
宠物名：豆豆
品种：柯基
年龄：2 岁
```

**★★★ 第 5 关：升级版名片**
用一行 f-string 输出：`大家好，我是XX，今年X岁，我喜欢XX。`（提示：输入姓名、年龄、爱好三个变量，一行输出）。

---

## 第 2 课 数字运算、类型转换与注释

### 本课目标

- 掌握 `/`、`//`、`%`、`**` 和 C++ 的不同；
- 会做类型转换：`int()`、`float()`、`str()`；
- 会用 `#` 写注释，会用 `+=` 简写。

### C++ 对照

| 功能 | C++ | Python |
| --- | --- | --- |
| 整数相除 | `7 / 2` 得 `3` | `7 / 2` 得 `3.5`（`/` 永远是小数除法） |
| 整除 | `7 / 2`（两个都是 int 时） | `7 // 2` 得 `3` |
| 取余 | `7 % 2` 得 `1` | `7 % 2` 得 `1` |
| 乘方 | `pow(2, 3)` | `2 ** 3` 得 `8` |
| 自增 | `i++;` | 没有这种写法！写 `i += 1` |
| 类型转换 | `(int)3.9` | `int(3.9)` |
| 注释 | `// 单行`、`/* 多行 */` | `# 单行`、`""" 多行 """` |

### 语法详解

**1. 算术运算符**

```python
print(7 + 2)      # 9
print(7 - 2)      # 5
print(7 * 2)      # 14
print(7 / 2)      # 3.5   ← 注意，不是 3
print(7 // 2)     # 3     整除（取整数部分）
print(7 % 2)      # 1     取余数
print(2 ** 10)    # 1024  乘方
```

易混的三个：

- `4 / 2` 的结果是 `2.0`（小数），不是 `2`；
- `//` 是“向下取整”，正数和 C++ 整数除法一样，比如 `17 // 5 = 3`；负数时结果不同（`-7 // 2 = -4`），记住有这回事即可；
- `%` 在判断奇偶时最常用：`n % 2 == 0` 就是偶数。

**计算优先级**：先 `**`，再 `* / // %`，再 `+ -`；不确定就加括号，和 C++ 一样。

**2. 类型转换**

```python
a = int("10")       # 字符串 → 整数，得 10
b = float("3.5")    # 字符串 → 小数，得 3.5
c = str(123)        # 数字 → 字符串，得 "123"
d = int(3.9)        # 小数 → 整数，得 3（直接砍掉小数部分）

n = int(input("请输入一个整数："))      # 最常用的写法
price = float(input("请输入价格："))    # 输入小数要用 float
```

注意：`int("3.5")` 会报错（`ValueError`），因为字符串里有小数点；要先 `float("3.5")` 再转 `int`。

**3. 简写赋值**

```python
score = 0
score += 1     # 等价于 score = score + 1
score -= 2     # 等价于 score = score - 2
score *= 3
score //= 2
score %= 4
score **= 2
```

**4. 几个好用的数学小工具**

```python
print(abs(-5))            # 5，绝对值
print(max(3, 8, 2))       # 8，最大值
print(min(3, 8, 2))       # 2，最小值
print(round(3.14159, 2))  # 3.14，保留两位小数（近似，遇到正好 0.5 时结果可能和直觉不同）
```

**5. 注释**

```python
# 这是单行注释，计算圆的面积
radius = 3
area = 3.14 * radius * radius
print(area)
```

`#` 后面的内容电脑不会执行。多行注释可以用三个引号：

```python
"""
这是多行注释
可以写好几行
"""
```

注释是写给“未来的自己”和“别人”看的，好习惯是：每段代码前用一句话说明它干什么。

### 易错点

1. **`i++` 不存在**：写 `i++` 会报 `SyntaxError`，Python 里要写 `i += 1`。
2. **`/` 和 `//` 分不清**：`7 / 2` 得 `3.5`，`7 // 2` 才是 `3`；C++ 整数除法的老习惯要改过来。
3. **`^` 不是乘方**：Python 里 `^` 是按位异或，乘方要用 `**`。
4. **`int("3.5")` 会报错**：字符串里有小数点，要先 `float("3.5")` 再转 `int`；`int(3.9)` 得 `3` 不是 `4`。
5. **数字和字符串不能直接加**：`"5" + 3` 会报 `TypeError`，要写 `int("5") + 3` 或 `"5" + str(3)`。
6. **小数不一定“正好”**：`0.1 + 0.2` 不一定正好等于 `0.3`，这是电脑存小数的特点，比较小数时别直接用 `==`。

### 🎮 闯关练习

**★ 第 1 关：心算小测试**
先猜结果，再上机验证：`17 // 5`、`17 % 5`、`3 ** 4`、`7 / 2`、`10 / 2`。

**★ 第 2 关：猜数字计算器**
输入一个整数，输出它的平方、除以 2 的整数结果、除以 2 的余数。

**★★ 第 3 关：零花钱账本**
输入一支铅笔的单价和购买数量（单价可能是小数），输出总价，保留两位小数。

**★★ 第 4 关：温度换算**
输入华氏温度（整数或小数），按公式 `摄氏度 = (华氏度 - 32) * 5 / 9` 输出摄氏度，保留 1 位小数。

**★★★ 第 5 关：时间换算器**
输入一个总秒数（例如 3661），用 `//` 和 `%` 换算成 `X 小时 X 分 X 秒` 输出。

**★★★ 第 6 关：拆数字**
输入一个三位数（例如 359），分别输出百位、十位、个位。

---

## 第 3 课 布尔值与 if 分支

### 本课目标

- 认识 `True` / `False`，会用比较运算符和 `and` / `or` / `not`；
- 会写 `if / elif / else`，知道缩进就是代码块；
- 能读懂并修改判断条件的程序。

### C++ 对照

| 功能 | C++ | Python |
| --- | --- | --- |
| 布尔值 | `true` / `false` | `True` / `False`（**首字母大写**） |
| 分支 | `if (...) { } else if (...) { } else { }` | `if 条件:`、`elif 条件:`、`else:`（**注意冒号**） |
| 代码块 | 大括号 `{ }` | **冒号 + 缩进**（4 个空格） |
| 并且 / 或者 / 不是 | `&&` / `\|\|` / `!` | `and` / `or` / `not` |
| 判断相等 | `==` | `==`（一样） |

### 语法详解

**1. 布尔值与比较运算**

```python
a = 5
b = 3
print(a > b)     # True
print(a == b)    # False（注意是 ==，不是 =）
print(a != b)    # True
print(a >= 5, a <= 4)   # True False
```

比较运算符：`>`、`<`、`>=`、`<=`、`==`、`!=`，结果都是布尔值。

Python 还支持 **连续比较**，这是 C++ 没有的写法：

```python
score = 85
if 60 <= score <= 100:     # 等价于 score >= 60 and score <= 100
    print("分数在 60 到 100 之间")
```

**2. 逻辑运算 and / or / not**

```python
age = 10
height = 1.4
print(age >= 6 and height >= 1.3)   # 两边都真才是 True
print(age < 6 or height < 1.2)      # 一边真就是 True
print(not (age == 10))              # 取反，得 False
```

优先级：`not` 最高，其次 `and`，最后 `or`。混合使用时**建议加括号**，又清楚又不容易错。

小知识：`0`、空字符串 `""`、空列表 `[]` 会被当成“假”，其他大多数东西都是“真”。所以可以写 `if name:` 表示“如果名字不是空的”。

**3. if / elif / else**

```python
score = int(input("请输入分数："))

if score >= 90:
    print("优秀")
elif score >= 80:
    print("良好")
elif score >= 70:
    print("中等")
elif score >= 60:
    print("及格")
else:
    print("不及格")
```

三个关键点：

1. `if`、`elif`、`else` 后面都有**英文冒号**；
2. 属于这个分支的代码要**缩进 4 个空格**，同一分支的缩进必须一样；
3. `elif` 从上往下依次判断，**只要有一个条件成立，后面的就不再看了**。所以上面不用写 `score >= 80 and score < 90`，因为能走到 `elif score >= 80` 就说明分数已经不到 90 了。

**4. 嵌套 if 与单行 if**

```python
age = 9
height = 1.35
if height >= 1.3:
    if age >= 8:
        print("可以玩高空项目")
    else:
        print("身高够了，但年龄还差一点")
else:
    print("身高不够，不能玩")
```

如果只有一句话，可以写成一行：

```python
score = 75
result = "及格" if score >= 60 else "不及格"
print(result)      # 及格
```

如果暂时不知道写什么，可以放一个 `pass` 占位，程序不会报错：

```python
if score < 0:
    pass      # 以后再来处理
```

### 易错点

1. **`=` 和 `==` 写混**：`if score = 60:` 会直接报 `SyntaxError`。
2. **忘了冒号**：`if score >= 60` 后面必须有 `:`。
3. **缩进不一致**：同一个分支里有的 4 格有的 3 格，会报 `IndentationError`；也别混用 Tab 和空格。
4. **`else if` 写成 C++ 的样子**：Python 是 `elif`，不是 `else if`。
5. **`else` 后面不能写条件**：`else score < 60:` 是错的，`else` 表示“以上都不满足”。
6. **区间条件写法**：`if 70 <= score <= 79:` 或 `if score >= 70 and score <= 79:`，不能写 `if score >= 70 && score <= 79:`。

### 🎮 闯关练习

**★ 第 1 关：读程序说结果**

```python
x = 7
if x > 10:
    print("大")
elif x > 5:
    print("中")
else:
    print("小")
```
把 `x` 改成 `3`、`12` 分别再想一想。

**★ 第 2 关：成绩等级机器人**
输入分数，按“≥90 优秀、80~89 良好、70~79 中等、60~69 及格、<60 不及格”输出等级（注意：分数小于 0 或大于 100 时提示“分数不合法”）。

**★★ 第 3 关：动物园售票机**
输入身高（米）。身高低于 1.2 米免票；1.2 米到 1.5 米（含 1.5）半价 30 元；高于 1.5 米全价 60 元。输出应付金额。

**★★ 第 4 关：石头剪刀布裁判（单局）**
玩家输入“石头”“剪刀”“布”，电脑固定出“石头”，用 if 判断并输出“你赢了 / 你输了 / 平局”。（提示：先判断平局，再判断玩家赢的两种情况）

**★★★ 第 5 关：登录小系统**
输入用户名和密码。用户名为 `xiaoming` 且密码为 `123456` 时输出“登录成功”，否则输出“用户名或密码错误”。

---# 第 2 阶段 循环（第 4～6 课）

本阶段目标：把 C++ 里的循环“翻译”成 Python。你会发现循环的逻辑完全一样，只是写法更简短。

## 第 4 课 while 循环

### 本课目标

- 会写 `while` 循环，记住“初始化、条件、更新”三要素；
- 会用 `break` 提前结束循环，认识 `continue`；
- 能判断并修改“死循环”。

### C++ 对照

| 功能 | C++ | Python |
| --- | --- | --- |
| while 循环 | `while (i <= 5) { ... }` | `while i <= 5:` + 缩进 |
| 循环变量更新 | `i++;` | `i += 1` |
| 跳出循环 | `break;` | `break` |
| 跳过本次 | `continue;` | `continue` |

### 语法详解

**1. while 的基本写法**

```python
i = 1                 # ① 初始化
while i <= 5:         # ② 条件：成立就继续循环
    print(i)
    i += 1            # ③ 更新：一定要让 i 变化
print("循环结束")
```

输出 `1 2 3 4 5`（每行一个），最后输出 `循环结束`。

**三要素缺一不可**：如果忘了写 `i += 1`，条件永远成立，程序就会一直打印 1，这叫**死循环**。在 IDLE 里可以按 `Ctrl + C` 强行停止。

**2. 用 while 做“累加器”和“计数器”**

```python
total = 0
count = 0
i = 1
while i <= 100:
    total += i        # 累加
    count += 1        # 计数
    i += 1
print(total, count)   # 5050 100
```

**3. break：提前结束循环**

```python
while True:                      # True 永远成立，看起来是死循环
    pwd = input("请输入密码：")
    if pwd == "1234":
        print("密码正确，欢迎！")
        break                    # 只有这里能出去
    print("密码错误，请再试一次")
```

这种 `while True:` + `break` 的写法非常常用：循环次数不确定、达到某个条件才退出时，用它最方便。

**4. continue：跳过本次，直接进入下一轮**

```python
i = 1
while i <= 5:
    i += 1
    if i == 3:
        continue     # 跳过下面这句，直接回去判断条件
    print(i)
```

注意：在 `while` 里用 `continue` 时，**更新语句要放在 `continue` 前面**，否则 `i` 永远不变，又会死循环。

### 易错点

1. **忘记更新循环变量** → 死循环。
2. **`while` 后面忘了冒号**，或者循环体忘了缩进。
3. **在循环里用 `input()` 拿到的还是字符串**：`while pwd != 1234:` 永远不会相等（`"1234"` 不等于 `1234`），要写 `"1234"`。
4. **条件里的变量名写错**：`while i <= 5:` 写成 `while j <= 5:` 会报 `NameError`。
5. **`break` 和 `continue` 后面不要写分号**，也不用括号。

### 🎮 闯关练习

**★ 第 1 关：倒计时火箭发射**
用 while 循环从 10 倒数到 1，每个数字一行，最后输出 `🚀火箭发射！`。

**★ 第 2 关：读程序说结果**

```python
i = 3
while i > 0:
    print(i * 2)
    i -= 1
```

**★★ 第 3 关：密码锁**
不停地让用户输入密码，输入 `1234` 才结束并输出“解锁成功”，否则提示“密码错误”。（用 `while True` + `break`）

**★★ 第 4 关：存钱罐**
输入目标金额和每次存入的金额，用 while 循环模拟“一次一次存钱”，输出需要存多少次才能达到目标，以及最终存了多少钱。

**★★★ 第 5 关：折纸比珠峰**
一张纸厚 0.1 毫米，每折一次厚度翻倍。用 while 循环计算：折多少次以后，厚度能超过 8848 米？（提示：先把 0.1 毫米换算成米，厚度变量每次 `* 2`，计数变量每次 `+ 1`）

---

## 第 5 课 for 循环与 range()

### 本课目标

- 会写 `for i in range(...):`；
- 掌握 `range()` 的三种常见写法，知道“终点不包含”；
- 能用 for 循环遍历字符串、做累加。

### C++ 对照

| C++ | Python | 说明 |
| --- | --- | --- |
| `for (int i = 0; i < 5; i++)` | `for i in range(5):` | i 取 0、1、2、3、4 |
| `for (int i = 1; i <= 10; i++)` | `for i in range(1, 11):` | 注意终点要写 11 |
| `for (int i = 1; i <= 10; i += 2)` | `for i in range(1, 11, 2):` | 步长为 2 |
| `for (int i = 10; i >= 1; i--)` | `for i in range(10, 0, -1):` | 步长为 -1 表示倒着数 |

**核心差异**：C++ 的 for 是“三段式”（初值；条件；更新），Python 的 for 是“从一堆数里一个一个取出来”。`range()` 负责生成这堆数。

### 语法详解

**1. range() 的三种形态**

```python
for i in range(5):          # 0 1 2 3 4        （1 个参数：从 0 开始，不含 5）
    print(i)

for i in range(1, 6):       # 1 2 3 4 5        （2 个参数：含起点，不含终点）
    print(i)

for i in range(1, 10, 2):   # 1 3 5 7 9        （3 个参数：起点、终点、步长）
    print(i)

for i in range(5, 0, -1):   # 5 4 3 2 1        （步长为负数，倒着数）
    print(i)
```

记忆口诀：**包头不包尾**——`range(1, 6)` 包含 1，不包含 6。

**2. 用 for 做累加**

```python
total = 0
for i in range(1, 101):
    total += i
print(total)     # 5050
```

**3. 遍历字符串**

```python
for ch in "Python":
    print(ch)     # 依次输出 P y t h o n
```

**4. for 还是 while？**

- 知道要循环几次 → 用 `for`（比如打印 1 到 100）；
- 不知道几次、要看条件什么时候满足 → 用 `while`（比如输入密码直到正确）。

### 易错点

1. **`range(1, 5)` 里没有 5**：想打印 1～5 要写 `range(1, 6)`。
2. **`range(10)` 从 0 开始**，不是从 1 开始。
3. **`range` 的参数必须是整数**：`range("10")` 会报 `TypeError`；如果是 `input()` 来的，要 `int()`。
4. **不要写 `for (int i = 0; ...)`**：Python 的 for 没有括号、没有分号。
5. **`for` 后面要有冒号，循环体要缩进**。
6. for 循环的变量 `i` 在循环结束后还存在（保留最后一个值），这是 Python 的特点，不是错误。

### 🎮 闯关练习

**★ 第 1 关：星星塔**
用 for 循环打印 5 行星星，第 1 行 1 颗，第 2 行 2 颗……第 5 行 5 颗（提示：`print("*" * i)`）。

**★ 第 2 关：报数**
用 for 循环输出 1～20 之间所有的偶数。

**★★ 第 3 关：自动点钞机**
让用户依次输入 5 笔收入，用 for 循环累加，最后输出总收入。

**★★ 第 4 关：求 1～100 的奇妙结果**
用 for 循环分别算出：1～100 所有数的和；1～100 中所有偶数的和。观察两个结果有什么关系。

**★★★ 第 5 关：倒计时**
不修改数字，用 `range()` 的第三个参数，让 for 循环倒着输出 10 到 1，最后输出 `发射！`。

---

## 第 6 课 循环进阶：break、continue 与嵌套循环

### 本课目标

- 分清 `break` 和 `continue`；
- 会写两层嵌套循环，打印九九乘法表；
- 掌握三个经典套路：计数、累加、找目标。

### C++ 对照

嵌套循环、`break`、`continue` 的逻辑和 C++ 完全一样，只是少了括号和分号：

| C++ | Python |
| --- | --- |
| `for (int i = 1; i <= 9; i++) { for (int j = 1; j <= i; j++) { ... } }` | `for i in range(1, 10):` 里面再写一层 `for j in range(1, i + 1):` |

### 语法详解

**1. break 与 continue 的区别**

```python
for i in range(1, 7):
    if i == 3:
        continue        # 跳过 3，继续 4 5 6
    print(i)            # 输出 1 2 4 5 6

for i in range(1, 7):
    if i == 3:
        break           # 碰到 3 就整个循环结束
    print(i)            # 输出 1 2
```

- `continue`：只跳过**这一次**，下一轮继续；
- `break`：整个循环**立刻结束**。

**2. 循环嵌套**

```python
for i in range(1, 10):
    for j in range(1, i + 1):
        print(f"{j}×{i}={i * j}", end="\t")
    print()     # 每一行结束后换行
```

输出就是九九乘法表。外层 for 控制“第几行”，内层 for 控制“这一行有几道算式”。注意 `break` 只能跳出**它所在的那一层**循环。

**3. 三个经典套路**

**套路一：计数**——满足条件的数一数有几个。

```python
count = 0
for i in range(1, 101):
    if i % 7 == 0:
        count += 1
print(count)    # 14（1～100 中 7 的倍数有 14 个）
```

**套路二：累加**——把满足条件的数加起来。

```python
total = 0
for i in range(1, 101):
    if i % 2 == 0:
        total += i
print(total)    # 2550
```

**套路三：找目标 + 标记变量**——找到就记下来，类似 C++ 里的 `flag`。

```python
found = False
for i in range(1, 30):
    if i * i > 100:
        print("第一个平方大于 100 的数是", i)    # 11
        found = True
        break
if not found:
    print("没有找到")
```

**4. 用循环“试答案”**

求 1～100 里“除以 3 余 2，且除以 5 余 3”的数，不用列方程，让循环把每个数都试一遍：

```python
for i in range(1, 101):
    if i % 3 == 2 and i % 5 == 3:
        print(i)       # 8 23 38 53 68 83 98
```

### 易错点

1. **`break` 只跳出内层循环**：嵌套循环里内层 `break` 后，外层还会继续。
2. **`continue` 后面的代码不会执行**，别把更新语句写在它后面。
3. **内外层循环变量不要用同一个名字**（比如都用 `i`），会互相被改掉。
4. **条件写反**：找“7 的倍数”是 `i % 7 == 0`，不是 `i // 7 == 0`。
5. **累加变量忘了初始化**：`total = 0` 要写在循环**外面**；写在里面每次都被清零。
6. **判断“含有 7 的数字”**：可以用 `i % 10 == 7`（个位是 7）或 `i // 10 == 7`（十位是 7），不要用 `"7" in i`（数字不能这么查，要写 `"7" in str(i)` 才行）。

### 🎮 闯关练习

**★ 第 1 关：找幸运数字**
输出 1～50 中所有 7 的倍数。

**★★ 第 2 关：幸运数字升级**
输出 1～50 中所有“是 7 的倍数”或者“个位是 7”或者“十位是 7”的数。（提示：三个条件用 `or` 连接）

**★★ 第 3 关：九九乘法表**
用两层 for 循环打印九九乘法表，要求一行内算式用 `\t` 隔开。

**★★ 第 4 关：报数游戏**
1～20 报数：遇到 3 的倍数就输出“过”，其他数字照常输出。

**★★★ 第 5 关：鸡兔同笼**
笼子里有鸡和兔共 35 只，脚共有 94 只。用 for 循环让“鸡的只数”从 0 数到 35，算出对应的兔子只数，找到脚数正好是 94 的那一组并输出。（提示：`for chicken in range(0, 36): rabbit = 35 - chicken`，再判断 `chicken * 2 + rabbit * 4 == 94`）

---# 第 3 阶段 列表（第 7～9 课）

本阶段目标：把 C++ 的一维数组升级成 Python 的“列表”。列表和数组最大的不同是：**长度可以随时变**，还能直接排序、查找、切片，非常方便。

## 第 7 课 列表基础

### 本课目标

- 会创建列表、按下标取值和修改，知道负下标的含义；
- 会用 `append`、`insert`、`remove`、`pop`、`del` 增删元素；
- 会用 for 循环遍历列表，知道 `len()` 的用法。

### C++ 对照

| 功能 | C++ 数组 | Python 列表 |
| --- | --- | --- |
| 定义 | `int a[3] = {1, 2, 3};` | `a = [1, 2, 3]` |
| 长度 | 固定，不能变 | 可以变长变短 |
| 访问 | `a[0]` | `a[0]`、`a[-1]`（倒数第一个） |
| 获取长度 | 需要自己算（如 `sizeof`） | `len(a)` |
| 追加元素 | 数组做不到（要用 vector） | `a.append(4)` |
| 元素类型 | 必须同一种 | 可以混合存放 |

### 语法详解

**1. 创建与访问**

```python
scores = [90, 85, 77]          # 三个整数
names = ["小明", "小红", "小刚"]
mixed = [1, "苹果", True]       # 类型可以不同
empty = []                      # 空列表

print(scores[0])     # 90   下标从 0 开始
print(scores[2])     # 77
print(scores[-1])    # 77   最后一个
print(scores[-2])    # 85   倒数第二个
print(len(scores))   # 3    元素个数
```

下标不能越界：三个元素的列表，最大下标是 2，访问 `scores[3]` 会报 `IndexError`。

**2. 修改元素**

```python
scores[1] = 99
print(scores)        # [90, 99, 77]
```

**3. 添加元素**

```python
nums = [1, 2, 3]
nums.append(4)          # 末尾加一个：      [1, 2, 3, 4]
nums.insert(1, 9)       # 在下标 1 处插入： [1, 9, 2, 3, 4]
nums.extend([5, 6])     # 末尾接上一串：    [1, 9, 2, 3, 4, 5, 6]
print(nums)
```

**4. 删除元素**

```python
nums = [10, 20, 30, 40]
nums.remove(20)         # 删除值为 20 的元素（只删第一个）
print(nums)             # [10, 30, 40]

last = nums.pop()       # 删除并取出最后一个
print(last, nums)       # 40 [10, 30]

first = nums.pop(0)     # 删除并取出指定下标
print(first, nums)      # 10 [30]

del nums[0]             # 直接按位置删除
print(nums)             # []
```

`remove` 按**值**删，找不到会报 `ValueError`；`pop` 按**下标**删，会把删掉的元素交给你。

**5. 遍历列表**

```python
fruits = ["苹果", "香蕉", "西瓜"]

for fruit in fruits:                 # 直接取元素（最常用）
    print(fruit)

for i in range(len(fruits)):         # 下标 + 元素
    print(i, fruits[i])
```

**6. 一个重要陷阱：赋值不是复制**

```python
a = [1, 2, 3]
b = a                 # b 和 a 指向同一个列表，不是复制！
b.append(4)
print(a)              # [1, 2, 3, 4]  a 也变了

c = a.copy()          # 复制一份（也可以写 c = a[:]）
c.append(5)
print(a, c)           # [1, 2, 3, 4] [1, 2, 3, 4, 5]
```

C++ 的数组不能直接赋值，所以从 C++ 过来的同学特别容易在这里犯迷糊：`b = a` 只是给同一个列表起了第二个名字。

### 易错点

1. **下标从 0 开始**，三个元素的最大下标是 2。
2. **`append` 一次只加一个元素**，要加多个用 `extend`。
3. **`remove` 是删值，不是删下标**；按位置删用 `pop` 或 `del`。
4. **不要把 `list` 当变量名**，它会覆盖 Python 自带的 `list` 功能。
5. **`b = a` 不会复制列表**，要复制用 `a.copy()`。
6. 列表用方括号 `[]`，不是 C++ 的花括号 `{}`（Python 里 `{}` 是字典，以后才学）。

### 🎮 闯关练习

**★ 第 1 关：读程序说结果**

```python
nums = [5, 8, 2]
nums.append(7)
nums[0] = 1
print(nums, len(nums), nums[-1])
```

**★ 第 2 关：我的宝藏清单**
先创建一个空列表 `treasures = []`，让用户不断输入宝藏名字，输入 `q` 就结束。结束后逐行输出所有宝藏，最后输出“一共有 X 件宝藏”。

**★★ 第 3 关：点菜小助手**
菜单：`1 汉堡 25 元`、`2 薯条 12 元`、`3 可乐 6 元`。每次输入编号加入购物车列表（列表里放菜名），输入 `0` 结束，最后打印购物车内容和菜品数量。

**★★★ 第 4 关：成绩管理小助手**
先输入 5 个成绩存入列表，然后提供数字菜单：1 查看全部、2 修改指定位置成绩、3 删除指定位置成绩、0 退出。用 while 循环反复操作。（提示：用 `pop` 和下标赋值）

---

## 第 8 课 列表进阶

### 本课目标

- 会用 `in` 判断、`index` 查找、`count` 计数；
- 会用 `sort`、`reverse`、`sum`、`max`、`min`；
- 会使用列表切片，会处理简单的二维列表。

### C++ 对照

| 功能 | C++ | Python |
| --- | --- | --- |
| 查找是否存在 | 循环 + `if (a[i] == x)` | `x in a` |
| 找位置 | `std::find` | `a.index(x)` |
| 排序 | `sort(a, a + n);` | `a.sort()` 或 `sort(reverse=True)` 从大到小 |
| 求和 / 最值 | 循环累加 / 打擂台 | `sum(a)` / `max(a)` `min(a)` |
| 截取一段 | 循环拷贝 | `a[1:4]`（切片） |

### 语法详解

**1. 判断、查找、计数**

```python
treasures = ["金币", "宝石", "藏宝图", "钥匙"]

print("宝石" in treasures)        # True
print("水壶" in treasures)        # False
print("水壶" not in treasures)    # True
print(treasures.index("藏宝图"))   # 2（返回下标，找不到会报错）
print(treasures.count("金币"))     # 1（统计出现次数）
```

**2. 排序与反转**

```python
scores = [88, 95, 72, 95, 60]
scores.sort()                  # 从小到大，直接改原列表
print(scores)                  # [60, 72, 88, 95, 95]

scores.sort(reverse=True)      # 从大到小
print(scores)                  # [95, 95, 88, 72, 60]

scores.reverse()               # 把列表顺序倒过来
print(scores)                  # [60, 72, 88, 95, 95]
```

又一个常见坑：**`sort()` 没有返回值**（返回 `None`）。所以 `scores = scores.sort()` 会把 `scores` 变成 `None`，正确写法就是直接 `scores.sort()`。

**3. 求和、最值、平均值**

```python
scores = [88, 95, 72, 60]
print(sum(scores))              # 315
print(max(scores))              # 95
print(min(scores))              # 60
print(sum(scores) / len(scores))  # 78.75
```

**4. 切片：一次取一段**

```python
nums = [10, 20, 30, 40, 50]

print(nums[1:4])     # [20, 30, 40]   下标 1、2、3，含头不含尾
print(nums[:2])      # [10, 20]       从头开始
print(nums[3:])      # [40, 50]       取到末尾
print(nums[-2:])     # [40, 50]       最后两个
print(nums[::2])     # [10, 30, 50]   从头到尾，每隔一个取一个
print(nums[::-1])    # [50, 40, 30, 20, 10]   倒序
```

切片是 C++ 数组没有的“爽点”。记住同样**含头不含尾**：`nums[1:4]` 不包含下标 4。切片得到的是**新列表**，改它不会影响原列表。

**5. 拼接与重复**

```python
a = [1, 2]
b = [3, 4]
print(a + b)       # [1, 2, 3, 4]
print(a * 3)       # [1, 2, 1, 2, 1, 2]
```

**6. 二维列表（列表里放列表）**

```python
grid = [
    [1, 2, 3],
    [4, 5, 6],
]
print(grid[1][2])     # 6：第 2 行第 3 列
grid[0][1] = 20       # 修改第 1 行第 2 列
print(grid[0])        # [1, 20, 3]
```

**7. 不要在遍历列表时删除元素**

```python
nums = [3, 5, 8, 10]
# 错误做法：一边 for 一边 remove，会漏掉元素
# for x in nums:
#     if x % 2 == 0:
#         nums.remove(x)

# 正确做法：新建一个列表装“不要删的”
kept = []
for x in nums:
    if x % 2 != 0:
        kept.append(x)
nums = kept
print(nums)      # [3, 5]
```

### 易错点

1. **`index` 找不到会报 `ValueError`**，不确定时先用 `in` 判断。
2. **`sort()` 是原地排序且返回 `None`**，不要写 `a = a.sort()`。
3. **切片终点不包含**：`nums[0:2]` 只有两个元素。
4. **字符串和数字不能混着比较排序**：`[1, "a"]` 排序会报 `TypeError`。
5. **`a * 3` 是重复整个列表**，不是每个元素乘 3；每个元素乘 3 要循环或后面学列表推导式。
6. **二维列表用两个下标**：`grid[1][2]`，不是 `grid[1, 2]`（那是另一种数据结构）。

### 🎮 闯关练习

**★ 第 1 关：读程序说结果**

```python
a = [1, 2, 3, 4, 5]
print(a[1:3], a[-1], a[::2], len(a))
a.pop(0)
print(a)
```

**★ 第 2 关：猜宝藏游戏**
预设宝藏列表 `["金币", "宝石", "藏宝图", "钥匙"]`。玩家输入一个名字，程序用 `in` 判断：找到了就输出“找到了！它在第 X 个位置”，没找到输出“没有这个宝藏”。

**★★ 第 3 关：成绩排行榜**
输入 5 个成绩存入列表，然后输出：从高到低排序后的成绩、最高分、最低分、平均分、及格（≥60）的人数。

**★★ 第 4 关：数字筛选机**
输入 10 个整数，用一个新列表保存其中所有的偶数，输出新列表和它们的和。（不要直接删原列表）

**★★★ 第 5 关：翻转小魔术**
输入一个字符串，用切片 `[::-1]` 把它倒过来输出；再输入一个列表，用切片复制一份并修改副本的第一个元素，验证原列表没有变化。

---

## 第 9 课 列表综合与 random 模块

### 本课目标

- 会导入 `random` 模块，会用 `randint`、`choice`、`shuffle`、`sample`；
- 能完成“抽奖、洗牌、掷骰子”这类带随机性的小游戏；
- 会把列表当作“名单、奖池、牌堆”来用。

### C++ 对照

C++ 里用 `srand(time(0)); rand() % 6 + 1;` 生成随机数；Python 直接用一个叫 `random` 的工具箱：

| 功能 | C++ | Python |
| --- | --- | --- |
| 导入随机工具 | `#include <cstdlib>` `#include <ctime>` | `import random` |
| 1～6 的随机整数 | `rand() % 6 + 1` | `random.randint(1, 6)` |
| 从数组中随机选一个 | `a[rand() % n]` | `random.choice(a)` |
| 打乱顺序 | 自己写交换 | `random.shuffle(a)` |

### 语法详解

**1. 导入模块**

```python
import random      # 写在程序最上面，学过的一次导入，后面都能用
```

**2. 常用函数**

```python
import random

print(random.randint(1, 6))          # 掷一个骰子，1～6，两个端点都能取到
print(random.randint(1, 100))        # 1～100 的随机整数

names = ["小明", "小红", "小刚", "小丽"]
print(random.choice(names))          # 从列表里随机选一个

random.shuffle(names)                # 把列表顺序洗牌（直接改原列表）
print(names)

print(random.sample(names, 2))        # 不重复地随机抽 2 个，得到新列表
```

注意 `random.randint(a, b)` 的两个端点都能取到（和 `range` 相反）；`shuffle` 会直接打乱原列表，**它的返回值是 `None`**，不要写 `names = random.shuffle(names)`。

**3. 综合示例：班级抽奖机**

```python
import random

names = ["小明", "小红", "小刚", "小丽", "小美", "小强"]
prizes = ["一等奖：文具套装", "二等奖：笔记本", "三等奖：贴纸"]

random.shuffle(names)        # 先把名单洗牌，避免每次都是同一个人中奖
print("🎉 抽奖结果 🎉")
for i in range(3):
    print(prizes[i], "→", names[i])
```

因为名单被打乱了，前三名就是随机产生且**不会重复**的三个人。

### 易错点

1. **忘了写 `import random`**：会报 `NameError: name 'random' is not defined`，导入语句要写在程序最上面。
2. **`randint` 参数写错**：`random.randint(1, 6)` 需要两个参数，两端都能取到；少写一个会报 `TypeError`。
3. **`shuffle` 的返回值是 `None`**：它直接打乱原列表，不要写 `names = random.shuffle(names)`。
4. **`choice` 可能抽到同一个人**：它每次只抽一个，多抽几次可能重复；一次抽多个不重复的要用 `sample`。
5. **`sample` 抽的人数超过名单长度**：会报 `ValueError`，抽奖前先用 `len()` 判断人数够不够。
6. **测试游戏逻辑时别让随机“捣乱”**：可以先临时把随机结果固定成某个值（比如“石头”），测完再改回随机。

### 🎮 闯关练习

**★ 第 1 关：掷骰子**
随机掷两次骰子（1～6），输出两次点数以及它们的和。

**★★ 第 2 关：骰子大战**
你和电脑各掷一次骰子，输出双方点数，点数大的获胜，一样大平局。（用 if / elif / else）

**★★ 第 3 关：班级抽奖机（不重复）**
输入若干同学的名字（输入 `q` 结束），再输入要抽取的人数 k，用 `random.sample` 或 `shuffle` 抽出 k 个不重复的中奖同学并输出。

**★★★ 第 4 关：抽奖升级版**
在抽奖机基础上循环进行：每抽完一轮，问用户“还要再抽一次吗？（y/n）”，输入 `n` 才结束。如果名单不足 3 人，提示“人数不够，无法抽取三人奖”。

**★★★ 第 5 关：猜拳的电脑对手**
写两行代码：让电脑从 `["石头", "剪刀", "布"]` 里随机选一个并输出，连续运行 5 次，观察是不是随机的。（为下一课的综合项目做准备）

---

# 第 4 阶段 函数（第 10 课）

本阶段目标：学会把一段代码“打包”成函数，重复使用，让程序更有条理。

## 第 10 课 自定义函数 def

### 本课目标

- 会定义和调用函数，会写参数和 `return`；
- 理解 `print` 和 `return` 的区别；
- 知道默认参数、局部变量的基本规则。

### C++ 对照

| 功能 | C++ | Python |
| --- | --- | --- |
| 定义函数 | `int add(int a, int b) { return a + b; }` | `def add(a, b):` 换行缩进 `return a + b` |
| 返回值类型 | 要写 `int` | 不用写 |
| 函数原型声明 | 需要（或先定义） | 不需要，但调用要写在定义之后 |
| 没有返回值 | `void` | 不写 `return`，默认返回 `None` |
| 默认参数 | 靠函数重载 | `def greet(name="同学"):` |

### 语法详解

**1. 定义与调用**

```python
def greet(name):                # 定义函数：def 函数名(参数):
    print("你好，" + name)       # 函数体要缩进

greet("小明")                    # 调用函数：函数名(参数)
greet("小红")
```

函数**定义的时候不会执行**，只有调用的时候才执行。所以定义必须写在调用前面。

**2. return 返回值**

```python
def add(a, b):
    return a + b

result = add(3, 5)       # 用变量接住返回值
print(result)            # 8
print(add(10, 20) * 2)   # 60，返回值可以继续参与运算
```

**3. print 和 return 的区别（重点）**

```python
def add_print(a, b):
    print(a + b)          # 只是显示在屏幕上

def add_return(a, b):
    return a + b          # 把结果交出去

x = add_print(3, 5)       # 屏幕显示 8，但 x 的值是 None
y = add_return(3, 5)      # 屏幕什么都不显示，y 的值是 8
print(x, y)               # None 8
```

记法：**print 是“说出来”，return 是“递给你”**。想把结果拿来继续计算，就用 return。

**4. 默认参数和关键字参数**

```python
def greet(name="同学"):
    print("你好，" + name)

greet()                  # 你好，同学
greet("小明")             # 你好，小明
greet(name="小红")        # 你好，小红（按名字传参数，叫关键字参数）
```

**5. 局部变量：函数里的变量是“私有的”**

```python
def add(a, b):
    result = a + b       # result 是局部变量，只在函数里面存在
    return result

print(add(3, 5))         # 8
print(result)            # 报错 NameError：函数外不认识 result
```

函数外面的变量在函数里可以“读”，但不要随便在函数里改外面的变量，改起来容易乱。养成习惯：**需要的数据用参数传进去，需要的结果用 return 交出来**。

**6. 把重复代码装进函数**

判断偶数的函数，配合循环使用：

```python
def is_even(n):
    return n % 2 == 0

for i in range(1, 11):
    if is_even(i):
        print(i, "是偶数")
```

### 易错点

1. **只定义不调用**，程序什么都不会做。
2. **调用时参数个数不对**：`def add(a, b):` 就要传两个，少传多传都会报 `TypeError`。
3. **忘了 `return`**：函数返回 `None`，后面的计算会出错。
4. **`return` 后面的代码不会执行**，有多个 return 时要注意顺序。
5. **`def` 后面必须有冒号，函数体必须缩进**。
6. **在函数外使用了函数里的局部变量**会报 `NameError`。

### 🎮 闯关练习

**★ 第 1 关：三角形面积函数**
写函数 `triangle_area(base, height)`，返回 `base * height / 2`，分别计算底 6 高 4、底 10 高 7 的面积。

**★ 第 2 关：偶数判断函数**
写函数 `is_even(n)`，是偶数返回 `True`，否则返回 `False`。输出 1～20 中所有的偶数。

**★★ 第 3 关：简易计算器函数**
写函数 `calc(a, b, op)`：`op` 是 `"+"`、`"-"`、`"*"`、`"/"` 时返回对应结果；除法要判断除数是否为 0；其他运算符返回“不支持”。测试 `calc(6, 3, "/")` 等。

**★★ 第 4 关：抽奖函数**
把第 9 课的抽奖逻辑写成函数 `draw(names, k)`，返回抽中的 k 个名字（用 `random.sample`），在主程序里调用并输出结果。

**★★★ 第 5 关：函数版菜单计算器**
写一个 `while True` 循环：显示菜单“1 加法 2 减法 3 乘法 0 退出”，每次输入两个数和选项，调用 `calc` 函数输出结果，输入 0 结束。把“显示菜单”“读取数字”也各写成一个函数。

---# 第 5 阶段 综合实战（第 11～12 课）

本阶段目标：不看新语法，把前面学过的输入输出、判断、循环、列表、随机数、函数组合起来，独立完成两个完整的小游戏。这两课是“结业作品”。

## 第 11 课 综合项目：石头剪刀布

### 项目目标

- 综合使用 `input`、`if / elif / else`、`while`、`random.choice`；
- 学会“先写单局，再套循环，最后加计分”的迭代思路；
- 学会处理用户输入错误（输入校验）。

### 需求分析

| 项目 | 内容 |
| --- | --- |
| 输入 | 玩家输入“石头”“剪刀”“布”；输入 `q` 退出；输入其他内容算无效 |
| 处理 | 电脑随机出拳；判断输赢；统计赢、输、平的局数 |
| 输出 | 电脑出拳结果、本局胜负、当前战绩；退出时输出最终战绩 |

### 思路拆解（先写中文伪代码）

```
1. 准备列表 choices = ["石头", "剪刀", "布"]，初始化赢、输、平三个计数为 0
2. 循环（一直进行）：
   3. 让玩家输入，如果输入 q 就结束循环
   4. 如果输入不在 choices 里，提示错误，跳过本次（continue）
   5. 电脑随机选一个
   6. 判断：相同→平局；玩家赢的三种情况→赢；否则→输
   7. 对应计数加 1，输出本局结果和当前战绩
8. 输出最终战绩
```

**判断输赢的小技巧**：先写“平局”，再写“玩家赢”的三种情况（石头赢剪刀、剪刀赢布、布赢石头），剩下的就都是“玩家输”，这样最不容易漏。

### 分版本实现

**版本 1：只玩一局（巩固 if）**

```python
import random

player = input("请出拳（石头/剪刀/布）：")
computer = random.choice(["石头", "剪刀", "布"])
print("电脑出了：", computer)

if player == computer:
    print("平局！")
elif (player == "石头" and computer == "剪刀") or \
     (player == "剪刀" and computer == "布") or \
     (player == "布" and computer == "石头"):
    print("你赢了！")
else:
    print("你输了！")
```

说明：一行太长时可以用反斜杠 `\` 把它分成两行继续写（括号里面换行则不需要反斜杠）。

**版本 2：可以一直玩（加 while 和输入校验）**

```python
import random

choices = ["石头", "剪刀", "布"]

while True:
    player = input("请出拳（石头/剪刀/布），输入 q 退出：")
    if player == "q":
        break
    if player not in choices:
        print("只能输入 石头、剪刀 或 布 哦！")
        continue

    computer = random.choice(choices)
    print("电脑出了：", computer)

    if player == computer:
        print("平局！")
    elif (player == "石头" and computer == "剪刀") or \
         (player == "剪刀" and computer == "布") or \
         (player == "布" and computer == "石头"):
        print("你赢了！")
    else:
        print("你输了！")
```

**版本 3：完整版（加计分和最终战绩）**

```python
import random

choices = ["石头", "剪刀", "布"]
win = 0
lose = 0
draw = 0

while True:
    player = input("请出拳（石头/剪刀/布），输入 q 退出：")
    if player == "q":
        break
    if player not in choices:
        print("只能输入 石头、剪刀 或 布 哦！")
        continue

    computer = random.choice(choices)
    print("电脑出了：", computer)

    if player == computer:
        print("平局！")
        draw += 1
    elif (player == "石头" and computer == "剪刀") or \
         (player == "剪刀" and computer == "布") or \
         (player == "布" and computer == "石头"):
        print("你赢了！")
        win += 1
    else:
        print("你输了！")
        lose += 1

    print(f"当前战绩：赢 {win} 局，输 {lose} 局，平 {draw} 局")

print(f"游戏结束！最终战绩：赢 {win} 局，输 {lose} 局，平 {draw} 局。")
```

### 调试小提示

- 判断输赢的 `or` 条件容易写错，可以先把电脑固定成“石头”，输入三种拳各测一遍；
- 输入 `q` 的判断要写在 `not in choices` 前面，否则退出时会被当成无效输入；
- 如果程序一直不结束，检查 `while True` 里有没有 `break`。

### 升级任务

**★★ 升级 1：三局两胜**
记录玩家和电脑各自的胜场，一方先赢 2 局就宣布最终胜者并结束游戏（平局不算）。提示：用 `while win < 2 and lose < 2:`，注意这里的 win、lose 可以专门用来记“有效胜负”。

**★★★ 升级 2：加入“石头剪刀布蜥蜴”**
在列表里加“蜥蜴”“斯波克”两种新拳，并补齐胜负规则。规则：剪刀剪蜥蜴；蜥蜴毒死斯波克；斯波克砸碎剪刀；石头压死蜥蜴；蜥蜴踩死布……（可上网查完整规则）用循环或函数来简化判断。

**★★★ 升级 3：玩家积分**
赢一局加 10 分，平局加 3 分，输一局不加分，退出时输出总分。

---

## 第 12 课 结业项目：数字猜谜

### 项目目标

- 综合使用 `random.randint`、`while`、`if / elif / else`、计数和标记变量；
- 学会“逐步加需求”的开发方法；
- 了解“二分法”猜数的聪明策略。

### 需求分析

| 项目 | 内容 |
| --- | --- |
| 输入 | 玩家每次输入一个 1～100 的整数 |
| 处理 | 电脑事先随机产生答案；比较大小；统计猜的次数 |
| 输出 | “大了 / 小了 / 猜对了”的提示；猜对时输出次数；机会用完时公布答案 |

### 分版本实现

**版本 1：猜对为止**

```python
import random

answer = random.randint(1, 100)
count = 0

while True:
    guess = int(input("请猜一个 1～100 之间的整数："))
    count += 1

    if guess > answer:
        print("大了，再想想！")
    elif guess < answer:
        print("小了，再想想！")
    else:
        print(f"猜对了！答案就是 {answer}，你一共猜了 {count} 次。")
        break
```

**版本 2：限制次数（完整版）**

```python
import random

answer = random.randint(1, 100)
count = 0
max_try = 7
guessed = False          # 标记变量：记录有没有猜中

while count < max_try:
    guess = int(input(f"还剩 {max_try - count} 次机会，请输入 1～100 的整数："))
    count += 1

    if guess > answer:
        print("大了！")
    elif guess < answer:
        print("小了！")
    else:
        print(f"太棒了！你用了 {count} 次就猜对了，答案是 {answer}。")
        guessed = True
        break

if not guessed:
    print(f"{max_try} 次机会用完了，正确答案是 {answer}。")
```

为什么 7 次够用？每次猜“中间的数”，一次就能排除一半。7 次可以排除到只剩 100 ÷ 2 的 7 次方，而 2 的 7 次方是 128，比 100 大，所以最多 7 次一定能猜到。这就是**二分法**。

**版本 3：猜 1～1000**

把 `random.randint(1, 100)` 改成 `random.randint(1, 1000)`，`max_try` 改成 10（因为 2 的 10 次方是 1024）。不靠运气，每次猜剩余范围的中间数：`guess = (low + high) // 2`，10 次以内必中。下面用“电脑来猜”的方式演示这个策略，每猜一次就把范围缩小一半：

```python
import random

answer = random.randint(1, 1000)
low = 1
high = 1000
count = 0

while low <= high:
    guess = (low + high) // 2
    count += 1
    print("电脑猜：", guess)
    if guess > answer:
        print("大了")
        high = guess - 1
    elif guess < answer:
        print("小了")
        low = guess + 1
    else:
        print(f"猜对了！用了 {count} 次。")
        break
```

### 升级任务

**★★ 升级 1：历史记录**
用列表保存玩家猜过的每一个数字，猜对或机会用完时输出列表，并统计一共猜了几次。

**★★★ 升级 2：再来一局**
一局结束后问“还要再玩一次吗？（y/n）”，输入 `y` 就重新生成答案再来一局。

**★★★ 升级 3：难度选择**
开局让玩家选择难度：1 简单（1～50，10 次机会）、2 普通（1～100，7 次机会）、3 困难（1～500，8 次机会），根据选择设置范围和次数。

### 结业自评表

学完第 12 课，对照下面几项给自己打分（能做到就打 ✓）：

| 能力 | 自评 |
| --- | --- |
| 能不看书说出 `input` / `print` 的用法，知道 `input` 返回字符串 | ☐ |
| 能正确写出 `if / elif / else`，缩进不出错 | ☐ |
| 能正确写出 `while` 和 `for i in range(...)`，知道“包头不包尾” | ☐ |
| 能用列表存数据，会 `append`、`pop`、`sort`、`in`、切片 | ☐ |
| 会用 `random.randint`、`random.choice`、`random.shuffle` | ☐ |
| 会定义带参数和返回值的函数，分清 `print` 和 `return` | ☐ |
| 能独立完成石头剪刀布和数字猜谜 | ☐ |
| 看到报错能自己找到出错的行并改正 | ☐ |

如果全部打勾，恭喜你，Python 基础已经过关，可以进入拓展内容了！

---

# 拓展内容（基础过关后选学，不占用主线课时）

## 拓展一：字符串常用操作

字符串和列表很像：都可以用下标、切片、`len`、`in`，但**字符串不能修改**（`s[0] = "H"` 会报错）。

```python
s = "Hello Python"

print(len(s))            # 12
print(s[0], s[-1])       # H n
print(s[0:5])            # Hello
print(s[::-1])           # nohtyP olleH（倒序）
print("Python" in s)     # True

print(s.upper())         # HELLO PYTHON
print(s.lower())         # hello python
print("  hi  ".strip())  # hi（去掉两端空格）
print(s.replace("Python", "World"))   # Hello World
print(s.split(" "))      # ['Hello', 'Python']（按空格切成列表）
print("-".join(["a", "b", "c"]))      # a-b-c
```

小游戏：输入一个字符串，判断它是不是回文（正着读和倒着读一样），例如“上海自来水来自海上”。提示：`s == s[::-1]`。

## 拓展二：字典 dict

列表用**下标**找数据，字典用**名字（键）**找数据，就像查字典一样。C++ 里的 map 和它类似，但 Python 的字典用起来更直接。

```python
pet = {
    "名字": "豆豆",
    "种类": "小狗",
    "年龄": 2,
}

print(pet["名字"])          # 豆豆
pet["年龄"] = 3             # 修改
pet["颜色"] = "白色"         # 增加新键
del pet["颜色"]             # 删除
print("年龄" in pet)        # True
print(len(pet))             # 3

for key in pet:
    print(key, "：", pet[key])

for key, value in pet.items():
    print(f"{key}：{value}")
```

要点：键不能重复；用 `pet["不存在的键"]` 取值会报 `KeyError`，不确定有没有时可以先 `if "颜色" in pet:`，或者用 `pet.get("颜色", "没有")`。列表用 `[]` 取下标，字典用 `[]` 取键，形状一样，意思不同。

## 拓展三：turtle 海龟绘图

`turtle` 是 Python 自带的绘图工具，给孩子学编程特别直观：一只小海龟在屏幕上爬，爬过的轨迹就是线条。在 IDLE 里直接运行即可。

**画正方形**

```python
import turtle

t = turtle.Turtle()
t.forward(100)     # 向前走 100 步
t.right(90)        # 向右转 90 度
t.forward(100)
t.right(90)
t.forward(100)
t.right(90)
t.forward(100)
turtle.done()      # 保持窗口不关闭
```

配上 for 循环更短：

```python
import turtle

t = turtle.Turtle()
for i in range(4):
    t.forward(100)
    t.right(90)
turtle.done()
```

**画五角星**

```python
import turtle

t = turtle.Turtle()
t.color("red")
t.begin_fill()
for i in range(5):
    t.forward(150)
    t.right(144)        # 五角星每次转 144 度
t.end_fill()
turtle.done()
```

**彩色螺旋（循环 + 随机颜色）**

```python
import turtle
import random

t = turtle.Turtle()
t.speed(0)
colors = ["red", "orange", "green", "blue", "purple"]

for i in range(60):
    t.color(random.choice(colors))
    t.forward(i * 4)
    t.right(90)
turtle.done()
```

常用命令：`forward(n)` 前进、`back(n)` 后退、`left(角度)` / `right(角度)` 转向、`penup()` 抬笔、`pendown()` 落笔、`goto(x, y)` 移动到坐标、`circle(r)` 画圆、`write("文字")` 写字、`speed(0)` 最快。画完记得 `turtle.done()`。

---# 附录

## 附录 A　C++ ↔ Python 语法速查表

| 类别 | C++ 写法 | Python 写法 |
| --- | --- | --- |
| 注释 | `// 注释`、`/* 注释 */` | `# 注释`、`""" 注释 """` |
| 代码块 | 大括号 `{ }` | 英文冒号 `:` + 缩进 4 个空格 |
| 语句结束 | 每句 `;` | 不写分号 |
| 输出 | `cout << x << endl;` | `print(x)` |
| 输入 | `cin >> x;` | `x = input()`（结果是字符串） |
| 变量定义 | `int a = 10;` | `a = 10`（不用写类型） |
| 类型转换 | `(int)x`、`(double)x` | `int(x)`、`float(x)`、`str(x)` |
| 布尔值 | `true` / `false` | `True` / `False` |
| 逻辑运算 | `&&`、`\|\|`、`!` | `and`、`or`、`not` |
| 判断相等 | `==` | `==`（`=` 是赋值） |
| 分支 | `if ... else if ... else` | `if ... elif ... else` |
| 整数除法 | `/`（两个整数） | `//`（`/` 永远得到小数） |
| 取余 | `%` | `%` |
| 乘方 | `pow(2, 3)` | `2 ** 3` |
| 自增 | `i++;` | `i += 1`（没有 `i++`） |
| while 循环 | `while (i <= 5) { ... }` | `while i <= 5:` |
| for 循环 | `for (int i = 1; i <= 10; i++)` | `for i in range(1, 11):` |
| 提前跳出 / 跳过 | `break;` / `continue;` | `break` / `continue` |
| 数组 / 列表 | `int a[3] = {1, 2, 3};`（长度固定） | `a = [1, 2, 3]`（长度可变） |
| 获取长度 | `sizeof(a) / sizeof(a[0])` | `len(a)` |
| 追加元素 | 数组不支持（用 vector） | `a.append(4)` |
| 函数定义 | `int add(int a, int b) { return a + b; }` | `def add(a, b):` 换行 `return a + b` |
| 无返回值 | `void f()` | 不写 `return`，默认返回 `None` |
| 随机整数 | `rand() % 6 + 1` | `random.randint(1, 6)`（需 `import random`） |
| 空值 | `NULL` / `nullptr` | `None` |

## 附录 B　常见报错信息急救表

Python 的报错信息最后一行是“错误类型 + 说明”，往上找带 `File "..."` 的那一行就是出错的行号，`^` 指向出错位置。

| 报错类型 | 意思 | 常见原因和改法 |
| --- | --- | --- |
| `SyntaxError` | 语法错误 | 漏了冒号、括号没配对、用了中文标点、写成 `else if`、按 C++ 习惯写了 `;` 或 `i++` |
| `IndentationError` | 缩进错误 | 同一块代码缩进不一致；混用了 Tab 和空格；顶层代码前面多了空格 |
| `NameError` | 名字不存在 | 变量名拼错、大小写不对、函数里的变量拿到外面用、忘了 `import random` |
| `TypeError` | 类型不对 | 字符串和数字相加、`len(数字)`、`range("10")`、函数参数个数不对 |
| `ValueError` | 值不对 | `int("abc")`、`int("3.5")`、`remove` 删的元素不存在 |
| `IndexError` | 下标越界 | 访问了 `a[len(a)]`；空列表取 `a[0]` |
| `ZeroDivisionError` | 除以 0 | `a / 0`、`a // 0`、`a % 0` |
| `AttributeError` | 方法名不对 | `append` 拼成 `apend`、对数字调用 `.sort()` |
| `KeyError` | 字典的键不存在 | 取值前先用 `in` 判断，或用 `.get()` |

**三个排查习惯**：① 看报错最后一行；② 看它指出的行号；③ 把那一行和上一行的冒号、括号、引号、缩进逐个检查一遍。

## 附录 C　Python 关键字与命名提醒

- 下面这些词是 Python 的“关键字”，不能拿来当变量名或函数名：
  `False`、`None`、`True`、`and`、`as`、`assert`、`async`、`await`、`break`、`class`、`continue`、`def`、`del`、`elif`、`else`、`except`、`finally`、`for`、`from`、`global`、`if`、`import`、`in`、`is`、`lambda`、`nonlocal`、`not`、`or`、`pass`、`raise`、`return`、`try`、`while`、`with`、`yield`。
- 也不要拿这些自带名字当变量名：`list`、`str`、`int`、`input`、`print`、`sum`、`max`、`min`、`len`、`type`、`random`。
- 命名风格：小写字母加下划线，例如 `player_name`、`max_try`、`treasures`，一眼能看懂是什么。

## 附录 D　小游戏参考代码

> 说明：以下代码仅供家长或孩子在练习后核对，鼓励先自己写，再看参考。第 11、12 课的完整代码已经写在第 11、12 课的“版本 3 / 版本 2”中，这里不再重复。

### D-1　名字打招呼机器人（第 1 课）

```python
name = input("请输入你的名字：")
age = int(input("请输入你的年龄："))
print(f"你好，{name}！很高兴认识你！")
print(f"{name}今年{age}岁，再过3年你{age + 3}岁。")
```

### D-2　猜数字计算器与时间换算（第 2 课）

```python
n = int(input("请输入一个整数："))
print("平方是：", n ** 2)
print("除以 2 的整数结果是：", n // 2)
print("除以 2 的余数是：", n % 2)

total = int(input("请输入总秒数："))
hour = total // 3600
minute = (total % 3600) // 60
second = total % 60
print(f"{hour} 小时 {minute} 分 {second} 秒")
```

### D-3　成绩等级机器人与动物园售票机（第 3 课）

```python
score = int(input("请输入分数："))
if score < 0 or score > 100:
    print("分数不合法")
elif score >= 90:
    print("优秀")
elif score >= 80:
    print("良好")
elif score >= 70:
    print("中等")
elif score >= 60:
    print("及格")
else:
    print("不及格")

height = float(input("请输入身高（米）："))
if height < 1.2:
    print("免票")
elif height <= 1.5:
    print("半价：30 元")
else:
    print("全价：60 元")
```

### D-4　火箭倒计时与密码锁（第 4 课）

```python
i = 10
while i >= 1:
    print(i)
    i -= 1
print("🚀火箭发射！")

while True:
    pwd = input("请输入密码：")
    if pwd == "1234":
        print("解锁成功")
        break
    print("密码错误，请再试一次")
```

### D-5　星星塔与偶数和（第 5 课）

```python
for i in range(1, 6):
    print("*" * i)

total = 0
for i in range(1, 101):
    if i % 2 == 0:
        total += i
print("1～100 中所有偶数的和：", total)      # 2550
```

### D-6　幸运数字、九九乘法表与鸡兔同笼（第 6 课）

```python
for i in range(1, 51):
    if i % 7 == 0 or i % 10 == 7 or i // 10 == 7:
        print(i)

for i in range(1, 10):
    for j in range(1, i + 1):
        print(f"{j}×{i}={i * j}", end="\t")
    print()

for chicken in range(0, 36):
    rabbit = 35 - chicken
    if chicken * 2 + rabbit * 4 == 94:
        print(f"鸡有 {chicken} 只，兔有 {rabbit} 只")
```

### D-7　我的宝藏清单（第 7 课）

```python
treasures = []
while True:
    name = input("请输入宝藏名字（输入 q 结束）：")
    if name == "q":
        break
    treasures.append(name)

print("你的宝箱里有：")
for t in treasures:
    print("-", t)
print("一共有", len(treasures), "件宝藏")
```

### D-8　成绩排行榜（第 8 课）

```python
scores = []
for i in range(5):
    score = int(input(f"请输入第 {i + 1} 个成绩："))
    scores.append(score)

scores.sort(reverse=True)
print("从高到低：", scores)
print("最高分：", max(scores))
print("最低分：", min(scores))
print("平均分：", round(sum(scores) / len(scores), 2))

count = 0
for s in scores:
    if s >= 60:
        count += 1
print("及格人数：", count)
```

### D-9　抽奖机与骰子大战（第 9 课）

```python
import random

names = []
while True:
    name = input("请输入同学名字（输入 q 结束）：")
    if name == "q":
        break
    names.append(name)

if len(names) < 3:
    print("人数不够，无法抽取三人奖")
else:
    winners = random.sample(names, 3)
    prizes = ["一等奖", "二等奖", "三等奖"]
    for i in range(3):
        print(prizes[i], "→", winners[i])

me = random.randint(1, 6)
computer = random.randint(1, 6)
print("你掷出了：", me, "电脑掷出了：", computer)
if me > computer:
    print("你赢了！")
elif me < computer:
    print("你输了！")
else:
    print("平局！")
```

### D-10　抽奖函数与计算器函数（第 10 课）

```python
import random

def draw(names, k):
    return random.sample(names, k)

def calc(a, b, op):
    if op == "+":
        return a + b
    elif op == "-":
        return a - b
    elif op == "*":
        return a * b
    elif op == "/":
        if b == 0:
            return "除数不能是 0"
        return a / b
    else:
        return "不支持这个运算符"

names = ["小明", "小红", "小刚", "小丽", "小美"]
print("抽奖结果：", draw(names, 2))
print("6 / 3 =", calc(6, 3, "/"))
print(calc(6, 0, "/"))
```

## 附录 E　学习打卡表（打印后手写）

| 课次 | 内容 | 学习日期 | 完成 ★ 题 | 完成 ★★ 题 | 家长签字 |
| --- | --- | --- | --- | --- | --- |
| 第 1 课 | 输入输出与变量 |  | ☐ | ☐ |  |
| 第 2 课 | 数字运算与类型转换 |  | ☐ | ☐ |  |
| 第 3 课 | 布尔值与 if 分支 |  | ☐ | ☐ |  |
| 第 4 课 | while 循环 |  | ☐ | ☐ |  |
| 第 5 课 | for 循环与 range |  | ☐ | ☐ |  |
| 第 6 课 | 循环进阶与嵌套 |  | ☐ | ☐ |  |
| 第 7 课 | 列表基础 |  | ☐ | ☐ |  |
| 第 8 课 | 列表进阶 |  | ☐ | ☐ |  |
| 第 9 课 | random 模块 |  | ☐ | ☐ |  |
| 第 10 课 | 自定义函数 |  | ☐ | ☐ |  |
| 第 11 课 | 石头剪刀布 |  | ☐ | ☐ |  |
| 第 12 课 | 数字猜谜（结业） |  | ☐ | ☐ |  |

## 附录 F　转成 Word 与打印建议

**方法一：用 Typora 导出（最简单）**
用 Typora 打开本 `.md` 文件 → `文件 → 导出 → Word (.docx)`，再在 Word 里打开排版、打印。

**方法二：用 pandoc 命令转换**
如果电脑装了 pandoc，在文件所在目录打开终端，执行：

```
pandoc "四年级Python趣味学习计划-C++基础迁移详细讲义版.md" -o "四年级Python趣味学习计划.docx"
```

**Word 排版建议**

1. 纸张 A4，页边距默认（上下左右 2.54 厘米）；
2. 正文：宋体，小四（12 磅），1.5 倍行距；
3. 代码块：Consolas 或 Courier New，小五（9 磅），加浅灰色底纹，段前段后各 3 磅；
4. 一级标题：黑体三号；二级标题：黑体四号；
5. 表格：全表加边框，表头加粗，字号五号；
6. 建议在“第 1 阶段”“第 2 阶段”等大标题前手动插入分页符，每个阶段从新的一页开始，方便按阶段打印；
7. 打卡表（附录 E）可以单独打印一页，贴在书桌前；
8. 如需目录：在 Word 里点击“引用 → 目录 → 自动目录”，标题样式会来自 Markdown 的一级、二级标题。

**打印**：A4 双面打印，整份约 30～40 页（视字号和行距而定）；也可以每次只打印一个阶段（3 课）的页面，学完再打印下一阶段。