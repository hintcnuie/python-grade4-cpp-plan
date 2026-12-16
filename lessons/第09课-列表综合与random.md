# 第 9 课 列表综合与 random 模块

> 所属阶段：第 入门迁移（第 1～3 课） 阶段 ｜ 建议课时：40 分钟 ｜ 对应 C++：rand() 随机数 ｜ 小游戏：班级抽奖机

## 一、教师讲话稿

> 使用提示：可直接照读；括号里是动作或场景提示，不必念出来；粗体的句子可以放慢语速、重复一遍。

（手里拿着一个骰子，摇得哗啦响。）

同学们，今天我们的教室里来了一位新朋友，它最喜欢的事就是——摇骰子！它的名字叫 random。

以前我们的程序特别老实：输入 5，永远输出 5；运行一百遍，结果一模一样。今天加一个 import random，程序立刻有了惊喜。import 是啥？就是“把工具箱请进教室”。你写一句 import random，random 这个工具箱就放在桌上了，里面什么都有：骰子、签筒、洗牌机……

第一个工具：random.randint(1, 6)。掷一个 1 到 6 的整数，就相当于掷骰子。注意！randint 的两个端点都能取到，1 和 6 都有可能。它和 range 正好相反：range 是包头不包尾，randint 是两头都包。你们可以把它俩当成性格相反的表兄弟，一个说“最后一个不算”，一个说“两个都要”。

第二个工具：random.choice(names)。从列表里随机挑一个，就像把名字写成纸条放盒子里，抓一个出来。注意，名单得是列表，里面有几个就抽几个中的一个。

第三个工具：random.shuffle(names)。洗牌！把列表的顺序打乱，就像打扑克之前哗啦哗啦洗一遍。但是注意，shuffle 是原地洗牌，直接改你的列表，它不还给你一副新牌，返回值是 None。别写 names = random.shuffle(names)，那你就只剩 None 了。正确写法就是 random.shuffle(names)，洗完之后再用。

第四个工具：random.sample(names, 2)。从名单里不重复地抽 2 个，得到一个新列表。什么时候用？抽一等奖、二等奖、三等奖，一个人不能中两次奖呀！用 choice 循环抽三次，可能抽到同一个；用 sample 一次抽两个，保证不重复。当然，也可以先 shuffle 再取前三个，效果一样，看你想用哪招。

随机数有什么好玩的？我们来做“骰子大战”：你和电脑各掷一个，谁大谁赢，一样大平局。简单吧？但你要知道，电脑每次运行结果都不一样，所以这个游戏可以一直玩，永远不知道下一次谁赢。

再来一个“班级抽奖机”：输入班里同学的名字，输入 q 结束，然后随机抽三个人，分别是一等奖、二等奖、三等奖。这里有个细节：如果名单不到三个人怎么办？要提醒“人数不够”。这就是我们之前学的 if 和 len 在帮忙，你看，旧知识又派上用场了。

最后提醒：import random 要写在程序最上面。每次用之前写一次就够了，不用每行都 import。还有，别把 random 当变量名，不然工具箱就被你装进自己口袋，别人找不到了。

今天回去，你可以给爸妈表演一个“电子骰子”：按一下，出个点数；再按一下，出个不一样的点数。他们一定会觉得，哎呀，这孩子会变魔术了！

下节课，我们学一个大本事——把代码打包！到那时候，你的程序就不是几行小把戏了，而是有组织、有纪律的“正规军”！

## 二、课堂流程

| 时间 | 环节 | 内容 |
| --- | --- | --- |
| 0～3 分钟 | 热身 | 为什么程序每次都输出一样？怎么让它有惊喜 |
| 3～10 分钟 | 讲解 | import random；randint / choice / shuffle / sample；与 range 对比 |
| 10～25 分钟 | 敲代码 | 骰子大战；班级抽奖机 |
| 25～35 分钟 | 闯关 | 完成 ★★★4 抽奖升级版 |
| 35～40 分钟 | 复盘 | shuffle 是原地洗牌，返回值是 None |

## 三、本课讲义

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

## 四、参考代码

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

---

**导航**：[返回每日学习计划](../学习计划.md) ｜ 上一课：[第 8 课](第08课-列表进阶.md) ｜ 下一课：[第 10 课](第10课-自定义函数.md)
