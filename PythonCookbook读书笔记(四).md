## 迭代器与生成器

### 遍历一个可迭代对象中的所有元素，但是却不想使用for循环
使用 next() 函数并在代码中捕获 StopIteration 异常
```python
def manual_iter():
	with open('/etc/passwd') as f:
		try:
			while True:
			line = next(f)
			print(line, end='')
		except StopIteration:
			pass
```

### 如何将一个对象转换为可迭代对象
只需要定义一个 `__iter__()` 方法，将迭代操作代理到容器内部的对象上去
```python
class Node:
    def __init__(self, value):
        self._value = value
        self._children = []

    def __repr__(self):
        return 'Node({!r})'.format(self._value)

    def add_child(self, node):
        self._children.append(node)

    def __iter__(self):
        return iter(self._children)

# Example
if __name__ == '__main__':
    root = Node(0)
    child1 = Node(1)
    child2 = Node(2)
    root.add_child(child1)
    root.add_child(child2)
    for ch in root:
        print(ch)
    # Outputs: Node(1), Node(2)
```
Python的迭代器协议需要 `__iter__()` 方法返回一个实现了 `__next__()` 方法的迭代器对象


### 实现一个自定义迭代模式
使用生成器函数实现
```python
def frange(start, stop, increment):
    x = start
    while x < stop:
        yield x
        x += increment

for n in frange(0, 4, 0.5):
    print(n)
```

### 反向迭代
使用内置的 reversed() 函数
```python
a = [1, 2, 3, 4]
for x in reversed(a):
	print(x)
```

反向迭代仅仅当对象的大小可预先确定或者对象实现了 `__reversed__()` 的特殊方法时才能生效。 如果两者都不符合，那你必须先将对象转换为一个列表才行
```python
f = open('somefile')
for line in reversed(list(f)):
	print(line, end='')
```

### 获取一个迭代器生成的切片对象
使用 itertools.islice()
```python
def count(n):
    while True:
        yield n
        n += 1

c = count(0)
import itertools
for x in itertools.islice(c, 10, 20):
    print(x)
```

### 跳过可迭代对象的开始部分
使用itertools.dropwhile()
```python
from itertools import dropwhile
with open('/etc/passwd') as f:
	for line in dropwhile(lambda line: line.startswith('#'), f):
		print(line, end='')
```

### 迭代遍历一个集合中元素的所有可能的排列或组合
使用itertools.permutations()获取所有排列
```python
items = ['a', 'b', 'c']
from itertools import permutations
for p in permutations(items):
	print(p)

#输出
('a', 'b', 'c')
('a', 'c', 'b')
('b', 'a', 'c')
('b', 'c', 'a')
('c', 'a', 'b')
('c', 'b', 'a')
```

如果你想得到指定长度的所有排列，你可以传递一个可选的长度参数
```python
for p in permutations(items, 2):
	print(p)

#输出
('a', 'b')
('a', 'c')
('b', 'a')
('b', 'c')
('c', 'a')
('c', 'b')
```

使用itertools.combinations()得到集合中元素的所有的组合
```python
from itertools import combinations
for c in combinations(items, 3):
	print(c)

#输出
('a', 'b', 'c')

for c in combinations(items, 2):
	print(c)

#输出
('a', 'b')
('a', 'c')
('b', 'c')
```

### 跟踪正在被处理的元素索引
使用enumerate(), 结果返回为(index, item)两个元素组成的tuple
```python
my_list = ['a', 'b', 'c']
for idx, val in enumerate(my_list):
	print(idx, val)

#输出
0 a
1 b
2 c

for idx, val in enumerate(my_list,1):
	print(idx, val)

#输出
1 a
2 b
3 c
```

### 同时迭代多个序列，每次分别从一个序列中取一个元素
使用zip()
```python
xpts = [1, 5, 4, 2, 10, 7]
ypts = [101, 78, 37, 15, 62, 99]
for x, y in zip(xpts, ypts):
	print(x,y)
```

zip(a, b) 会生成一个可返回元组 (x, y) 的迭代器，其中x来自a，y来自b。 一旦其中某个序列到底结尾，迭代宣告结束。 因此迭代长度跟参数中最短序列长度一致。如果想让迭代长度为最长的序列, 可使用itertools.zip_longest()
```python
from itertools import zip_longest
for i in zip_longest(a,b):
	print(i)

#输出
(1, 'w')
(2, 'x')
(3, 'y')
(None, 'z')

for i in zip_longest(a, b, fillvalue=0):
	print(i)

#输出
(1, 'w')
(2, 'x')
(3, 'y')
(0, 'z')
```

### 不同集合上元素的迭代
使用 itertools.chain()
```python
from itertools import chain
a = [1, 2, 3, 4]
b = ['x', 'y', 'z']
for x in chain(a, b):
	print(x)

#输出
1
2
3
4
x
y
z
```
也可以直接使用`+`
```python
a = [1, 2, 3, 4]
b = ['x', 'y', 'z']
for x in a+b:
	print(x)
```

### 展开嵌套的序列
写一个包含 yield from 语句的递归生成器来轻松解决这个问题。
```python
from collections import Iterable

def flatten(items, ignore_types=(str, bytes)):
    for x in items:
        if isinstance(x, Iterable) and not isinstance(x, ignore_types):
            yield from flatten(x)		# 也可以写成 for i in flatten(x):yield i
        else:
            yield x

items = [1, 2, [3, 4, [5, 6], 7], 8]

# Produces 1 2 3 4 5 6 7 8
```