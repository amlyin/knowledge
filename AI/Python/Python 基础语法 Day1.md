> 基于Python官网教程，写的笔记
> https://docs.python.org/zh-cn/3.14/tutorial/introduction.html

# str 类型

使用 `'` 或者 `"` 包裹，转义使用 `\` 。

字符串可以跨越多行，使用三重引号 `'''` 或者 `"""` 来包裹，行结束符默认会包裹在字符串中，可以在行尾添加`\`来规避此行为。
示例：
```python
>>> print("""
... Usage: thingy [OPTIONS]
...      -h                        Display this usage message
...      -H hostname               Hostname to connect to
... """)

Usage: thingy [OPTIONS]
     -h                        Display this usage message
     -H hostname               Hostname to connect to

>>> print("""\
... Usage: thingy [OPTIONS]
...      -h                        Display this usage message
...      -H hostname               Hostname to connect to
... """)
Usage: thingy [OPTIONS]
     -h                        Display this usage message
     -H hostname               Hostname to connect to

```

字符串可以使用`+` 合并，使用`*` 重复。
```python
'a' + 'b' => 'ab'
('a' + 'b') * 3 => 'ababab'

```

相邻的字符串会被拼接，**不能用于变量或表达式**。
```python
'a' 'b' 'c' => 'abc'
'a''b''c' => 'abc'

text = ('Put several strings within parentheses '
        'to have them joined together.') => 
'Put several strings within parentheses to have them joined together.'

// 用作变量
prefix = 'Py'
prefix 'thon'  # 不能拼接变量和字符串字面值
  File "<stdin>", line 1
    prefix 'thon'
           ^^^^^^
// 用作表达式           
('un' * 3) 'ium'
  File "<stdin>", line 1
    ('un' * 3) 'ium'
               ^^^^^
SyntaxError: invalid syntax
```

字符串支持**索引**与**切片**。
>注意：负数索引从 -1
```python
a = 'abcd'

// 索引
a[0] => 'a'
a[3] = 'd'
a[-1] => 'd'
a[-2] => 'c'

// 切片
a[1:3] => 'bc'
a[1:] => 'bcd'
a[-2:] => 'cd'
a[:3] => 'abc'
a[1:3] => 'bc'
a[1:-2] => 'b'

// 索引不能越界
a[4] => IndexError: string index out of range

// 切片会自动处理越界索引
a[2:100] => 'cd'
a[5:] => ''
```
切片示意：
```text
 +---+---+---+---+---+---+
 | P | y | t | h | o | n |
 +---+---+---+---+---+---+
 0   1   2   3   4   5   6
-6  -5  -4  -3  -2  -1
```

字符串是不能修改的( [immutable](https://docs.python.org/zh-cn/3.14/glossary.html#term-immutable))，为字符串中某个索引位置赋值会报错。
```python
a = 'abcd'
a[0] = 'b'
// TypeError: 'str' object does not support item assignment
```

内置函数 [`len()`](https://docs.python.org/zh-cn/3.14/library/functions.html#len "len") 返回字符串的长度。
```python
a = 'abcd'
len(a) => 4
```

# 列表
使用`[]`包裹，`,` 分割，支持索引、切片。
```python
list = [1, 2, 3, 4, 5]

list[0] => 1
list[0:3] => [1, 2, 3] # 切片操作返回的是新列表（浅拷贝）
```

列表是可变的，支持合并
```python
list = [1, 2, 3]

# 合并
new_list = list + [4, 5]
new_list => [1, 2, 3, 4, 5]

# 修改列表元素
new_list[0] = 0
new_list => [0, 2, 3, 4, 5]
```

使用`append()`方法，在列表后追加元素。
```python
list = [1, 2, 3, 4, 5]
list.append(6)
list => [1, 2, 3, 4, 5, 6]
```

列表删除元素、清空列表
```python
list = [1, 2, 3, 4, 5]

// 删除元素
list[1:2] = [] # list => [1, 3, 4, 5]

// 清空列表，通过删除所有元素
list[:] = [] # list => []

// 通过指向新的列表内存地址，达到清空列表的目的
list = []  # list => []
```

`len()` 函数也可以用作列表。
```python
list = [1, 2, 3, 4, 5]
len(list) => 5
```