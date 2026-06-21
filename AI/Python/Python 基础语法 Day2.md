> 基于Python官网教程，写的笔记
> https://docs.python.org/zh-cn/3.14/tutorial/controlflow.html

# 流程控制

if 语句
```python
x = int(input('Please enter an integer:'))

if x < 0:
    x = 0
    print('Negative changed to zero')
elif x == 0:
    print('Zero')
elif x == 1:
    print('Single')
else:
    print('More')
```

for 语句
```python
list = [
	{'id': 1, 'name': 'Anna'},
	{'id': 2, 'name': 'Tom'},
	{'id': 3, 'name': 'Jack'}
]
for item in list:
    print(item['id'], item['name'])
```

`range()` 函数，用于生成等差数列
```python
for num in range(5):
  print(num)

# 0
# 1
# 2
# 3
# 4

# 指定起始，结束，步长
for num in range(3, 12, 2):
  print(num)
  
# 3
# 5
# 7
# 9
# 11
```

`break`，`continue` 关键字
```python
for num in range(1, 10):
  if num % 2 == 0:
    continue
  print(num)
  
  if num == 5:
    break
    
# 1
# 3
# 5
```

`for ... else` 语句，`else` 块会在未`break`、`return`的情况下执行
```python
# else 块正常执行
for num in range(1, 5):
  print(num)
else:
  print('执行结束，执行else块')
# 1
# 2
# 3
# 4
# 执行结束，执行else块

# 使用 break 跳过执行
for num in range(1, 5):
  if num == 3:
    break
  print(num)
else:
  print('执行结束，执行else块')
# 1
# 2

# 使用 return 跳过执行
for num in range(1, 5):
  if num == 3:
    return
  print(num)
else:
  print('执行结束，执行else块')
# 1
# 2
```

`pass` 关键字，用于占位（常用于TODO占位，当前还没有实现，但程序必须要有个占位在此处）
```python
def impl():
  """
    todo...
  """
  pass # 如果没有则会报错
```


`match` 语句，能匹配值、数据结构、提取信息。
example 1
```python
# case 1，switch 模式
status = 404
match status:
    case 200:
        print("成功")
    case 404:
        print("未找到")
    case 500 | 502:  # 使用 | (或) 匹配多个值
        print("服务器错误")
    case _:          # 通配符，相当于 default
        print("未知状态")
```
example 2 解构数据
```python
# case 2.1 匹配序列
# 假设我们解析用户输入的命令
command = "drop 魔法剑 治疗药水".split()  # ['drop', '魔法剑', '治疗药水']

match command:
    # 匹配以 "quit" 开头的单元素列表
    case ["quit"]:
        print("退出游戏")
    # 匹配以 "go" 开头，并提取方向
    case ["go", direction]:
        print(f"向 {direction} 走")
    # 匹配以 "drop" 开头，并提取后面所有物品（*objects 会捕获剩余所有元素）
    case ["drop", *objects]:
        print(f"丢弃物品: {', '.join(objects)}")
    # 匹配未知命令
    case _:
        print("未知命令")
        
# case 2.2 匹配映射
data = {"type": "user", "name": "小明", "age": 18}

match data:
    case {"type": "user", "name": user_name}:
        print(f"用户: {user_name}")  # 输出: 用户: 小明
    case {"type": "order", "id": order_id}:
        print(f"订单号: {order_id}")
    case _:
        print("未知数据格式")
        
# case 2.3 匹配类实例
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y

def describe_point(point):
    match point:
        case Point(x=0, y=0):
            return "原点"
        case Point(x=0, y=y):
            return f"在Y轴上, y={y}"
        case Point(x=x, y=y):
            return f"在 ({x}, {y}) 点"
        case _:
            return "不是Point对象"

p = Point(0, 5)
print(describe_point(p))  # 输出: 在Y轴上, y=5
```
example 3，进阶
```python
# case 3.1，守卫
age = 15
match age:
    case x if x < 10:
        print(f"小于10岁: {x}")
    case 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18:
        print("11到18岁")
    case _:
        print("不确定")
        
# case 3.2，as 模式
command = "go north".split()

match command:
    # 正确：两个分支都绑定了 direction 变量
    case ["north", direction] | ["go", direction]:
        print(f"方向是 {direction}")
    # 错误：分支绑定了不同的变量 (x 和 y)
    case [1, x] | [2, y]:
        print("不允许这样")
        
# case 3.3，as 模式搭配守卫实现精确控制
data = {"type": "order", "items": ["apple", "banana"], "total": 15}

match data:
    # 匹配订单，捕获 items 列表，并检查其长度
    case {"type": "order", "items": items_list} as whole_order if len(items_list) > 1:
        print(f"订单有多个物品: {items_list}")
        print(f"完整订单数据: {whole_order}")  # 还可以访问 total 等其他字段
    
    case {"type": "order", "items": [single_item]}:
        print(f"订单只有一个物品: {single_item}")
```

函数定义
>1. 函数第一行多行字符串被视为文档字符串
>2. 函数无返回值的情况下，默认返回`None`
>3. 函数支持默认参数
```python
def fib2(n):  # 返回斐波那契数组直到 n
    """Return a list containing the Fibonacci series up to n."""
    result = []
    a, b = 0, 1
    while a < n:
        result.append(a)    # 见下
        a, b = b, a+b
    return result
    
fib = fib2
fib(10) # [0, 1, 1, 2, 3, 5, 8]
```

函数默认参数
```python

# 默认参数
def ask_ok(prompt, retries=4, reminder='Please try again!'):
    while True:
        reply = input(prompt)
        # in 关键字也可以用于判断序列中是否包含某个值
        if reply in {'y', 'ye', 'yes'}:
            return True
        if reply in {'n', 'no', 'nop', 'nope'}:
            return False
        retries = retries - 1
        if retries < 0:
            raise ValueError('invalid user response')
        print(reminder)
        
# 注意！！！默认值只计算一次。默认值为列表、字典或类实例等可变对象时，会产生与该规则不同的结果。
def f(a, L=[]):
    L.append(a)
    return L

print(f(1)) # [1]
print(f(2)) # [1, 2]
print(f(3)) # [1, 2, 3]

# 不想在后续调用之间共享默认值时，应以如下方式编写函数
def f(a, L=None):
    if L is None:
        L = []
    L.append(a)
    return L
```

函数关键字参数
```python
def parrot(voltage, state='a stiff', action='voom', type='Norwegian Blue'):
    print("-- This parrot wouldn't", action, end=' ')
    print("if you put", voltage, "volts through it.")
    print("-- Lovely plumage, the", type)
    print("-- It's", state, "!")
    
# 正确调用方式
parrot(1000)                                          # 1 个位置参数
parrot(voltage=1000)                                  # 1 个关键字参数
parrot(voltage=1000000, action='VOOOOOM')             # 2 个关键字参数
parrot(action='VOOOOOM', voltage=1000000)             # 2 个关键字参数
parrot('a million', 'bereft of life', 'jump')         # 3 个位置参数
parrot('a thousand', state='pushing up the daisies')  # 1 个位置参数，1 个关键字参数

# 错误调用方式
parrot()                     # 缺失必需的参数
parrot(voltage=5.0, 'dead')  # 关键字参数后存在非关键字参数
parrot(110, voltage=220)     # 同一个参数重复的值
parrot(actor='John Cleese')  # 未知的关键字参数
```
