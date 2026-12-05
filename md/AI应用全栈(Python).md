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

**切片赋值：** 切片也能放在赋值号左边，右侧必须是**可迭代对象**。

```python
a = [1, 2, 3, 4, 5]
a[1:3] = [9]
print(a)          # [1, 9, 4, 5]      2 个位置换成 1 个 → 变短

a[1:2] = [7, 8, 9]
print(a)          # [1, 7, 8, 9, 4, 5]   1 个位置换成 3 个 → 变长

# a[1:3] = 100    # TypeError: can only assign an iterable
a[1:3] = [100]    # ✅ 必须包一层列表
```

> **和普通索引赋值的本质区别：**
> - `a[i] = x`：替换**一个**元素，长度不变。
> - `a[i:j] = 可迭代对象`：把整段替换掉，**长度可变**。
>
> 右侧是数字不行（不是可迭代），必须写 `[100]`。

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

### 4.2.6 共享引用与拷贝（重点）

**本文的 `*` 复制的是引用，不是值。** 里面装的是不可变对象时看不出来，一旦装的是列表就会出问题：

```python
a = [[0] * 3] * 3
a[0][0] = 1
print(a)          # [[1, 0, 0], [1, 0, 0], [1, 0, 0]]  三行一起变

print(a[0] is a[1])   # True —— 三行是同一个列表对象
```

**为什么：** `[0] * 3` 先造出一个列表 L，`[L] * 3` 只是把**同一个 L 的引用**复制三份。`a[0][0] = 1` 改的是 L 内部，三行自然都看得见。

**正确写法：** 每行独立创建。

```python
a = [[0] * 3 for _ in range(3)]    # 推导式每次循环新建列表
# 或
a = [[0, 0, 0] for _ in range(3)]

print(a[0] is a[1])   # False
```

**浅拷贝与深拷贝：**

```python
x = [1, 2, 3]
y = x[:]          # 浅拷贝：新建外层列表
x[0] = 100
print(y)          # [1, 2, 3]   不受影响

z = [[1, 2], [3, 4]]
w = z[:]          # 也是浅拷贝，但元素是内层列表的引用
z[0][0] = 100
print(w)          # [[100, 2], [3, 4]]   跟着变了！
```

- `x[0] = 100` 是**重新绑定外层第 0 个槽**，`y` 的槽是独立的 → 不受影响。
- `z[0][0] = 100` 改的是**内层列表内部**，`w[0]` 和 `z[0]` 指向同一个内层列表 → 一起变。

**要彻底独立就用深拷贝：**

```python
import copy
w = copy.deepcopy(z)   # 递归复制所有嵌套可变对象
z[0][0] = 100
print(w)               # [[1, 2], [3, 4]]   完全隔离
```

> 小结：**`=` 是贴标签，`[:]` 只剥一层皮，`deepcopy` 才是真的复制。** 嵌套结构务必用 deepcopy。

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

**`split()` 带不带参，行为完全不同：**

```python
"a b   c".split()      # ['a', 'b', 'c']   不带参：按任意连续空白切，丢弃空串
"a--b".split("-")      # ['a', '', 'b']    带参：按固定分隔符切，保留空串
```

文本清洗时选错会多出一堆空字段，后续 `len()`、循环都要跟着处理脏数据。**清理空白分隔的文本用无参 `split()`。**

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

**去重是按"值相等"，不是按类型：**

```python
print({1, 1.0, True})        # {1}
print(len({1, 1.0, True}))   # 1
```

**为什么：** 集合去重靠 **hash 相等 + `==` 为真**。`hash(1) == hash(1.0) == hash(True)`，且 `1 == 1.0 == True` 都成立，三者被视为同一元素，只留下最先插入的 `1`。

**这违反"可存不同类型"吗：** 不违反。集合允许放不同类型，只是按值相等去重——1、1.0、True 在数值上本来就相等。**真要区分类型**，得换个结构，比如用 `(type(x), x)` 做键。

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

**经典坑：默认值不要用可变对象。**

```python
def f(x, lst=[]):
    lst.append(x)
    return lst

print(f(1))   # [1]
print(f(2))   # [1, 2]      没有重新开始
print(f(3))   # [1, 2, 3]
```

**为什么：** 默认值在**函数定义时只求值一次**，那个 `[]` 挂在函数对象上，所有没传 `lst` 的调用共享同一个列表。这不是 bug，是默认参数的求值时机决定的。

**正确写法**——用 `None` 占位，进函数再新建：

```python
def f(x, lst=None):
    if lst is None:
        lst = []
    lst.append(x)
    return lst
```

这样每次调用都拿到新列表，`f(1)`、`f(2)` 互不影响。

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
s = f.read()            # 读全部剩余内容，返回字符串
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

# 十一、 AI应用实战

项目背景：**《AI 智能伴侣》** —— 用户选一个人设（昵称 + 性格），就能和 AI 以该人设聊天。核心是把前面学的 Python、面向对象、异常、文件，加上 Web 框架 FastAPI 和大模型 API 串起来。

## 11.1 网络基础与 HTTP

写 Web 之前先弄清三件事：**怎么找到机器**（IP）、**怎么记住地址**（域名）、**怎么找到机器上的程序**（端口），以及客户端和服务器**用什么格式对话**（HTTP）。

### 11.1.1 IP、域名、端口

| 概念 | 作用 | 说明 |
|---|---|---|
| **IP** | 定位互联网上的**设备** | IPv4 是 32 位，写成四段十进制（`132.12.86.125`），每段 0~255；`127.0.0.1` 是本机 |
| **域名** | 降低 IP 的记忆成本 | 靠 **DNS** 解析成 IP；`localhost` 等价于 `127.0.0.1` |
| **端口** | 定位设备上的**程序** | 0~65535；HTTP 默认 80，HTTPS 默认 443 |

> 访问 `www.baidu.com` 的完整链路：DNS 把域名解析成 IP → 用 IP 找到服务器 → 用端口（443）找到服务器上的具体应用。

### 11.1.2 HTTP 协议

**超文本传输协议**，规定客户端与服务器之间数据传输的格式。浏览器访问网站、前端调后端、调用大模型 API，全都走 HTTP。

**三个特点：**

- **基于文本**，底层走 TCP（三次握手，可靠）
- **请求-响应模型**：必须先有请求才有响应，一一对应
- **无状态**：服务端不记录历史交互，每次请求独立。缺点是多请求间不能共享数据，优点是快

### 11.1.3 请求与响应格式

**请求 = 请求行 + 请求头 + 空行 + 请求体**

| 部分 | 内容 |
|---|---|
| 请求行 | 请求方式 + 资源路径 + 协议版本 |
| 请求头 | `key: value` 形式：`Host`、`User-Agent`、`Content-Type`、`Content-Length` 等 |
| 请求体 | 请求参数（GET 没有，POST 有） |

- **GET**：参数拼在 URL 上（`?name=Python&status=1`），有长度限制
- **POST**：参数放在请求体里，无长度限制

**响应 = 响应行 + 响应头 + 空行 + 响应体**

| 状态码 | 含义 |
|---|---|
| 200 | 请求成功 |
| 400 | 请求参数错误 |
| 404 | 资源不存在（URL 错或已删除） |
| 500 | 服务器内部错误 |

---

## 11.2 调用大模型 API

项目的智能来自大模型。这一节讲清楚：DeepSeek 接口长什么样、参数怎么填、以及**模型没有记忆这件事怎么绕过**。

### 11.2.1 DeepSeek 接口

- **URL**：`https://api.deepseek.com/chat/completions`
- **方式**：POST
- **请求头**：`Content-Type: application/json`、`Authorization: Bearer ${DEEPSEEK_API_KEY}`

```json
{
    "model": "deepseek-v4-pro",
    "messages": [
      {"role": "system", "content": "You are a helpful assistant."},
      {"role": "user", "content": "Hello!"}
    ],
    "thinking": {"type": "enabled"},
    "reasoning_effort": "high",
    "stream": false
}
```

**参数含义：**

| 参数 | 说明 |
|---|---|
| `model` | `deepseek-v4-pro`（旗舰，更聪明）/ `deepseek-v4-flash`（轻量，更快更便宜）。**必填** |
| `messages` | 消息列表。**必填** |
| `thinking` | `enabled` 开思考模式，`disabled` 关 |
| `reasoning_effort` | 推理强度，普通请求默认 `high` |
| `stream` | 是否流式输出 |

**三种角色（role）：**

- `system`：系统提示词，设定人设、规则
- `user`：用户说的话
- `assistant`：模型自己的回复

> 只有 `model` 和 `messages` 是必填，其余可选。

### 11.2.2 会话记忆：上下文拼接

**问题**：模型本身没有记忆。你问"12 个苹果分给 3 个人"，它答得出来；接着问"那 2 个人呢"，它完全不知道你在说什么。

**原因**：服务端不保存上下文，每次请求都是独立的。

**解法**：把历史对话全部拼进 `messages` 一起发过去，"滚雪球"。

```python
messages = [
    {"role": "system", "content": "你是一名可爱的AI助手，名字叫小甜甜"},
    {"role": "user", "content": "12个苹果,3个人怎么均分?"},
    {"role": "assistant", "content": "每人 4 个哟～ 12÷3=4"},
    {"role": "user", "content": "那2个人呢?"},     # 模型这下能接上了
]
```

这是业界通用的 **上下文拼接（Full Context）**，DeepSeek、通义、文心等 OpenAI 格式接口都适用。

| 优点 | 缺点 |
|---|---|
| 不需要额外组件、全平台兼容、效果稳定 | 上下文无限膨胀（烧 token）、有最大 token 限制、长对话冗余 |

**优化方向：**

- **滑动窗口**：只保留最近 N 轮
- **压缩上下文**：把早期对话总结成一段话
- **RAG**：结合向量库，只喂相关的历史

### 11.2.3 代码调用

安装依赖：`uv add openai`（或 `pip install openai`）。DeepSeek 兼容 OpenAI SDK，换个 `base_url` 即可。

```python
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.environ.get('DEEPSEEK_API_KEY'),   # 从环境变量读，不要写死在代码里
    base_url="https://api.deepseek.com")

response = client.chat.completions.create(
    model="deepseek-v4-pro",
    messages=[
        {"role": "system", "content": "你是一名温柔可爱的AI助理"},
        {"role": "user", "content": "你是谁?"},
    ],
    stream=False,
    reasoning_effort="high",
    extra_body={"thinking": {"type": "enabled"}}
)

print(response.choices[0].message.content)
```

> ⚠️ **api_key 是账号密钥，绝不写进代码**（容易泄露、造成经济损失），放本地环境变量。改完环境变量要**重启 PyCharm** 才生效。

---

## 11.3 FastAPI 基础

FastAPI 是服务端的骨架：**用装饰器把「路径」和「函数」绑起来**，别人访问这个路径，函数就执行。这一节从写第一个接口讲到异步，是后面项目的全部基础。

### 11.3.1 入门程序

**FastAPI** 是高性能 Web 框架，基于 Python 类型提示构建 API 服务。

```python
from fastapi import FastAPI

app = FastAPI()                      # 1. 创建实例

@app.get("/")                        # 2. 装饰器绑定 路径 ←→ 函数
def root():
    return {"message": "默认接口"}

@app.get("/users")
def users():
    return [{"id": 1, "name": "张益达", "age": 18}]

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=8000)    # 3. 启动
```

**装饰器** `@app.get("/users")`：不修改原函数，给它附加"被访问这个路径时执行"的能力。`app` 是实例名，`get` 是请求方式。

安装：`uv add fastapi uvicorn`（uvicorn 是服务器）

### 11.3.2 Pydantic 模型

**问题**：用字典传数据没有结构约束，容易出现字段名不一致、拼错、漏传。

**解法**：用 Pydantic 模型（继承 `BaseModel`）把数据结构定义成类，FastAPI 自动做**校验、转换、序列化**。

```python
from pydantic import BaseModel

class User(BaseModel):
    id: int
    name: str
    age: int | None = None        # 有默认值 = 可选，不传也行

# 必须用关键字参数创建
u = User(id=1, name="Alice", age=18)
```

> 继承 `BaseModel` 后，构造对象**必须用关键字参数**，可读性和可维护性都更好。

### 11.3.3 接口文档

启动后访问 `http://localhost:8000/docs`，FastAPI 自动生成 Swagger 文档，可以直接 **Try it out** 测试。

想文档更详细，在装饰器上加描述参数：

```python
app = FastAPI(title="入门程序接口文档", version="1.1.1", description="这是我的第一个FastAPI程序")

@app.get("/users",
         tags=["用户管理"],                    # 分组
         summary="获取用户列表",               # 接口名
         description="查询所有用户信息",        # 详细描述
         response_model=list[User])           # 响应数据模型
def get_users():
    ...
```

### 11.3.4 同步与异步

| 模型 | 特点 | 比喻 |
|---|---|---|
| **同步** | 阻塞、等待、串行 | 厨师做完一道菜才做下一道 |
| **异步** | 非阻塞、不等待、并发 | 菜下锅后转身做别的，时不时看一眼熟没熟 |

**计算机世界的三个层级：**

- **进程**：一个运行的程序（微信、Chrome），有独立内存
- **线程**：进程内真正干活的单位，可并发，但创建开销大、切换有成本
- **协程**：用户态的轻量任务，同一线程内协作调度，**遇到 I/O 主动让出控制权**

协程的调度器叫 **Event Loop（事件循环）**：不断从任务队列取协程执行，遇到 `await` 标记的耗时 I/O 就挂起它、去跑下一个，等结果回来再接着执行。

```python
import asyncio, time
from fastapi import FastAPI

app = FastAPI()

def mock_io_task():                   # 同步：依次等待
    time.sleep(3)

async def mock_async_task():          # 异步：可并发
    await asyncio.sleep(3)

@app.get("/sync_demo")
def sync_handle():
    t1 = time.time()
    mock_io_task(); mock_io_task(); mock_io_task()   # 约 9 秒
    return {"耗时": round(time.time() - t1, 2)}

@app.get("/async_demo")
async def async_handle():
    t1 = time.time()
    await asyncio.gather(              # 三个并发，约 3 秒
        mock_async_task(), mock_async_task(), mock_async_task()
    )
    return {"耗时": round(time.time() - t1, 2)}
```

> `async def` 定义的是**协程函数**（调用返回协程对象），`await` 后面必须是**可等待对象**（协程/任务），且所在函数必须被 `async` 修饰。

---

## 11.4 项目：AI 智能伴侣

把前面所有零件装成一台机器：前端拿预设 → 建会话 → 聊天 → 存历史。这一节按**接口开发顺序**推进，每个功能都是「接口信息 → 请求/响应 → 代码」。

### 11.4.1 环境准备

**前端**：解压 `nginx-ai-partner.zip` 到**无中文无空格**目录，双击 `nginx.exe` 启动（占 88 端口）；停止用 `nginx.exe -s stop`。

**服务端**：新建 FastAPI 项目 `ai_partner`，把 `data` 目录拷进去。

```python
app = FastAPI(title="AI智能伴侣",
              description="一款基于人工智能的情感陪伴应用",
              version="1.0.0")

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=8000)
```

**交互流程：**

1. 浏览器请求 `http://localhost:88`，Nginx 返回 `index.html`
2. 页面渲染后自动请求 `http://localhost:88/api/presets` 拿预设伴侣
3. Nginx 看到 `/api` 开头，转发给 `http://localhost:8000`
4. FastAPI 处理，返回 JSON 给 Nginx，Nginx 再给前端
5. 前端渲染展示

### 11.4.2 前后端分工与反向代理

| 角色 | 职责 | 端口 |
|---|---|---|
| **前端** | 渲染页面（Vue/HTML） | Nginx 88 |
| **服务端** | 业务逻辑 + 对接大模型 | FastAPI 8000 |
| **数据** | 初期 JSON 文件，后期 MySQL | — |

前端所有 `/api` 开头的请求由 Nginx 反向代理到 8000 端口：

```nginx
server {
    listen       88;
    location / { root html; index index.html; }
    location /api { proxy_pass http://localhost:8000; }
}
```

> 浏览器地址栏访问 `http://localhost:88`（前端），再由前端去请求 `http://localhost:8000`（服务端）。**不要直接访问 8000**，否则跨域且拿不到页面。

### 11.4.3 REST 接口规范

**REST**（表述性状态转换）：**用 URL 定位资源，用 HTTP 动词描述操作。**

| 操作 | 传统写法（暴露行为） | REST 写法 |
|---|---|---|
| 查 id=1 | `/user/getById?id=1` | `GET /users/1` |
| 新增 | `/user/saveUser` | `POST /users` |
| 修改 | `/user/updateUser` | `PUT /users` |
| 删除 | `/user/deleteUser?id=1` | `DELETE /users/1` |

- 资源名用**复数**：`users`、`books`、`sessions`
- REST 是**约定，不是规定**，可以打破

### 11.4.4 统一响应与预设加载

所有接口统一返回 `{"code": 200, "message": "...", "data": ...}`，用 Pydantic 模型固定：

```python
class ApiResponse(BaseModel):
    code: int = 200
    message: str = "操作成功"
    data: Any = None
```

```python
COMPANION_PRESETS_PATH = "data/companion_presets.json"

@app.get("/api/presets", summary="获取所有AI伴侣预设数据", response_model=ApiResponse)
async def get_companion_presets():
    with open(COMPANION_PRESETS_PATH, "r", encoding="utf-8") as f:
        presets_list = json.load(f)
    presets_list.sort(key=lambda p: p["sort_order"])
    return ApiResponse(message="获取预设列表成功", data=presets_list)
```

### 11.4.5 新建会话

一个会话一个 JSON 文件，落在 `sessions/` 目录。

```python
class CreateSessionRequest(BaseModel):
    nick_name: str      # 伴侣昵称
    nature: str         # 伴侣性格

SESSIONS_DIR = "sessions"
if not os.path.exists(SESSIONS_DIR):
    os.mkdir(SESSIONS_DIR)

def get_session_file_path(session_name) -> str:
    return f"{SESSIONS_DIR}/{session_name}.json"

@app.post("/api/sessions", summary="创建新会话", response_model=ApiResponse)
async def create_session(request: CreateSessionRequest) -> ApiResponse:
    session_name = datetime.now().strftime("%Y-%m-%d_%H-%M-%S")
    session_data = {
        "session_name": session_name,
        "nick_name": request.nick_name,
        "nature": request.nature,
        "messages": []
    }
    with open(get_session_file_path(session_name), "w", encoding="utf-8") as f:
        json.dump(session_data, f, ensure_ascii=False, indent=2)
    return ApiResponse(message="创建会话成功", data=session_name)
```

> 请求体 JSON 的 key 与 Pydantic 模型属性名一致，FastAPI 就能自动装配成对象。

### 11.4.6 与 AI 交互（核心）

**系统提示词模板：**

```python
SYSTEM_PROMPT_TEMPLATE = """你叫 %s，现在是用户的真实伴侣，请完全代入伴侣角色。
    规则：
        1. 每次只回1条消息
        2. 禁止任何场景或状态描述性文字
        3. 匹配用户的语言
        4. 回复简短，像微信聊天一样
        5. 有需要的话可以用❤️🌸等emoji表情
        6. 用符合伴侣性格的方式对话
        7. 回复的内容, 要充分体现伴侣的性格特征
        8. 不要太肉麻（比如想你之类的，就日常聊天）
    伴侣性格：
        - %s
    你必须严格遵守上述规则来回复用户。
    """
```

**接口实现（读历史 → 拼消息 → 调模型 → 存回历史）：**

```python
@app.post("/api/chat", summary="与AI交互(聊天)", response_model=ApiResponse)
async def chat(request: ChatRequest) -> ApiResponse:
    system_prompt = SYSTEM_PROMPT_TEMPLATE % (request.nick_name, request.nature)

    with open(get_session_file_path(request.session_name), "r", encoding="utf-8") as f:
        session_data = json.load(f)
    history_messages = session_data["messages"]

    messages = [
        {"role": "system", "content": system_prompt},
        *history_messages,                      # 解包历史消息
        {"role": "user", "content": request.message},
    ]

    response = client.chat.completions.create(
        model="deepseek-flash",
        messages=messages,
        stream=False,
        reasoning_effort="high",
        extra_body={"thinking": {"type": "disabled"}}
    )
    ai_message = response.choices[0].message.content

    session_data["messages"].append({"role": "user", "content": request.message})
    session_data["messages"].append({"role": "assistant", "content": ai_message})
    with open(get_session_file_path(request.session_name), "w", encoding="utf-8") as f:
        json.dump(session_data, f, ensure_ascii=False, indent=2)

    return ApiResponse(data=ai_message)
```

> 模型看起来"记得"上下文，其实是我们每次把历史全发过去。

### 11.4.7 会话列表 / 加载 / 删除

```python
@app.get("/api/sessions", summary="获取会话列表", response_model=ApiResponse)
async def get_session_list() -> ApiResponse:
    files = os.listdir(SESSIONS_DIR)
    files = [f[:-5] for f in files if f.endswith(".json")]   # 去 .json 后缀
    files.sort(reverse=True)                                  # 按时间降序
    return ApiResponse(data=files)

# {session_name} 是路径占位符，形参同名即可接收
@app.get("/api/sessions/{session_name}", summary="加载指定会话", response_model=ApiResponse)
async def get_session_info(session_name: str) -> ApiResponse:
    with open(get_session_file_path(session_name), "r", encoding="utf-8") as f:
        return ApiResponse(data=json.load(f))

@app.delete("/api/sessions/{session_name}", summary="删除指定会话", response_model=ApiResponse)
async def delete_session(session_name: str) -> ApiResponse:
    os.remove(get_session_file_path(session_name))
    return ApiResponse(message="删除会话成功")
```

---

## 11.5 日志与全局异常处理

功能跑通只是第一步。**日志**让你能追溯线上发生了什么，**全局异常处理**保证任何一处报错都不会把整个服务拖垮、也不会给前端返回一坨 HTML 报错页。

### 11.5.1 用 logging 替代 print

`print` 无法控制开关、不带时间行号。改用标准库 `logging`：

```python
import logging

logging.basicConfig(
    level=logging.INFO,     # 级别：DEBUG < INFO < WARNING < ERROR < FATAL
    format="%(asctime)s - %(levelname)s - %(filename)s:%(lineno)d - %(message)s",
)
```

**关日志不用删代码，调级别即可：**

```python
logging.basicConfig(level=logging.FATAL)        # 常规日志全部静音
uvicorn.run(app, host="0.0.0.0", port=8000, access_log=False)   # 连访问日志一起关
```

**同时输出控制台和文件：**

```python
logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s - %(levelname)s - %(filename)s:%(lineno)d - %(message)s",
    handlers=[
        logging.StreamHandler(),
        logging.FileHandler(f"logs/{datetime.now().strftime('%Y-%m-%d_%H-%M-%S')}.log", encoding="utf-8")
    ]
)
```

> 只有级别 ≥ 配置级别的日志才会被记录。

### 11.5.2 全局异常处理器

**不处理的后果**：服务端报错、前端只收到 `Internal Server Error`，拿不到统一格式。

给每个接口套 `try...except` 太繁琐，用 FastAPI 的全局处理器一次性兜住：

```python
from fastapi import Request
from fastapi.responses import JSONResponse

@app.exception_handler(Exception)          # 捕获所有后端异常
def handle_exception(request: Request, exc: Exception):
    logging.error(f"当前请求：{request.url}出现异常了，异常原因：{exc}")
    return JSONResponse(status_code=500, content={"message": "服务器开小差了,(づ￣ 3￣)づ"})
```

**`Request` 对象**能取到：`request.url`、`request.method`、`request.headers`、`request.client`、`request.cookie`。路径函数只要声明 `request: Request`，FastAPI 就会自动注入本次请求对象。

---

## 11.6 SQLAlchemy（ORM）

> 文件存数据的四个痛点：**并发冲突**、统计查询慢、增删改繁琐、权限难控。换数据库解决。

**ORM 映射关系：**

| 数据库 | Python |
|---|---|
| 表 Table | 类 Class |
| 行 Row | 对象 Object |
| 字段 Column | 属性 Attribute |

### 11.6.1 建立映射

```python
from sqlalchemy import create_engine, Integer, String, DateTime
from sqlalchemy.orm import Mapped, mapped_column, DeclarativeBase, Session

engine = create_engine("mysql+pymysql://root:1234@localhost:3306/db02", echo=True)

class Base(DeclarativeBase):
    pass

class AiMessage(Base):
    __tablename__ = "ai_message"

    id: Mapped[int] = mapped_column(Integer, primary_key=True, autoincrement=True, comment='主键')
    session_id: Mapped[int] = mapped_column(Integer, nullable=False)
    role: Mapped[str] = mapped_column(String(20), nullable=False)
    content: Mapped[str] = mapped_column(String(500), nullable=False)
    create_time: Mapped[datetime] = mapped_column(DateTime, nullable=False)
```

URL 结构：`mysql+pymysql://用户:密码@主机:端口/数据库`
- `Mapped[类型]`：标注属性类型（Python 类型）
- `mapped_column(...)`：描述字段（SQL 类型、主键、自增、注释、是否可空）

### 11.6.2 连接池

建一次连接要 TCP 三次握手 + 认证 + 分配资源，30~100ms。每次请求都新建会拖垮性能，所以用**连接池**：提前建好一批，用完归还复用（SQLAlchemy 默认已启用）。

```python
engine = create_engine(url, echo=True, pool_size=5, max_overflow=10, pool_recycle=3600)
```

| 参数 | 含义 |
|---|---|
| `pool_size` | 核心连接数，常驻（编制内） |
| `max_overflow` | 溢出连接数，用完即关（临时工） |
| `pool_recycle` | 连接最长存活秒数，超时销毁重建，防 MySQL 主动断开 |

### 11.6.3 增删改查

```python
from sqlalchemy import Select, select, Update, Delete, and_, or_

with Session(engine) as session:                 # with 自动 close
    # 增
    session.add(AiMessage(session_id=1, role="user", content="你好", create_time=datetime.now()))

    # 查
    row = session.execute(Select(AiMessage).where(AiMessage.id == 1)).scalars().one()
    session.get(AiMessage, 1)                    # 按主键查，更简洁
    rows = session.execute(Select(AiMessage).where(AiMessage.content.like('%好%'))).scalars().all()

    # 多条件 and / or
    session.execute(Select(AiMessage).where(and_(AiMessage.session_id == 1, AiMessage.role == "user")))
    session.execute(Select(AiMessage).where(or_(AiMessage.id == 8, AiMessage.role == "user")))

    # 排序 + 分页
    session.execute(Select(AiMessage).order_by(AiMessage.create_time.desc())
                                       .offset(0).limit(5))   # 起始=(页码-1)*每页条数

    # 改
    session.execute(Update(AiMessage).where(AiMessage.id == 1).values(content="我爱中国"))
    msg = session.get(AiMessage, 3); msg.content = "改"; session.commit()

    # 删
    session.execute(Delete(AiMessage).where(AiMessage.id.in_([8, 12])))
    session.commit()
```

**结果格式控制：**

| 方法 | 返回 |
|---|---|
| `.all()` | Row 对象列表（可用 `row[0]` 索引、`row.列名` 属性访问） |
| `.scalars().all()` | 直接返回第一列（ORM 对象）列表 |
| `.mappings().all()` | 每行转字典，可直接返回 JSON |

> ORM 对象不能直接序列化，需先 `jsonable_encoder()` 转字典。

### 11.6.4 Depends 依赖注入

"取 session / commit / rollback / 关 session" 每个接口都要写一遍。用 `Depends` 抽出去——**你只声明需要什么，FastAPI 负责怎么拿、什么时候清理。**

```python
# app/db/database.py
async def get_session():
    session = session_factory()
    try:
        yield session                  # 暂停，把 session 交给路由函数
        await session.commit()         # 没异常就提交
    except Exception as e:
        await session.rollback()       # 有异常回滚
        raise e                        # 继续抛出，交给全局异常处理器
    finally:
        await session.close()          # 一定执行
```

```python
@app.get("/api/presets", response_model=ApiResponse)
async def load_presets(session: AsyncSession = Depends(get_session)) -> ApiResponse:
    result = await session.execute(Select(AiPreset).order_by(AiPreset.sort_order.asc()))
    return ApiResponse(data=jsonable_encoder(result.scalars().all()))
```

**`yield` 是函数的暂停键：** `return` 交完就死，`yield` 把东西递出去、人还留在屋里，等外面用完再回来收尾。

| 关键字 | 行为 | 函数状态 |
|---|---|---|
| `return` | 返回值，函数结束，局部变量销毁 | 死亡 |
| `yield` | 返回值，函数挂起，保留现场 | 挂起，可继续 |

> 异步下 `await` 只作用于紧跟的表达式，必须 `await session.execute(...)` 拿到结果后再 `.scalars().all()`。

---

## 11.7 项目重构

单文件写到几百行就会失控。这一节讲**怎么把一个 main.py 拆成可维护的项目结构**：先讲拆分思路，再讲三个落地工具（包、APIRouter、lifespan）。

### 11.7.1 拆分模块 vs 拆分包

**方式一：平铺模块**

```text
ai_partner/
  ├── config.py          # AI 交互配置
  ├── database.py        # 数据库连接
  ├── models.py          # ORM 模型
  ├── schemas.py         # Pydantic 模型
  ├── presets_route.py   # 预设相关接口
  ├── sessions_route.py  # 会话相关接口
  ├── chat_route.py      # AI 对话接口
  └── main.py            # 程序入口
```

问题：**模块膨胀**。models.py 现在 3 个模型还好，涨到几十个就没法维护。

**方式二：拆分包**（推荐）

```text
ai_partner/
  ├── app/
  │    ├── db/        # database.py, models.py
  │    ├── routers/   # presets.py, sessions.py, chat.py
  │    ├── schemas/   # schemas.py
  │    ├── utils/     # util.py
  │    └── ai/        # config.py
  ├── static/
  └── main.py
```

> **平铺适合一次性脚本，包结构适合持续演进的项目。** 实践中往往先按方式一拆，不够用再升级到方式二。

每个包必须有 `__init__.py`，在其中用 `__all__` 声明对外暴露的成员：

```python
from .database import get_session, init_db, close_db
from .models import AiSession, AiPreset, AiMessage

__all__ = ["get_session", "AiSession", "AiPreset", "AiMessage", "init_db", "close_db"]
```

> `.` 表示当前包，`..` 表示上一级包。

### 11.7.2 APIRouter

把路由按业务拆到独立文件，不在 main.py 里堆。

```python
# app/routers/sessions.py
from fastapi import Depends, APIRouter

router = APIRouter(prefix="/api", tags=["会话管理"])   # 统一前缀与分组

@router.post("/sessions", summary="创建新会话", response_model=ApiResponse)
async def create_session(request: CreateSessionRequest, session: AsyncSession = Depends(get_session)):
    ...
```

```python
# main.py
from app.routers import presets_router, sessions_router, chat_router

app = FastAPI(...)
app.include_router(presets_router)
app.include_router(sessions_router)
app.include_router(chat_router)
```

好处：**模块化、可复用（统一 prefix/tags/依赖）、可插拔**。重构后 main.py 只剩创建实例、基础配置、启动代码。

### 11.7.3 lifespan 生命周期

**问题**：连接池在模块导入时创建，项目退出时才释放——建得太早，放得太晚。

`lifespan` 让你在**真正启动**和**真正关闭**两个时机执行代码：

```python
from contextlib import asynccontextmanager

@asynccontextmanager
async def start_and_stop(app: FastAPI):
    logging.info("服务器启动，初始化连接池")
    await init_db()
    yield                                   # 暂停，开始接收请求
    logging.info("服务器关闭，释放资源")
    await close_db()

app = FastAPI(..., lifespan=start_and_stop)
```

```python
# app/db/database.py
engine: AsyncEngine = None
session_factory = None

async def init_db():
    global engine, session_factory
    engine = create_async_engine("mysql+aiomysql://root:1234@localhost:3306/ai_partner_db", echo=True)
    session_factory = async_sessionmaker(engine)

async def close_db():
    if engine:
        await engine.dispose()
```

> `yield` 之前是启动逻辑，之后是关闭逻辑。同理适用于加载大模型、预热缓存等只需做一次的重活。

---

# 附录：速查表

按「要做什么 → 怎么写」组织的五张速查表，复习和写代码时直接查。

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

## 附录四：经典坑速查

| 现象 | 原因 | 正确做法 |
|---|---|---|
| `[[0]*3]*3` 改一行全变 | `*` 复制的是同列表的**引用** | `[[0]*3 for _ in range(3)]` |
| `def f(x, lst=[])` 越调越长 | 默认值在**定义时只求值一次** | 默认写 `None`，函数内再建 `[]` |
| `{1, 1.0, True}` 只剩一个 | hash 相等且 `==` 为真即视为同一元素 | 需要区分类型时用 `(type(x), x)` 做键 |
| `a[1:3] = 100` 报 TypeError | 切片赋值右侧必须**可迭代** | 写 `a[1:3] = [100]` |
| 浅拷贝嵌套列表仍互相影响 | `[:]` 只复制外层，内层还是引用 | 用 `copy.deepcopy()` |
| `"a--b".split("-")` 多出空串 | 带参 split 保留空字段 | 空白分隔用**无参** `split()` |

> 这六条是 Python 里容易被"看起来对"绊倒的地方，面试和排错都高频出现。

## 附录五：Web 与数据库

| 需求 | 写法 |
|---|---|
| 创建应用 | `app = FastAPI(title=..., version=...)` |
| 定义 GET 接口 | `@app.get("/users")` |
| 定义 POST 接口 | `@app.post("/users")` |
| 启动服务 | `uvicorn.run(app, host="0.0.0.0", port=8000)` |
| 路径参数 | `@app.get("/sessions/{session_name}")` + 形参同名 |
| 请求体模型 | `class Req(BaseModel): nick_name: str` |
| 响应模型 | `response_model=ApiResponse` |
| 依赖注入 | `session = Depends(get_session)` |
| 取 Request 对象 | `def f(request: Request)` |
| 全局异常处理器 | `@app.exception_handler(Exception)` |
| 返回 JSON 响应 | `JSONResponse(status_code=500, content={...})` |
| 记录日志 | `logging.info(...)` / `logging.error(...)` |
| 关闭访问日志 | `uvicorn.run(..., access_log=False)` |
| 创建引擎 | `create_engine("mysql+pymysql://u:p@host:port/db")` |
| 异步引擎 | `create_async_engine("mysql+aiomysql://...")` |
| 定义 ORM 模型 | `class X(Base): __tablename__ = "x"` |
| 字段映射 | `id: Mapped[int] = mapped_column(Integer, primary_key=True)` |
| 新增 | `session.add(obj); session.commit()` |
| 按主键查 | `session.get(Model, 1)` |
| 条件查 | `session.execute(Select(M).where(M.id == 1)).scalars().all()` |
| 排序分页 | `.order_by(M.time.desc()).offset(0).limit(5)` |
| 修改 | `session.execute(Update(M).where(...).values(...))` |
| 删除 | `session.execute(Delete(M).where(M.id.in_([1,2])))` |
| ORM 转字典 | `jsonable_encoder(obj)` |
| 拆分路由 | `router = APIRouter(prefix="/api", tags=[...])` |
| 挂载路由 | `app.include_router(router)` |
| 生命周期 | `FastAPI(lifespan=start_and_stop)` |
| 上下文管理器 | `@asynccontextmanager` + `yield` |

> 记住这条主线：**Nginx 收请求 → FastAPI 路由 → Depends 拿 session → SQLAlchemy 查库 → Pydantic 序列化 → 返回 JSON**。
