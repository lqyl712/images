[TOC]

# AI应用全栈（Python）核心笔记

> 本文按**知识点**组织，不按课时划分。所有语法均可在 Python 3.10+ 直接运行。

---

# 一、变量与数据类型

任何程序都由数据和对数据的操作构成。本章先弄清「数据有哪些形态」（字面量、类型），再弄清「数据怎么存」（变量、标识符），最后是「数据怎么进出程序」（输入输出）。

## 1.1 字面量

程序中**直接书写的固定值**（数据）就叫字面量。

| 类型 | 名称 | 写法示例 |
|---|---|---|
| int | 整数 | `10`、`-30`、`0` |
| float | 浮点数/小数 | `8.5`、`3.14`、`-3.5` |
| str | 字符串 | `"人生苦短，我用Python"` |
| bool | 布尔 | `True`、`False` |
| NoneType | 空值 | `None`（只有一个值） |

**易错点：**
- `True` / `False` 首字母必须大写，`true`、`false` 会报错（那是变量名）。
- 布尔本质是数字：`True + 1 == 2`，`False + 1 == 1`。
- `"10010"` 与 `10010`、`"True"` 与 `True` 含义完全不同（前者是字符串）。

## 1.2 变量

**定义格式：** `变量名 = 数据值`（`=` 是赋值，把右边赋给左边，不是"等于"）

```python
name = "张益达"
age = 18
age = 22            # 重新赋值会覆盖旧值
is_single = True
```

**三条规则：**
1. 一个变量只能存一个值，**必须先赋值才能用**（没值可写 `None`）。
2. 一条语句可定义多个变量：`a, b = 1, "Python"`（不推荐）。
3. Python 是**动态类型**语言，变量可随时改成别的类型。

**交换两个变量的值：**

```python
temp = a; a = b; b = temp
# Python 更简洁的写法
a, b = b, a
```

## 1.3 标识符

变量、函数、类的名字统称标识符。

**规则（必须遵守）：**
- 只能是字母、数字、下划线
- 不能以数字开头（`6num` 错，`num1`、`nu6m` 对）
- 不能用关键字：`True/False/None/and/or/if/elif/else/for/while` 等
- **严格区分大小写**：`age`、`Age`、`AGE` 是三个不同的名字

**规范（建议）：** 见名知意 + 多单词用下划线（蛇形命名）：`update_time`、`my_name`。

## 1.4 数据类型的查看与转换

字面量的五种类型见 [1.1 字面量](#11-字面量)。本节关注**怎么查类型**和**怎么转类型**。

```python
type(10)                 # <class 'int'>
type(5.2)                # <class 'float'>
isinstance(num, float)   # True / False
```

> **变量本身没有类型**，`type(变量)` 得到的是变量里**数据**的类型。

**类型转换：** `int(x)`、`float(x)`、`str(x)`、`bool(x)`

## 1.5 输入与输出

```python
name = input("请输入姓名：")          # 阻塞，等待键盘输入
age = int(input("请输入年龄："))       # 必须转换才能运算
print(name, age)                     # print 多值用逗号隔开
```

> **无论输入什么，`input()` 拿到的永远是字符串**，要运算必须 `int()` / `float()` 转换。

---

# 二、运算符

运算符是数据之间的「动作」。按操作方式分四类：算术、赋值、比较、逻辑，其中**比较和逻辑运算符是后面流程控制的基础**。

## 2.1 算术运算符

| 运算符 | 含义 | 示例 |
|---|---|---|
| `+` `-` `*` | 加减乘 | `5 + 2` → 7 |
| `/` | 除法（结果必为小数） | `5 / 2` → 2.5 |
| `//` | 整除 | `5 // 2` → 2 |
| `%` | 取余/求模 | `5 % 2` → 1 |
| `**` | 幂指数 | `5 ** 2` → 25 |

> 浮点数精度陷阱：`0.7 + 0.1` 结果是 `0.7999999999999999`（二进制无法精确表示小数）。

## 2.2 赋值运算符

`=`、`+=`、`-=`、`*=`、`/=`、`//=`、`%=`、`**=`

```python
num = 85
num += 10      # 等价 num = num + 10 → 95
num //= 10     # → 9.0
```

## 2.3 比较运算符

`==`、`!=`、`>`、`>=`、`<`、`<=`，结果一定是 `True` / `False`。

```python
print(10 == 20)      # False
print("10" == 10)    # False，类型不同
```

## 2.4 逻辑运算符

| 运算符 | 含义 | 规则 |
|---|---|---|
| `and` | 并且 | 全 True 才 True（一假则假） |
| `or` | 或者 | 有 True 就 True（一真则真） |
| `not` | 取反 | True→False |

```python
num = int(input("请输入一个整数："))
print(10 <= num <= 20)               # Python 支持链式比较
print(num < 10 or num > 20)          # 不在 10-20 之间
```

---

# 三、流程控制

默认情况下代码从上往下逐行执行。要让程序「分情况做事」或「重复做事」，就需要流程控制：**条件判断（if / match）** 和 **循环（while / for）**。

## 3.1 Debug

- **Bug**：程序中隐藏的问题或漏洞。
- **Debug**：控制代码从断点开始一行一行执行，观察变量变化。
- 步骤：① 在代码行左侧点击打**断点** → ② 用 Debug 方式启动 → ③ 单步执行看变量值。

## 3.2 条件判断

> Python 用**缩进**表示代码归属，同一个 if 代码块缩进量必须一致（Tab 会被 PyCharm 转空格）。

### 3.2.1 if

```python
if 要判断的条件:
    条件成立时执行的操作
```

### 3.2.2 if...else

```python
if 条件:
    成立时执行
else:
    不成立时执行
```

### 3.2.3 if...elif...else（多分支）

```python
if num > 0:
    print(f"{num} 是正数")
elif num < 0:
    print(f"{num} 是负数")
else:
    print(f"{num} 是0")
```

- `elif` 必须在 `if` 之后，可 0 个或多个；`else` 可有可无。
- **从上往下判断，命中第一个条件后，后面的条件不再判断**。

### 3.2.4 嵌套 if

```python
if a + b > c and a + c > b and b + c > a:   # 先判断能否构成三角形
    if a == b == c:
        print("等边三角形")
    elif a == b or b == c or a == c:
        print("等腰三角形")
    else:
        print("普通三角形")
else:
    print("不能构成三角形")
```

> Python 没有真正的多行注释，`"""..."""` 本质是多行字符串。

## 3.3 模式匹配 match...case

适合**对同一个变量做多个固定值的等值判断**（替代一长串 `if day == "1"`）。

```python
match 表达式:
    case 值1:
        操作1
    case 值4 | 值5 | 值6:      # | 表示"或"
        操作2
    case _:                    # 兜底，前面都没匹配上
        操作3
```

**带守卫条件：**

```python
match op:
    case "+":
        print(num1 + num2)
    case "/" if num2 != 0:      # 必须同时满足匹配和 if 条件
        print(num1 / num2)
    case _:
        print("运算符不正确")
```

> **选择依据：** 固定值多分支 → `match`；范围比较、复杂组合条件 → `if`。

## 3.4 循环

循环用于**重复执行某段逻辑**。Python 提供两种：`while` 靠条件控制（次数未知），`for` 靠数据集控制（次数已知）。

### 3.4.1 while

```python
while 条件表达式:
    循环体
else:
    条件为 False、循环正常结束时执行
```

```python
i = 0
while i < 10:
    print("人生苦短，我用python！")
    i += 1          # 忘了这句就是死循环
```

### 3.4.2 for + range

for 用于**遍历已知数据集**或已知次数循环。

```python
for 元素 in 待处理数据集:
    循环体
else:
    循环正常结束时执行
```

**range 三种用法：**

| 写法 | 含义 | 示例结果 |
|---|---|---|
| `range(end)` | 0 到 end（不含 end） | `range(5)` → 0,1,2,3,4 |
| `range(start, end)` | start 到 end（不含 end） | `range(2,8)` → 2..7 |
| `range(start, end, step)` | 带步长，step 可为负 | `range(10,1,-2)` → 10,8,6,4,2 |

### 3.4.3 continue / break / else（重点）

| 关键字 | 作用 |
|---|---|
| `continue` | 跳过本次循环，直接进入下一次 |
| `break` | 立即结束整个循环（异常结束） |
| `else` | **循环正常结束才执行**；遇到 break 则不执行 |

```python
for i in range(1, 6):
    if i == 3:
        break            # 异常结束，下面的 else 不执行
    print(i)
else:
    print("循环正常结束")
```

### 3.4.4 嵌套循环

外层循环执行一次，内层循环要完整跑一圈（像分针走一格、秒针走一圈）。

```python
# 99 乘法表：外层控制行，内层控制列
for i in range(1, 10):
    for j in range(1, i + 1):
        print(f"{j} * {i} = {i*j}", end="\t")
    print()              # 内层跑完换行
```

> `print(x, end="")` 的 `end` 参数指定结尾字符，默认 `\n`（换行），改成其他值即可不换行。

## 3.5 经典案例

两个把「条件判断 + 循环 + 输入校验」串起来的完整练习，覆盖实际开发中最高频的两种控制结构组合。

### 3.5.1 登录（5 次机会 + 非空校验 + else 兜底）

```python
for i in range(5, 0, -1):
    username = input("请输入用户名：")
    password = input("请输入密码：")
    if username == "" or password == "":
        print(f"用户名或密码不能为空，你还有{i-1}次机会")
        continue
    if (username == "admin" and password == "666888") or \
       (username == "zhangsan" and password == "123456"):
        print("恭喜你，登录成功！")
        break
    else:
        print(f"用户名或密码错误，你还有{i-1}次机会")
else:
    print("请30分钟后再试！")     # 5 次用完（没 break）才执行
```

### 3.5.2 猜数字（死循环 + break）

```python
import random
random_num = random.randint(1, 100)      # 包前包后

while True:
    num = int(input("请输入您所猜的数字: "))
    if random_num > num:
        print("猜小了，请重猜~")
    elif random_num < num:
        print("猜大了，请重猜~")
    else:
        print("恭喜您猜对了 ~")
        break
```

---

# 四、数据容器

一个变量只能存一项数据。要批量存数据，就要用**容器**。Python 有五类：列表、字符串、元组、集合、字典，差别在于「是否可变、是否有序、是否可重复、是否支持索引和切片」。

## 4.1 五类容器总览

一个变量只能存一项数据；要批量存数据，就用**容器**。容器中的每个数据叫**元素**，元素可以是任意类型。

| 容器 | 可变 | 有序 | 可重复 | 索引 | 切片 | 典型场景 |
|---|---|---|---|---|---|---|
| list 列表 | ✅ | ✅ | ✅ | ✅ | ✅ | 有序可重复数据 |
| str 字符串 | ❌ | ✅ | ✅ | ✅ | ✅ | 文本处理 |
| tuple 元组 | ❌ | ✅ | ✅ | ✅ | ✅ | 固定不变的记录 |
| set 集合 | ✅ | ❌ | ❌ | ❌ | ❌ | 去重 |
| dict 字典 | ✅ | ✅(3.7+) | key 不重复 | ❌ | ❌ | 键值对数据 |

> **序列类型**：str、list、tuple、range() —— 有序、可索引、可切片。

## 4.2 列表（list）

**特点：可变、有序、可重复、有索引。** 可以存不同类型的数据。

```python
my_list = [10, 20, "hello", True, 20]   # 可混合类型、可重复
empty = []                              # 空列表
```

### 4.2.1 基本操作

| 操作 | 语法 | 说明 |
|---|---|---|
| 获取 | `列表名[索引]` | 正索引从 0 开始，负索引从 -1 开始 |
| 修改 | `列表名[索引] = 新值` | 直接赋值 |
| 删除 | `del 列表名[索引]` | 按索引删 |
| 遍历 | `for 变量 in 容器名:` | 快捷：容器名.for + 回车 |
| 带索引遍历 | `for i, v in enumerate(列表):` | i 是索引，v 是值 |

```python
my_list = [10, 20, "hello", True, 20]
print(my_list[2])       # hello
print(my_list[-3])      # hello（负索引从后往前）
# my_list[5]            # IndexError 索引越界

my_list[2] = "我爱中国"
del my_list[-2]
for i, v in enumerate(my_list):
    print(i, v)
```

### 4.2.2 切片（重点）

**语法：** `序列[开始索引:结束索引:步长]`

- **包左不包右**：不包含结束索引对应的元素。
- 开始索引省略默认 0；结束索引省略默认到末尾；步长省略默认 1。
- **切片技巧**：索引和步长都可正可负；**步长为正向右找，步长为负向左找；方向相反则结果为空**。

```python
s = ["a", "b", "c", "d", "e", "f", "g", "h"]
s[1:3]      # ['b', 'c']
s[:5]       # ['a', 'b', 'c', 'd', 'e']
s[3:]       # ['d', 'e', 'f', 'g', 'h']
s[1:5:2]    # ['b', 'd']
s[-6:-2]    # ['c', 'd', 'e', 'f']
s[-1:-5:-1] # ['h', 'g', 'f', 'e']
s[-6:-2:-1] # []  方向相反，无数据
s[:]        # 整个列表
s[::-1]     # 反转
s[::-3]     # ['h', 'e', 'b']
```

### 4.2.3 常用方法

| 方法 | 作用 |
|---|---|
| `append(x)` | 尾部追加元素 |
| `insert(i, x)` | 在索引 i **之前**插入 |
| `remove(x)` | 移除**第一个**匹配到的值（不存在报错） |
| `pop(i)` | 删除并返回索引 i 的元素；不传默认删最后一个 |
| `sort(reverse=False)` | 排序（元素类型需一致）；`reverse=True` 降序 |
| `reverse()` | 反转元素顺序 |

> 记忆：**append 加尾、insert 前插、remove 按值、pop 按索引。**

### 4.2.4 内置函数

`min()` 最小值、`max()` 最大值、`sum()` 求和、`len()` 元素个数、`x in 列表` 判断存在。

```python
# 合并两个列表并去重
a = [19, 23, 54, 64, 123, 54]
b = [55, 80, 72, 123, 54, 29]
merged = a + b
new_list = []
for num in merged:
    if num not in new_list:
        new_list.append(num)
```

### 4.2.5 列表推导式（重点）

**语法：**

```python
[要插入的值 for 变量 in 可迭代对象]
[要插入的值 for 变量 in 可迭代对象 if 条件]
```

```python
# 1~20 的平方
squares = [n ** 2 for n in range(1, 21)]

# 提取偶数并平方
nums = [9, 20, 15, 6, 8, 21, 10]
evens_sq = [n ** 2 for n in nums if n % 2 == 0]
```

> **可迭代对象**：能被 for 一个个往外拿元素的对象 —— 列表、字符串、元组、range()、集合、字典等。

## 4.3 字符串（str）

**特点：不可变、有序、可重复、有索引。** 字符串是字符的容器。

```python
s = "Hello-Python"
s[0]        # 'H'
s[-12]      # 'H'
s[0:5]      # 'Hello'
s[-6:]      # 'Python'
s[::-1]     # 'nohtyP-olleH'（反转）

# s[0] = "h"   # TypeError 字符串不可变
# del s[0]     # TypeError 不能删除元素
```

### 4.3.1 定义

```python
s1 = 'hello'        # 单引号
s2 = "hello"        # 双引号（与单引号等效）
s3 = """多行
字符串"""            # 三引号：保留换行和缩进
```

**转义字符：**

| 转义符 | 含义 |
|---|---|
| `\'` | 单引号本身 |
| `\"` | 双引号本身 |
| `\n` | 换行 |
| `\t` | 制表符（Tab） |

字符串里本身有 `'` 时，外层用 `"` 包；反之亦然。也可以用转义符。

### 4.3.2 拼接

```python
s1 = "我爱" + "中国"
s2 = "我爱" "中国"          # 两个字面量可直接省略 + 号
s3 = s1 + str(666)         # 非字符串必须先用 str() 转换
# s1 + 666  →  报错
```

### 4.3.3 格式化（重点）

```python
name, age, height = "张益达", 22, 1.82

# 方式一：% 占位符（%s 字符串 / %d 整数 / %f 浮点）
print("姓名：%s，年龄%d岁，身高%.1f米！" % (name, age, height))

# 方式二：f-string 【推荐】
print(f"姓名：{name}，年龄{age}岁，身高{height:.3f}米！")
```

- 占位符个数必须和后面变量个数一致；`%.nf` 保留 n 位小数（四舍五入）。
- f-string 的 `{}` 里可以放任意表达式：`f"{a + b}"`、`f"{num:.2f}"`。

### 4.3.4 常用方法

| 方法 | 作用 |
|---|---|
| `find(sub)` | 查找子串**第一次**出现的索引，找不到返回 **-1** |
| `count(sub)` | 统计子串出现次数 |
| `upper()` / `lower()` | 转大写 / 转小写 |
| `split(sep)` | 按分隔符切割成**列表** |
| `strip()` | 去除两端空白（或指定字符） |
| `replace(old, new[, count])` | 替换子串，可指定替换次数 |
| `startswith(x)` / `endswith(x)` | 判断开头 / 结尾，返回布尔值 |

> **字符串不可变**：所有"修改"类方法都**返回新字符串**，原字符串不变。

### 4.3.5 in 运算符

```python
"." in "abc@def.com"      # True  判断子串是否存在
"x" not in "abc"          # True

# 邮箱校验：恰好一个 @ 且至少一个 .
email = input("请输入邮箱: ")
if email.count("@") == 1 and "." in email:
    print("邮箱格式正确")
else:
    print("邮箱格式错误")
```

## 4.4 元组（tuple）

**特点：不可变、有序、可重复、有索引（支持切片）。** 定义后不能修改。

```python
t1 = (10, 20, 30, 20, 40)
t2 = ()          # 空元组
t3 = tuple()     # 空元组

t4 = (100)       # ⚠️ 这是 int！括号只是改变优先级
t5 = (100,)      # ✅ 单元素元组必须带逗号
```

> **口诀：逗号才是元组的灵魂，括号只是礼貌的装饰。** `t = 100,` 和 `t = 100, 200` 都是元组。

### 4.4.1 常用方法

只有两个：`count(x)` 统计出现次数、`index(x)` 第一次出现的索引（不存在报错）。

### 4.4.2 组包与解包（重点）

- **组包 Packing**：把多个值合并到一个容器。
- **解包 Unpacking**：把容器拆成独立元素，分别赋给多个变量。

```python
t1 = 10, 20, 30, 40, 50          # 组包 → 元组

a, b, c, d, e = t1               # 基础解包
x, *y = t1                       # 扩展解包：x=10, y=[20, 30, 40, 50]（列表）
first, *mid, last = t1           # 首尾固定，中间收集

list1 = list(t1)                 # 转列表
list2 = [*t1]                    # 解包后放入列表
```

**交换变量（本质是组包+解包）：**

```python
a, b = 10, 20
a, b = b, a                      # 先组包成元组 (20,10)，再解包赋值

a, b, c = 100, 200, 300
c, a, b = a, b, c                # 三者轮换
```

### 4.4.3 典型用法：遍历二维元组

```python
students = (
    ("S001", "王林", 85, 92, 78),
    ("S002", "李慕婉", 92, 88, 95),
)

for sid, name, *scores in students:      # 解包，剩余成绩收集为列表
    print(f"{sid} {name} 总分{sum(scores)} 平均{sum(scores)/len(scores):.1f}")

# 推导式取某一列
chinese = [stu[2] for stu in students]
```

## 4.5 集合（set）

**特点：可变、无序、不重复、无索引（不支持切片）。** 用于**去重**。

```python
s1 = {"C", "D", "X", "T"}      # 自动去重
s2 = set()                     # 空集合 ✅
# s3 = {}                      # ⚠️ 这是空字典，不是空集合
```

### 4.5.1 常用方法

| 方法 | 作用 |
|---|---|
| `add(x)` | 添加元素 |
| `remove(x)` | 移除指定元素（不存在**报错**） |
| `pop()` | **随机**删除一个元素并返回 |
| `clear()` | 清空 |
| `difference(s)` / `s1 - s2` | 差集：在 s1 不在 s2 |
| `union(s)` / `s1 \| s2` | 并集：合并去重 |
| `intersection(s)` / `s1 & s2` | 交集：两者都有 |

```python
s3 = {'a', 'b', "c", "d", "e"}
s4 = {"c", "d", "e", "f", 'g'}

s3 - s4      # {'a', 'b'}      差集
s3 | s4      # a~g 全部        并集
s3 & s4      # {'c', 'd', 'e'} 交集

# 两个列表合并去重
n1 = [19, 23, 54, 123]
n2 = [55, 80, 123, 54]
uniq = list({*n1, *n2})          # 解包进集合去重，再转回列表
```

### 4.5.2 集合推导式

```python
s = {x for x in range(10) if x % 2 == 0}
# 从足球里找选了足球但没选篮球的
s3 = {name for name in football_set if name not in basketball_set}
```

## 4.6 字典（dict）

**特点：键值对存储、可变、有序(3.7+)、key 不重复、无索引。**

```python
dict1 = {"王林": 670, "李慕婉": 608, "许立国": 580}
dict2 = {}          # 空字典
dict3 = dict()      # 空字典
```

**两条铁律：**

1. **key 必须不可变**（str / int / float / bool / tuple），**不能是 list、set、dict**。
2. **key 不允许重复**，重复定义时**后面的覆盖前面的**。

### 4.6.1 增删改查

| 类型 | 操作 | 说明 |
|---|---|---|
| 添加 | `d[key] = value` | key 不存在 → 新增 |
| 修改 | `d[key] = value` | key 已存在 → 修改 |
| 查询 | `d[key]` | key 不存在 → **KeyError** |
| 查询 | `d.get(key)` | key 不存在 → 返回 **None**，不报错 ✅ |
| 查询 | `d.keys()` / `d.values()` / `d.items()` | 所有键 / 值 / 键值对 |
| 删除 | `d.pop(key)` | 删除并**返回**对应 value |
| 删除 | `del d[key]` | 直接删除键值对 |

### 4.6.2 遍历（三种写法）

```python
my_dict = {"王林": 670, "李慕婉": 608}

# 1. 遍历 key（默认就是遍历 key）
for key in my_dict:
    print(key, my_dict[key])

# 2. 遍历 key-value
for key, value in my_dict.items():      # items() 返回元组，可解包
    print(key, value)

# 3. 只要 value
for v in my_dict.values():
    print(v)
```

### 4.6.3 数据容器选型

| 需求 | 选择 |
|---|---|
| 有序、可修改、可重复 | list |
| 文本 | str |
| 固定不变的记录 | tuple |
| 去重 | set |
| 键值对（按名字查信息） | dict |

**最常用：list、str、dict。**

---

# 五、函数

函数是**组织好的、可重复使用的代码片段**。本章从「怎么定义和调用」讲到「参数怎么传、返回值怎么给」，再到作用域、匿名函数、递归等进阶话题。

## 5.1 函数基础

`print()`、`input()`、`int()` 都是 Python 内置好的函数，直接调用即可；本节学习如何**自己定义**函数。

### 5.1.1 定义与调用

```python
def 函数名(形参列表):
    函数体
    return 返回值

函数名(实参)
```

```python
def say_hello():
    print("大家好!")

say_hello()
```

**三条注意：**

- **先定义，后调用**（定义时不执行，调用时才执行）。
- 函数体靠**缩进**表示归属。
- 参数列表、return 都可以没有，由需求决定。

### 5.1.2 参数与返回值

- **形参**：定义时括号里的参数，只在函数内可用（局部变量）。
- **实参**：调用时实际传入的参数。

```python
def circle_area(r):
    return 3.14 * r ** 2

def rectangle_perimeter_area(l, w):
    return (l + w) * 2, l * w        # 多返回值 → 自动封装成元组

perimeter, area = rectangle_perimeter_area(10, 5)   # 解包接收
```

> **return 只负责返回，不负责打印**；要输出需配合 `print()`。
> **多返回值本质是元组**，可以用解包接收。

### 5.1.3 函数说明文档（Docstring）

写在函数第一行，用三引号包裹，用于说明功能、参数、返回值。

```python
def rectangle_area(l, w):
    """
    根据长和宽计算长方形面积
    :param l: 长度
    :param w: 宽度
    :return: 长方形面积
    """
    return l * w
```

> PyCharm 中鼠标悬浮函数即可看到文档；**团队项目务必写。**

### 5.1.4 嵌套调用

函数 A 里调用函数 B。调用遵循**栈结构 LIFO（后进先出）**。

```python
def a():
    print("a before")
    b()
    print("a after")

def b():
    print("b before")
    c()
    print("b after")

def c():
    print("c")

a()
# 输出：a before → b before → c → b after → a after
```

## 5.2 变量作用域

| 类型 | 定义位置 | 可见范围 |
|---|---|---|
| **全局变量** | 函数、推导式**之外** | 整个文件（含函数内） |
| **局部变量** | 函数、推导式**之内** | 仅该函数内部（结束后销毁） |

**查找优先级：先当前作用域，找不到再到上一层。**

```python
tax_rate = 0.05          # 全局变量

def cal_tax(total_price):
    # tax_rate = 0.08    # 若在这里定义，就是新的局部变量，会"遮蔽"同名的全局变量
    global tax_rate      # 声明要操作的是全局变量
    tax_rate = 0.08      # 修改全局变量的值
    return total_price * tax_rate
```

**注意：**

- `global` 必须**先声明，再使用**。
- **尽量避免**在函数里改全局变量（难维护、难调试），优先用参数和返回值传数据。
- global 适合：程序状态、配置、计数器。

## 5.3 参数详解

参数是函数与外界交换数据的主要通道。本节覆盖四种形态：位置/关键字传参、默认参数、不定长参数、以及「参数本身是函数」。

### 5.3.1 传参方式

| 方式 | 形式 | 特点 |
|---|---|---|
| **位置参数** | `f("张益达", 20, "男")` | 顺序必须与定义一致 |
| **关键字参数** | `f(age=20, name="张伟")` | 顺序无关，可读性强 |

**混用规则：关键字参数必须写在位置参数之后。**

```python
def reg_stu(name, age, gender, city):
    return {"name": name, "age": age, "gender": gender, "city": city}

reg_stu("张益达", 20, "男", "武汉")                       # 位置参数
reg_stu(age=20, name="张伟", city="武汉", gender="男")    # 关键字参数
reg_stu("张大炮", 23, city="武汉", gender="男")           # 混用：位置在前
# reg_stu(name="张大炮", 23, "男", "武汉")                 # ❌ 报错
```

> **选择：** 参数少（≤3 个）且类型不同 → 位置参数；参数多、类型相同或易混淆 → 关键字参数。

### 5.3.2 默认参数

为参数提供默认值，调用时可省略。

```python
def reg_stu(name, age, gender, city="武汉"):
    return {"name": name, "age": age, "gender": gender, "city": city}

reg_stu("张益达", 22, "男")            # city 用默认值"武汉"
reg_stu("张伟", 22, "男", "北京")       # 传了就用传进来的值
```

**注意：默认参数必须放在没有默认值的参数后面。**

```python
def f(name, age, gender="男", city="武汉"):   # ✅ 多个默认参数可以
    ...

# def f(name, age=0, gender, city="武汉"):    # ❌ 报错
```

### 5.3.3 不定长参数（重点）

参数个数不确定（0 个或多个）时使用。

| 写法 | 收集方式 | 类型 | 场景 |
|---|---|---|---|
| `*args` | 所有**位置参数** | **元组 tuple** | 数量不确定的**数据** |
| `**kwargs` | 所有**关键字参数** | **字典 dict** | 数量不确定的**选项** |

> `args` / `kwargs` 只是**约定俗成的名字**，不是关键字，可以叫 `*data` / `**options`。

```python
# ============================================================================
# 练习1：智能数据筛选器
# ============================================================================
# 题目描述：
#   请设计一个通用数据筛选函数 filter_data，要求功能如下：
#   1. 通过 *args 接收任意数量的数值数据
#   2. 通过 **kwargs 接收筛选配置，支持的配置项包括：
#      - threshold：阈值，只保留大于等于该值的数据（默认：无阈值）
#      - top_n：只保留前N个（默认：全部保留）
#      - unique：是否去重（默认 False）
#      - sort_order：排序方式，"asc" 升序 / "desc" 降序（默认 "asc"）
#   3. 为所有函数添加完整的类型注解
#
#   测试：
#     filter_data(5,2,9,1,7,3,8,2,9,4, threshold=5, unique=True, sort_order="desc")
#       → [9, 8, 7, 5]
#     filter_data(3,5,1,8,6, top_n=3)
#       → [1, 3, 5]
# ============================================================================

def filter_data(*args:int|float|str,**kwargs) -> list[int]:
    """
    智能数据筛选器
    :param args:    任意数量的数值数据
    :param kwargs:  筛选配置，支持：
        - threshold:  阈值，只保留 >= 该值的数据（默认 None，不筛）
        - top_n:      只保留前 N 个（默认 None，全部保留）
        - unique:     是否去重（默认 False）
        - sort_order: 排序方式，"asc"/"desc"（默认 "asc"）
    :return:        筛选后的列表
        """
    threshold = kwargs.get("threshold")          # None 表示不筛
    top_n = kwargs.get("top_n")                  # None 表示全保留
    unique = kwargs.get("unique", False)
    sort_order = kwargs.get("sort_order", "asc")

    data = list(args)

    #阈值，只保留 >= 该值的数据
    if threshold is not None:
        data = [x for x in data if x >= threshold]

    #去重
    if unique:
        data = list(set(data))
        
    #排序
    data.sort(reverse=(sort_order == "desc"))

    #只保留前 N 个
    if top_n is not None:
        data = data[:top_n]
    return data

print(filter_data(5,2,9,1,7,3,8,2,9,4, threshold=5, unique=True, sort_order="desc"))
#       → [9, 8, 7, 5]
print(filter_data(3,5,1,8,6, top_n=3))
#       → [1, 3, 5]
```

### 5.3.4 参数可以是函数

函数也能作为参数传入（**高阶函数**的基础）。

```python
def add(x, y):      return x + y
def subtract(x, y): return x - y
def multiply(x, y): return x * y

def calc(x, y, oper):       # oper 是一个函数
    return oper(x, y)

print(calc(10, 20, multiply))   # 200
```

### 5.3.5 参数分隔符（了解）

```python
def f(name, age, /, gender, city):    # / 之前必须用位置参数
def f(name, age, *, gender, city):    # * 之后必须用关键字参数
```

> 实际开发中**不要滥用**，了解即可。

## 5.4 匿名函数 lambda

**语法：** `lambda 参数列表: 表达式`

- 自动把**表达式的结果**作为返回值。
- 只能是**单行表达式**，不能写多行逻辑。

```python
say_hello = lambda: print('我爱中国')
add = lambda x, y: x + y

say_hello()
print(add(100, 200))     # 300
```

### 5.4.1 典型场景：自定义排序

```python
data = ["C++", "C", "python", "jack", "PHP", "Java", "Go", "JavaScript", "Rust"]

data.sort(key=lambda s: len(s))                   # 按字符个数升序
data.sort(key=lambda s: len(s), reverse=True)     # 降序
```

> `sort(key=函数)` 会按**函数的返回值**排序。
> **命名函数 vs 匿名函数**：逻辑简单、只用一次（如作为参数）→ lambda；逻辑复杂、多处复用、需要文档 → def。

## 5.5 递归

**递归：函数自己调用自己。先层层递进，再逐层回归 —— 必须要有终结点，否则死循环。**

```python
# 计算 n 的阶乘：f(n) = n * f(n-1)，f(1) = 1
def jc(n):
    if n == 1:          # 终结点
        return 1
    else:
        return n * jc(n - 1)

print(jc(10))
```

---

# 六、类型注解（Type Hints）

为变量、函数参数、返回值标注类型，**让 IDE 在开发阶段给出提示和警告**。

## 6.1 变量注解

```python
a: int | float = 695
score: float = 98.5
hobby: str = "Python"
flag: bool = True
pic: None = None

names: list[str] = ["A", "C", "E"]
names2: list[str | int] = ["A", "C", "E", 100]
phones: set[str] = {"13309091111"}
options: dict[str, int] = {"count": 0, "total": 0}

goods: tuple[str, int, int] = ("手机", 5999, 1)          # 固定长度，逐位标注
goods2: tuple[str | int, ...] = ("手机", 5999, 1, 100)   # ... 表示长度不定
```

## 6.2 函数注解

**语法：** `def f(参数: 类型) -> 返回值类型:`

```python
def calc_capital_letter(s: str) -> int:
    """计算大写字母的个数并返回"""
    count = 0
    for ch in s:
        if ch.isupper():
            count += 1
    return count

def calc_order_cost(*args: tuple[str, float, int],
                    coupon: int | float = 0,
                    score: int = 0,
                    express: float = 0.0) -> float:
    ...
```

> ⚠️ **Python 是动态类型语言，类型注解只是提示，不是强制约束！**
> **类型推断**：直接赋值、变量运算、推导式等场景，解释器会自动推断，无需再标注。

---

# 七、模块与包

把常用功能封装成函数后，还需要能**跨文件复用**。模块（.py 文件）解决单文件复用，包（文件夹 + `__init__.py`）解决多模块的组织管理。

## 7.1 模块

**一个 .py 文件就是一个模块**（模块名 = 文件名）。模块是 Python 程序的基本组织单位。

内置模块举例：`math` 数学、`random` 随机数、`os` 操作系统、`sys` 系统参数、`datetime` 日期时间、`re` 正则、`csv` 文件。

## 7.2 导入模块（五种形式）

| 导入形式 | 代码 | 调用方式 |
|---|---|---|
| 导入模块 | `import random, os` | `random.randint(1, 20)` |
| 起别名 | `import random as rd` | `rd.randint(1, 20)` |
| 导入功能 | `from random import randint, choice` | `randint(1, 20)` |
| 功能起别名 | `from random import randint as rint` | `rint(1, 20)` |
| 导入全部 | `from random import *` | `randint(1, 20)` |

> ⚠️ 一旦起了别名，**必须用别名**调用，原名字不可用。

## 7.3 自定义模块

```python
# my.py
NAME = "黑马程序员"          # 常量：全大写
ADDRESS = "光谷电子汽车产业园"

def say1():
    print("say1")

__all__ = ["NAME", "ADDRESS", "say1"]   # 控制 from my import * 导入哪些功能
```

```python
# main.py
import my
my.say1()
print(my.NAME)

from my import say1, NAME
say1()
```

### 7.3.1 __name__ 与 __main__（重点）

| 场景 | `__name__` 的值 |
|---|---|
| 模块**直接运行** | `"__main__"` |
| 模块**被导入** | 模块名（文件名，不含 .py） |

```python
# 测试代码只在"直接运行本文件"时执行，被导入时不执行
if __name__ == "__main__":
    say1()
    say2()
```

### 7.3.2 软件包（package）

**包 = 一个文件夹 + 内含 `__init__.py` + 若干模块。** 用于模块太多时分组管理。

```python
# utils/__init__.py
__version__ = "1.0.0"
__author__ = "黑马程序员"
__all__ = ["my", "me"]        # 控制 from 包名 import * 导出哪些模块
```

| 导入形式 | 代码 | 调用方式 |
|---|---|---|
| 导入包中模块 | `import utils.my` | `utils.my.my_say1()` |
| 导入包中模块 | `from utils import my` | `my.my_say1()` |
| 导入包中全部模块 | `from utils import *` | `my.my_say1()`（需 __all__） |
| 导入模块中功能 | `from utils.my import my_say1` | `my_say1()` |
| 导入模块中全部功能 | `from utils.my import *` | `my_say1()` |

---

# 八、面向对象

面向对象（OOP）是组织代码的另一种思路：先找系统中**有哪些"东西"**（类），再想每个东西**有哪些数据、能做什么**（属性和方法）。Python 里"一切皆对象"——前面用的列表、字符串，都是对象。

## 8.1 类与对象

- **类**：一张"图纸"/"模板"，只定义有什么属性、能做什么，本身不是实体。
- **对象**：按图纸造出来的实体（实例）。

**两种定义方式：**

```python
# 方式一：先建空类，再动态加属性（不推荐）
class Car:
    pass

car = Car()
car.brand = "BMW"
car.name = "X5"
car.price = 500000
print(car.brand, car.name, car.price)
print(car.__dict__)      # {'brand': 'BMW', 'name': 'X5', 'price': 500000}
```

```python
# 方式二：用 __init__ 统一初始化（推荐）
class Car:
    def __init__(self, c_brand, c_name, c_price):   # 创建对象时自动调用
        self.brand = c_brand
        self.name = c_name
        self.price = c_price

c1 = Car("BMW", "X5", 500000)       # 自动执行 __init__
c2 = Car("奔驰", "GLC", 400000)
print(c1.__dict__)                  # {'brand': 'BMW', ...}
```

> **`__init__`（构造方法）**：创建对象时自动执行，用来设置初始属性。
> **`self`**：方法的第一个参数，代表"当前这个对象"，创建对象时**不用手动传**。
> **类名用大驼峰**：`UserInfo`、`UserAccount`。
> 定义在类外叫**函数**，定义在类里叫**方法**。

## 8.2 实例方法

属于对象的方法，必须通过对象调用。

```python
class Car:
    def __init__(self, c_brand, c_name, c_price):
        self.brand = c_brand
        self.name = c_name
        self.price = c_price

    def running(self, road):
        """用哪个对象调用，self 就是哪个对象"""
        print(f"{self.brand} {self.name} 正在{road}行驶...")

c1 = Car("宝马", "X5", 500000)
c1.running("关山大道")     # self 就是 c1
```

## 8.3 魔法方法

以双下划线开头和结尾的特殊方法，**不需要手动调用**，Python 在合适时机自动调用。

| 魔法方法 | 作用 |
|---|---|
| `__init__` | 初始化方法（对象创建时） |
| `__str__` | 返回对象的字符串形式（`print(对象)` 时触发） |
| `__repr__` | 同 `__str__`，但**打印容器时也生效** |
| `__eq__` | `==` 比较两个对象是否相等 |
| `__lt__` / `__le__` | `<` / `<=` |
| `__gt__` / `__ge__` | `>` / `>=` |

**`__str__` 与 `__repr__` 的关键区别：**

```python
class Car:
    def __init__(self, brand, name, price):
        self.brand, self.name, self.price = brand, name, price

    def __str__(self):
        return f"品牌：{self.brand} 名称：{self.name} 价格：{self.price}元"

    def __repr__(self):
        return f"品牌：{self.brand} 名称：{self.name} 价格：{self.price}元"

    def __eq__(self, other):
        return self.brand == other.brand and self.name == other.name

    def __gt__(self, other):
        return self.price > other.price

c1 = Car("宝马", "X5", 550000)
c2 = Car("宝马", "X5", 500000)

print(c1)            # 优先 __str__，没有则用 __repr__
print([c1, c2])      # 容器打印走 __repr__，不走 __str__
print(c1 == c2)      # True —— 走 __eq__；未定义则比较内存地址
print(c1 > c2)       # True —— 走 __gt__；未定义直接报错
```

> **不定义魔法方法时**：`print(对象)` 输出 `<__main__.Car object at 0x...>`（内存地址）；`==` 比的是地址；`>` 直接报错。

## 8.4 实例属性与类属性

| 类型 | 定义位置 | 归属 | 用途 |
|---|---|---|---|
| **实例属性** | `__init__` 内，`self.xxx = ...` | 每个对象独立 | 对象特有的数据 |
| **类属性** | 类中、`__init__` 外 | 所有对象共享 | 共享数据/配置 |

```python
class Car:
    wheel = 4                       # 类属性：所有车都 4 个轮子

    def __init__(self, brand, name, price):
        self.brand = brand          # 实例属性：每辆车各不相同
        self.name = name
        self.price = price

print(Car.wheel)    # 4   通过类访问
print(c1.wheel)     # 4   通过对象访问：先找实例属性，找不到再找类属性
```

> **查找顺序：实例属性 → 类属性。**

## 8.5 封装

把属性和方法**藏在类内部**，只对外暴露必要接口。私有成员用 **`__`（两个下划线）** 开头。

```python
class Car:
    def __init__(self, brand, name, color, owner):
        self.brand = brand
        self.name = name
        self.color = color
        self.__owner = owner        # 私有属性

    def run(self):
        print(f"{self.__owner}驾驶着{self.color}的{self.brand} {self.name}")
        self.__control_fuel()       # 类内部可以访问私有方法

    def __control_fuel(self):       # 私有方法
        print("油门正在被控制...")

    def get_owner(self):            # 对外暴露的公共读取接口
        return self.__owner

car = Car("BMW", "X5", "黑色", "阳哥")
car.run()
print(car.get_owner())              # 通过公共方法间接读私有属性

# car.__owner          # AttributeError
# car.__control_fuel() # AttributeError
```

> **Python 没有真正的私有机制**，靠的是**名称改写（name mangling）**：
> `__owner` 变成 `_Car__owner`，`__control_fuel` 变成 `_Car__control_fuel`
> 所以只是"改了名字让你调不到"，并非访问限制。

## 8.6 继承

子类自动获得父类的**非私有**属性和方法，提高代码复用。

```python
class Car:
    def __init__(self, brand, name, color, owner):
        self.brand = brand
        self.name = name
        self.color = color
        self.__owner = owner

    def start(self):
        print(f"{self.color}的{self.brand} {self.name} 已启动...")

    def get_owner(self):
        return self.__owner

# 子类继承父类：class 子类(父类)
class FuelCar(Car):
    def __repr__(self):
        return f"{self.brand} {self.name} 车主：{self.get_owner()}"

class ElectricCar(Car):
    pass

fc = FuelCar("BMW", "X5", "黑色", "阳哥")
fc.start()          # 直接用父类的方法
print(fc)
```

> ⚠️ **父类的私有属性和私有方法不会被继承**（子类里访问 `self.__owner` 会报错，需走父类的公共方法）。

## 8.7 重写

子类中重新定义父类的同名方法，用子类实现替换父类实现。

```python
class Car:
    def charge(self):
        print(f"{self.brand} {self.name} 正在补充燃料...")

class FuelCar(Car):
    def charge(self):
        super().charge()        # 方式一：调用父类方法
        # Car.charge(self)      # 方式二：类名.方法名(self)
        print(f"{self.brand} {self.name} 正在加油！")

class ElectricCar(Car):
    def charge(self):
        Car.charge(self)
        print(f"{self.brand} {self.name} 正在充电...")

FuelCar("BMW", "X5").charge()   # 子类有重写就执行子类的
```

**调用父类方法的两种写法：** `super().方法名()` 或 `父类名.方法名(self)`

## 8.8 多继承与 MRO

```python
class Car:
    def __init__(self, brand, name):
        self.brand = brand
        self.name = name
    def run(self):
        print(f"{self.brand} {self.name} 正在行驶...")

class HuaweiAiDriving:
    def __init__(self, version="v1.0"):
        self.version = version
    def run(self):
        print(f"华为智驾 {self.version} 正在行驶...")

class WenJieCar(Car, HuaweiAiDriving):
    def __init__(self, brand, name, version="v1.0"):
        super().__init__(brand, name)               # 第一个父类
        HuaweiAiDriving.__init__(self, version)     # 指定第二个父类

    def run(self):
        Car.run(self)
        HuaweiAiDriving.run(self)

print(WenJieCar.__mro__)
# (WenJieCar, Car, HuaweiAiDriving, object)
```

> **MRO（方法解析顺序）**：多个父类有同名方法时，**按顺序优先用第一个**。用 `类名.__mro__` 或 `类名.mro()` 查看。

## 8.9 多态

同一个父类方法，在不同子类重写后表现出不同形态。

```python
class Car:
    def charge(self):
        print("正在补充燃料...")

class FuelCar(Car):
    def charge(self):
        print("燃油汽车正在加油 ...")

class ElectricCar(Car):
    def charge(self):
        print("电动汽车正在充电...")

def handle_charge(car: Car):     # 形参写父类类型
    car.charge()                 # 传谁进来就调谁的方法

handle_charge(FuelCar())         # 燃油汽车正在加油 ...
handle_charge(ElectricCar())     # 电动汽车正在充电...
```

> **应用场景：定义方法时形参尽量写父类类型**，调用时可传任意子类对象。

## 8.10 鸭子类型（Duck Typing）

"如果它走路像鸭子，叫起来也像鸭子，那它就是鸭子。"

```python
class Duck:
    def __init__(self, name, age):
        self.name, self.age = name, age
    def swimming(self):
        print(f"鸭子 {self.name} 正在游泳...")

class Dog:
    def __init__(self, name, age):
        self.name, self.age = name, age
    def swimming(self):
        print(f"狗 {self.name} 正在游泳...")

def go_swimming(duck):       # 不检查类型，只要求有 swimming 方法
    duck.swimming()

go_swimming(Duck("唐老鸭", 2))
go_swimming(Dog("旺财", 4))
```

> **关注行为（有什么方法），而不是类型（是什么类）。** 不需要继承关系也能用。

## 8.11 抽象类

强制子类必须实现某些方法，把错误提前到开发阶段。

```python
from abc import ABC, abstractmethod

class Member(ABC):                  # 继承 ABC 才是抽象类
    def __init__(self, member_id, name, password):
        self.member_id = member_id
        self.name = name
        self.password = password

    @abstractmethod                 # 抽象方法：只声明，不实现
    def get_max_borrowed_num(self) -> int:
        pass

class NormalMember(Member):
    def get_max_borrowed_num(self) -> int:
        return 3                    # 不重写就无法创建对象

class VipMember(Member):
    def __init__(self, member_id, name, password, vip_level):
        super().__init__(member_id, name, password)
        self.vip_level = vip_level

    def get_max_borrowed_num(self) -> int:
        return 6 + self.vip_level
```

> **抽象类不能被实例化**；子类**必须实现所有抽象方法**才能创建对象。
> 两个核心：`ABC`（抽象类的父类）+ `\@abstractmethod`（标记抽象方法）。

---

# 九、异常处理

程序不可能永远按预期执行——用户会输错、文件会缺失、网络会断。异常处理让你**提前准备预案**，出错时给出提示并继续运行，而不是整个程序崩溃。

## 9.1 什么是异常

异常是程序运行中出现的错误，会**中断正常执行流程**。

```python
total = 20000
num = input("请输入取款金额: ")
print(f"余额为: {total - int(num)}")    # 输入 "ABC" 触发 ValueError，后面代码不再执行
print("请取出您的银行卡")
```

> 异常不是坏东西，而是编写健壮程序的重要工具——它保证了数据的正确性。

## 9.2 try...except

```python
try:
    可能出现异常的业务代码
except 异常类型1 as 变量名:
    出现异常1时的预案
except 异常类型2 as 变量名:
    出现异常2时的预案
except Exception as err:        # 兜底：所有异常的父类
    其他异常的处理
finally:
    无论是否异常都会执行
```

```python
try:
    a = int(input("请输入第一个数："))
    b = int(input("请输入第二个数："))
    print(f"和：{a + b}")
    print(f"商：{a / b}")
except ValueError as err:
    print("请输入数字！")          # err.args 里有异常原因，可记录到日志
except ZeroDivisionError as err:
    print("除数不能为0！")
except Exception as err:
    print("程序开小差了，请稍后重试！")
finally:
    print("无论是否发生异常，都会执行")
print("程序执行结束")
```

**匹配规则：**

- 程序正常时，`except` 块**不执行**。
- 出错时**从上往下匹配**，命中第一个能处理该异常的 `except` 就执行。
- 全都不匹配 → 异常继续往外抛，程序崩溃。
- `Exception` 是所有常见异常的父类，通常放**最后一个兜底**。

> **`finally`** 必须跟在 `try` 后，不能单独使用；常用于释放资源。

## 9.3 异常传递

异常在函数调用链中**层层上报**，直到有人处理它，或者程序崩溃。

```python
def fun1():
    fun2()
def fun2():
    fun3()
def fun3():
    int(input("请输入数字："))     # 这里出错

try:
    fun1()                          # 异常沿 fun3 → fun2 → fun1 → 入口 一路抛出
except Exception as e:
    print("服务器正在升级，么么哒！")
```

## 9.4 实践：在入口处统一兜底

程序的**入口**（`__main__`）捕获所有异常，用户看到友好提示，开发者看到真实原因：

```python
if __name__ == "__main__":
    try:
        LibrarySystem().run()
    except Exception as e:
        print(e.args)                    # 给开发人员看
        print("服务器正在升级，么么哒！")   # 给用户看
```

> 快捷键：选中代码 → `Ctrl + Alt + T` → 选 try/except。

---

# 十、文件操作与 JSON

数据写死在代码里，改一个图书就要改程序。把数据存进文件，**代码和数据就解耦了**。本章讲三件事：怎么读写文件、怎么保证资源一定被释放、怎么用 JSON 存取结构化数据。

## 10.1 文件操作三步

**打开 → 读/写 → 关闭**

```python
# 读文件
f = open("resources/望庐山瀑布.txt", "r", encoding="utf-8")
s = f.read()            # 读全部，返回字符串
# f.readline()          # 读一行，返回字符串
# f.readlines()         # 读全部，返回列表
print(s)
f.close()               # 必须关闭，否则文件被占用
```

```python
# 写文件
f = open("resources/静夜思.txt", "w", encoding="utf-8")
f.write("静夜思(李白)\n\n")
f.write("窗前明月光，\n")
f.close()
```

**编码：**

| 编码 | 说明 |
|---|---|
| ASCII | 只有数字、字母、常见符号，不支持中文 |
| GBK | 中文标准，兼容 ASCII，不支持韩文/日文 |
| **UTF-8** | **最通用，全球通用，推荐** |

## 10.2 用 with 自动释放资源

**问题：** 如果读写过程中出现异常，`f.close()` 不会执行，文件一直被占用。

```python
# 方案一：try...finally（繁琐）
f = open("resources/静夜思.txt", "w", encoding="utf-8")
try:
    f.write("窗前明月光，\n")
    1 / 0                       # 这里出错
finally:
    f.close()                   # 一定会执行
```

```python
# 方案二：with 上下文管理器（推荐）
with open("resources/静夜思.txt", "w", encoding="utf-8") as f:
    f.write("静夜思(李白)\n\n")
    f.write("窗前明月光，\n")
# 离开代码块自动关闭，即使中途抛异常
```

> `with` 是**语法糖**：让代码更简洁，但没有增加新功能。
> **语法糖**：`+=`、`-=`、推导式、`with` 都属于这类"更简洁的写法"。

## 10.3 路径写法

| 类型 | 说明 | 示例 |
|---|---|---|
| **相对路径**（推荐） | 从当前文件所在目录开始 | `./resources/a.txt`（`./` 可省略） |
| **绝对路径** | 从文件系统根目录开始 | `D:/project/resources/a.txt` |

- `.` 当前目录；`..` 上一级目录（`../第2章/file/a.txt`）
- 反斜杠 `\` 在字符串中是转义符（`\n`、`\t`），所以要么写 `\\`，要么用 `/`

> **项目开发推荐相对路径**：可移植性好、路径简洁。

## 10.4 操作模式

| 模式 | 含义 | 文件不存在时 |
|---|---|---|
| `r` | 只读（默认），指针在开头 | 报错 |
| `w` | 只写，**清空原内容**后写入 | 创建新文件 |
| `a` | 追加，新内容加在末尾 | 创建新文件 |

## 10.5 JSON 序列化与反序列化

JSON 是最常用的数据交换格式。`json` 模块提供两个核心函数：

- **序列化**：字典/列表 → JSON 字符串 → 写入文件
- **反序列化**：文件里的 JSON 字符串 → 字典/列表

```python
import json

# 序列化：数据写入文件
user_list = [
    {"name": "张益达", "age": 18, "gender": "男"},
    {"name": "张伟", "age": 19, "gender": "女"}
]
with open("user.json", "w", encoding="utf-8") as f:
    json.dump(user_list, f, ensure_ascii=False, indent=2)
```

```python
# 反序列化：从文件读出数据
with open("user.json", "r", encoding="utf-8") as f:
    my_list = json.load(f)
print(my_list, type(my_list))        # list
```

| 参数 | 作用 |
|---|---|
| `ensure_ascii=False` | 不转义中文，保留原样（默认 True 会把中文转成 Unicode 转义） |
| `indent=2` | 缩进 2 空格，格式化输出，便于阅读 |

> **为什么要用文件？** 数据写死在代码里，新增图书/会员就要改代码。存到文件后，改数据只需改文件，代码不用动。

---

# 附录：速查表

按「要做什么 → 怎么写」组织的三张速查表，复习和写代码时直接查。

## 附录一：基础语法

| 需求 | 写法 |
|---|---|
| 查看类型 | `type(x)` / `isinstance(x, int)` |
| 类型转换 | `int()` `float()` `str()` `bool()` |
| 键盘输入 | `s = input("提示")`（结果永远是 str） |
| 格式化输出 | `f"姓名{name}，年龄{age}岁"` |
| 保留小数 | `f"{x:.2f}"` |
| 整除 / 取余 / 幂 | `//` / `%` / `**` |
| 多分支 | `if...elif...else` |
| 固定值匹配 | `match...case` |
| 未知次数循环 | `while` |
| 已知次数/遍历 | `for i in range(n)` |
| 提前结束 / 跳过 | `break` / `continue` |
| 随机整数 | `random.randint(a, b)` |

## 附录二：容器与函数

| 需求 | 写法 |
|---|---|
| 列表尾部追加 | `list.append(x)` |
| 列表按索引删 | `list.pop(i)` / `del list[i]` |
| 列表按值删 | `list.remove(x)` |
| 列表排序 | `list.sort(reverse=True)` |
| 切片反转 | `seq[::-1]` |
| 带索引遍历 | `for i, v in enumerate(seq)` |
| 列表推导式 | `[f(x) for x in seq if 条件]` |
| 集合推导式 | `{f(x) for x in seq if 条件}` |
| 单元素元组 | `(x,)` ← 逗号不能少 |
| 解包收集剩余 | `a, *rest = t` |
| 交换变量 | `a, b = b, a` |
| 集合交集/并集/差集 | `&` / `\|` / `-` |
| 列表去重 | `list(set(lst))` |
| 字典安全取值 | `d.get(key)`（不报错） |
| 字典遍历键值 | `for k, v in d.items()` |
| 字典判断键存在 | `key in d` |
| 定义函数 | `def f(a, b=1, *args, **kwargs):` |
| 多返回值 | `return x, y` → 元组 |
| 匿名函数 | `lambda x: x ** 2` |
| 自定义排序 | `sorted(lst, key=lambda x: x[1])` |
| 递归 | 必须有终结点 `if n == 1: return 1` |
| 类型注解 | `def f(s: str) -> int:` |
| 模块入口 | `if __name__ == "__main__":` |
| 导入模块 | `import m` / `from m import f` |

## 附录三：面向对象与文件

| 需求 | 写法 |
|---|---|
| 定义类 | `class Car:` |
| 构造方法 | `def __init__(self, 参数):` |
| 创建对象 | `c = Car("BMW", "X5")` |
| 实例属性 | `self.xxx = 值`（在 `__init__` 内） |
| 类属性 | 类中、`__init__` 外：`wheel = 4` |
| 实例方法 | `def run(self):` |
| 打印对象可读 | `def __repr__(self): return ...` |
| 对象相等 | `def __eq__(self, other):` |
| 对象比大小 | `def __gt__(self, other):` |
| 私有属性 | `self.__owner = x`（外部访问报错） |
| 读私有属性 | 定义公共 `get_xxx()` 方法 |
| 继承 | `class 子类(父类):` |
| 多继承 | `class 子类(父类1, 父类2):` |
| 重写方法 | 子类定义同名方法 |
| 调父类方法 | `super().方法名()` / `父类名.方法名(self)` |
| 查看 MRO | `类名.__mro__` |
| 抽象类 | `class A(ABC):` + `@abstractmethod` |
| 捕获异常 | `try: ... except 类型 as e: ...` |
| 一定执行 | `finally:` |
| 写文件 | `with open(路径, "w", encoding="utf-8") as f:` |
| 读文件 | `with open(路径, "r", encoding="utf-8") as f:` |
| 追加写入 | 模式用 `"a"` |
| 序列化 JSON | `json.dump(数据, f, ensure_ascii=False, indent=2)` |
| 反序列化 JSON | `json.load(f)` |
