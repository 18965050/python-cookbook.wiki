## 函数

### 可接受任意数量参数的函数
为了能让一个函数接受任意数量的位置参数，可以使用一个`*`参数; 为了接受任意数量的关键字参数，使用一个以 `**` 开头的参数;如果你还希望某个函数能同时接受任意数量的位置参数和关键字参数，可以同时使用`*`和`**`。
```python
# 使用 *
def avg(first, *rest):
	return (first + sum(rest)) / (1 + len(rest))
# Sample use
avg(1, 2) # 1.5
avg(1, 2, 3, 4) # 2.5

# 使用 **和 *
def anyargs(*args, **kwargs):
	print(args) # A tuple
	print(kwargs) # A dict
```

`**`参数只能出现在最后一个参数。 有一点要注意的是，在`*`参数后面仍然可以定义其他参数
```python
def a(x, *args, y):
	pass

def b(x, *args, y, **kwargs):
	pass
```

### 希望函数的某些参数强制使用关键字参数传递
将强制关键字参数放到某个`*`参数或者单个`*`后面就能达到这种效果
```python
def recv(maxsize, *, block):
	'Receives a message'
	pass

recv(1024, True) # TypeError
recv(1024, block=True) # Ok
```

### 给函数参数增加元信息
使用函数参数注解是一个很好的办法，它能提示程序员应该怎样正确使用这个函数。
```python
def add(x:int, y:int) -> int:
return x + y
```

python解释器不会对这些注解添加任何的语义。它们不会被类型检查，运行时跟没有加注解之前的效果也没有任何差距。 然而，对于那些阅读源码的人来讲就很有帮助啦。第三方工具和框架可能会对这些注解添加语义。同时它们也会出现在文档中。
```python
help(add)

#输出
Help on function add in module __main__:
add(x: int, y: int) -> int
```

### 返回多个值的函数
return 一个元组(tuple)
```python
def myfun():
	return 1,2,3
```

### 定义有默认参数的函数
直接在函数定义中给参数指定一个默认值，**并放到参数列表最后就行了**。
```python
def spam(a, b=42):
	print(a, b)

spam(1) # Ok. a=1, b=42
spam(1, 2) # Ok. a=1, b=2
```

如果默认参数是一个可修改的容器比如一个列表、集合或者字典，可以使用None作为默认值
```python
# Using a list as a default value
def spam(a, b=None):
	if b is None:
		b = []
	...
```

如果你并不想提供一个默认值，而是想仅仅测试下某个默认参数是不是有传递进来,可以
```python
_no_value = object()
def spam(a, b=_no_value):
	if b is _no_value:
		print('No b value supplied')
	...

# 测试
spam(1)		# No b value supplied
spam(1, 2)  # b = 2
spam(1, None) # b = None
```

注意:
- 默认参数的值仅仅在函数定义的时候赋值一次

	```python
	x = 42
	def spam(a, b=x):
		print(a, b)

	spam(1)  	# 1 42
	x = 23 # Has no effect
	spam(1)		# 1 42
	```

- 默认参数的值应该是不可变的对象，比如None、True、False、数字或字符串. 千万不要写如下代码:

	```python
	def spam(a, b=[]):
		print(b)
		return b
	
	# 测试
	x = spam(1)
	print(x)	# []

	x.append(99)
	x.append('Yow!')
	spam(1)	# [99, 'Yow!']
	```

- 测试None值时使用is关键字,而不要使用not关键字, 因为其他数据(比如False, 0, ""等)都可以看做False

### 定义匿名或内联函数
使用lambda表达式
```python
add = lambda x, y: x + y

add(2,3)	# 5
```

lambda表达式典型的使用场景是排序或数据reduce等. 但是它的使用是有限制的。 你只能指定单个表达式，它的值就是最后的返回值。也就是说不能包含其他的语言特性了， 包括多个语句、条件表达式、迭代以及异常处理等等

### 让lambda表达式在定义时捕获到变量的值
先看一个例子
```python
x = 10
a = lambda y: x + y
x = 20
b = lambda y: x + y

a(10)	#20? 30? 输出是30
b(10)	# 30
```

上面的例子说明lambda表达式参数绑定是在运行时, 而不是在定义时. 如果需要在定义时绑定lambda表达式的参数, 可以将此参数设置为默认参数,因为默认参数是在函数定义时进行赋值, 且仅有一次的
```python
x = 10
a = lambda y, x=x: x + y
x = 20
b = lambda y, x=x: x + y

a(10)	#20? 30? 输出为20
b(10) 	#30
```

### 减少函数调用时的参数个数
以使用 functools.partial()
```python
def spam(a, b, c, d):
	print(a, b, c, d)

from functools import partial

s1 = partial(spam, 1) # a = 1
s1(2, 3, 4)		# 1 2 3 4
s1(4, 5, 6)		# 1 4 5 6

s2 = partial(spam, d=42) # d = 42
s2(1, 2, 3)		# 1 2 3 42
s2(4, 5, 5)		# 4 5 5 42

s3 = partial(spam, 1, 2, d=42) # a = 1, b = 2, d = 42
s3(3)		# 1 2 3 42
```

### 将单方法的类转换为函数
使用闭包来将单个方法的类转换成函数
```python
# 单方法类
from urllib.request import urlopen

class UrlTemplate:
	def __init__(self, template):
		self.template = template

	def open(self, **kwargs):
		return urlopen(self.template.format_map(kwargs))

# Example use. Download stock data from yahoo
yahoo = UrlTemplate('http://finance.yahoo.com/d/quotes.csv?s={names}&f={fields}')
for line in yahoo.open(names='IBM,AAPL,FB', fields='sl1c1v'):		#类方法调用
	print(line.decode('utf-8'))

# 闭包实现
def urltemplate(template):
	def opener(**kwargs):
		return urlopen(template.format_map(kwargs))
	return opener

# Example use
yahoo = urltemplate('http://finance.yahoo.com/d/quotes.csv?s={names}&f={fields}')
for line in yahoo(names='IBM,AAPL,FB', fields='sl1c1v'):		#函数调用
	print(line.decode('utf-8'))
```

### 实现带额外状态信息的回调函数
先看个例子
```python
def apply_async(func, args, *, callback):
	# Compute the result
	result = func(*args)
	
	# Invoke the callback with the result
	callback(result)

def print_result(result):
	print('Got:', result)

def add(x, y):
	return x + y

apply_async(add, (2, 3), callback=print_result)		# Got: 5
apply_async(add, ('hello', 'world'), callback=print_result	# Got: helloworld
```

上述例子的问题是回调函数print_result只接受一个参数, 不能再传入其他信息. 尤其是不能表示有状态的变量.解决这个问题,可以
```python
# 使用类
class ResultHandler:
	def __init__(self):
		self.sequence = 0
	
	def handler(self, result):
		self.sequence += 1
		print('[{}] Got: {}'.format(self.sequence, result))

r = ResultHandler()
apply_async(add, (2, 3), callback=r.handler)		# [1] Got: 5
apply_async(add, ('hello', 'world'), callback=r.handler)	# [2] Got: helloworld

# 使用闭包
def make_handler():
	sequence = 0

	def handler(result):
		nonlocal sequence
		sequence += 1
		print('[{}] Got: {}'.format(sequence, result))
	return handler

handler = make_handler()
apply_async(add, (2, 3), callback=handler)	# [1] Got: 5
apply_async(add, ('hello', 'world'), callback=handler)	# [2] Got: helloworld

# 使用携程
def make_handler():
	sequence = 0
	while True:
		result = yield
		sequence += 1
		print('[{}] Got: {}'.format(sequence, result))
```