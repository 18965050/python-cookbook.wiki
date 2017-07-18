## 数据结构和算法

### 解压一个N个元素的tuple到N个变量中
使用tuple的pack和unpack特性
```python
p = (4, 5)
x, y = p
```

注意: 
- 变量个数需要和tuple元素的个数一致.
- 任何对象, 只要是可迭代的,都可使用这种方式. 比如string
- 如果其中某个值不想要, 可赋值给变量"_"

	```python
	data = [ 'ACME', 50, 91.1, (2012, 12, 21) ]
	_, shares, price, _ = data
	```

### 如何解压一个N个元素的tuple到少于N个变量中
使用星号(*)表达式
```python
record = ('Dave', 'dave@example.com', '773-555-1212', '847-555-1212')
name, email, *phone_numbers = user_record
```

注意: 
- 星号变量可以在第一个, 中间或最后一个.
- 星号变量代表的是一个list; 当没有多余的值赋值给星号变量时,星号变量为空list  
- 当不需要某个星号变量时, 可将变量名定义为 `*_`
 
### 在迭代操作或者其他操作的时候，怎样只保留最后有限几个元素的历史记录
使用collections.deque
- deque有一个参数(maxlen), 用于创建长度固定的队列. 当队列满时,而有新的元素加入, 则最早的元素会被删除
- deque常用操作方法:append(添加到尾部), appendleft(添加到头部), pop(从尾部取出), popleft(从头部取出)

### 找出最大或最小的N个元素
使用heapq.nlargest / heapq.smallest 方法
```python
import heapq
nums = [1, 8, 2, 23, 7, -4, 18, 23, 42, 37, 2]
print(heapq.nlargest(3, nums)) # Prints [42, 37, 23]
print(heapq.nsmallest(3, nums)) # Prints [-4, 1, 2]
```
heapq模块的nlargest/nsmallest方法工作原理为: 现将集合转变为排序heap, 再通过分片操作(:)进行截取

### 实现一个优先级队列
利用heapq来实现

### 怎样实现一个键对应多个值的字典(也叫 multidict)
使用collections.defaultdict
```python
from collections import defaultdict
d = defaultdict(list)		#value为list对象
d['a'].append(1)
d['a'].append(2)
d['b'].append(4)

d = defaultdict(set)		#value为set对象
d['a'].add(1)
d['a'].add(2)
d['b'].add(4)
```

如果不使用defaultdict, 代码可能会这么写:
```python
d = {}
for key, value in pairs:
	if key not in d:
		d[key] = []
	d[key].append(value)
```

### 如何创建一个保持元素插入顺序的dict
使用collections.OrderedDict
```python
from collections import OrderedDict

def ordered_dict():
    d = OrderedDict()
    d['foo'] = 2
    d['bar'] = 1
    d['spam'] = 3
    d['grok'] = 4
    # Outputs "foo 1", "bar 2", "spam 3", "grok 4"
    for key in d:
        print(key, d[key])

ordered_dict()
```

- OrderedDict 内部维护着一个根据键插入顺序排序的双向链表。每次当一个新的元素插入进来的时候,它会被放到链表的尾部。对于一个已经存在的键的重复赋值不会改变键的顺序。 ，
- 一个 OrderedDict 的大小是一个普通字典的两倍，因为它内部维护着另外一个链表

### 如何依据dict的值进行排序
通过zip()方法将dict中的key和value反转来实现. 
```python
min_price = min(zip(prices.values(), prices.keys()))
max_price = max(zip(prices.values(), prices.keys()))
```

### 如何查找两个dict的相同处(key, value等)
通过dict的keys(), value()或items()等方法拿到key, value或item, 再进行操作计算

### 如何删除集合中相同重复元素并保证顺序
不能直接通过set()函数将集合转变成set对象, 因为set不保证元素顺序. 可通过generator函数来解决
```python
def dedupe(items, key=None):
	seen = set()
	for item in items:
		val = item if key is None else key(item)
		if val not in seen:
			yield item
			seen.add(val)
```

### 统计一个集合中元素出现的次数
使用 collections.Counter
```python
words = [
'look', 'into', 'my', 'eyes', 'look', 'into', 'my', 'eyes',
'the', 'eyes', 'the', 'eyes', 'the', 'eyes', 'not', 'around', 'the',
'eyes', "don't", 'look', 'around', 'the', 'eyes', 'look', 'into',
'my', 'eyes', "you're", 'under'
]
from collections import Counter
word_counts = Counter(words)
# 出现频率最高的3个单词
top_three = word_counts.most_common(3)
print(top_three)
# Outputs [('eyes', 8), ('the', 5), ('look', 4)]
```
另外, Counter重载了运算操作符(+/-等), 可进行运算操作

### 通过某个关键字排序一个字典列表
使用operator 模块的 itemgetter 函数
```python
rows = [
	{'fname': 'Brian', 'lname': 'Jones', 'uid': 1003},
	{'fname': 'David', 'lname': 'Beazley', 'uid': 1002},
	{'fname': 'John', 'lname': 'Cleese', 'uid': 1001},
	{'fname': 'Big', 'lname': 'Jones', 'uid': 1004}
]

from operator import itemgetter
rows_by_fname = sorted(rows, key=itemgetter('fname'))
rows_by_uid = sorted(rows, key=itemgetter('uid'))
print(rows_by_fname)
print(rows_by_uid)
```

### 排序不支持原生比较的对象
通过sorted()方法的key参数, 此参数可以设定为自定义的排序方法或lambda方法

### 通过某个字段将记录分组
使用itertools.groupby()
```python
rows = [
{'address': '5412 N CLARK', 'date': '07/01/2012'},
{'address': '5148 N CLARK', 'date': '07/04/2012'},
{'address': '5800 E 58TH', 'date': '07/02/2012'},
{'address': '2122 N CLARK', 'date': '07/03/2012'},
{'address': '5645 N RAVENSWOOD', 'date': '07/02/2012'},
{'address': '1060 W ADDISON', 'date': '07/02/2012'},
{'address': '4801 N BROADWAY', 'date': '07/01/2012'},
{'address': '1039 W GRANVILLE', 'date': '07/04/2012'},
]

from operator import itemgetter
from itertools import groupby

# Sort by the desired field first
rows.sort(key=itemgetter('date'))

# Iterate in groups
for date, items in groupby(rows, key=itemgetter('date')):
	print(date)
	for i in items:
		print(' ', i)

#输出
07/01/2012
{'date': '07/01/2012', 'address': '5412 N CLARK'}
{'date': '07/01/2012', 'address': '4801 N BROADWAY'}
07/02/2012
{'date': '07/02/2012', 'address': '5800 E 58TH'}
{'date': '07/02/2012', 'address': '5645 N RAVENSWOOD'}
{'date': '07/02/2012', 'address': '1060 W ADDISON'}
07/03/2012
{'date': '07/03/2012', 'address': '2122 N CLARK'}
07/04/2012
{'date': '07/04/2012', 'address': '5148 N CLARK'}
{'date': '07/04/2012', 'address': '1039 W GRANVILLE'}
```

### 集合数据过滤
最简单的方式是使用comprehension:
```python
mylist = [1, 4, -5, 10, -7, 2, 3, -1]
[n for n in mylist if n > 0]	#注意: 是中括号
```
如果考虑到集合结果很大,会消耗很多内存情况下, 可结合使用generator:
```python
pos = (n for n in mylist if n > 0)	#注意: 是小括号
for x in pos:
	...
```
另外, 也可以考虑使用filter()方法

### 从dict中截取子集
最简单的方式是通过comprehension:
```python
prices = {
	'ACME': 45.23,
	'AAPL': 612.78,
	'IBM': 205.55,
	'HPQ': 37.20,
	'FB': 10.75
}
p1 = {key: value for key, value in prices.items() if value > 200}
```

### 映射名称到序列元素
序列元素一般是通过下标访问的, 但这样不太直观. 一个解决方法可通过collections.namedtuple()函数
```python
from collections import namedtuple
Subscriber = namedtuple('Subscriber', ['addr', 'joined'])
sub = Subscriber('jonesy@example.com', '2012-10-19')
print(sub)
print(sub.addr)
print(sub.joined)
addr, joined = sub
print(addr)
print(joined)

#输出
Subscriber(addr='jonesy@example.com', joined='2012-10-19')
jonesy@example.com
2012-10-19
jonesy@example.com
2012-10-19
```
从上例中可以看出, namedtuple和dict很像, 但namedtuple是不可变类, 不能改变内部的元素. 如果需要更改namedtuple元素, 可通过_replace()方法.

### 转换并同时计算数据
简单的方式可通过generator表达式
```python
nums = [1, 2, 3, 4, 5]
s = sum(x * x for x in nums)
```

### 合并多个dict
简单的可以使用collections.ChainMap
```python
a = {'x': 1, 'z': 3 }
b = {'y': 2, 'z': 4 }

from collections import ChainMap
c = ChainMap(a,b)
print(c['x']) # Outputs 1 (from a)
print(c['y']) # Outputs 2 (from b)
print(c['z']) # Outputs 3 (from a)
```