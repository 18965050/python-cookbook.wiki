## 元编程

### 在函数上添加包装器
以定义一个装饰器函数
```python
import time
from functools import wraps

def timethis(func):
    @wraps(func)			#这里wraps装饰器可以去掉, 加在这是为了保留原始函数的元信息. 比如注释等等
    def wrapper(*args, **kwargs):
        start = time.time()
        r = func(*args, **kwargs)
        end = time.time()
        print(func.__name__, end - start)
        return r
    return wrapper

@timethis				# 等价于 countdown=timethis(countdown)
def countdown(n):
    while n > 0:
        n -= 1

countdown(100000)
```

顺便说一下，内置的装饰器比如 @staticmethod, @classmethod,@property 原理也是一样的。
```python
class A:
	@classmethod
	def method(cls):
		pass

# B等价于A
class B:
	# Equivalent definition of a class method
	def method(cls):
		pass
	method = classmethod(method)
```

### 创建装饰器时保留函数元信息
任何时候你定义装饰器的时候，都应该使用 functools 库中的 @wraps 装饰器来注解底层包装函数。 @wraps会保留被包装函数的所有信息, 其还有另一个特性, 及可以通过属性 `__wrapped__` 直接访问被包装函数。
```python
countdown.__wrapped__(100000)
```

### 解除一个装饰器
通过@wrapper的`__wrapped__` 属性

### 定义一个带参数的装饰器
通过定义两层的闭包实现
```python
from functools import wraps
import logging

def logged(level, name=None, message=None):
    '''
    Add logging to a function.  level is the logging
    level, name is the logger name, and message is the
    log message.  If name and message aren't specified,
    they default to the function's module and name.
    '''
    def decorate(func):
        logname = name if name else func.__module__
        log = logging.getLogger(logname)
        logmsg = message if message else func.__name__

        @wraps(func)
        def wrapper(*args, **kwargs):
            log.log(level, logmsg)
            return func(*args, **kwargs)
        return wrapper
    return decorate

# Example use
@logged(logging.DEBUG)
def add(x, y):
    return x + y

@logged(logging.CRITICAL, 'example')
def spam():
    print('Spam!')

if __name__ == '__main__':
    import logging
    logging.basicConfig(level=logging.DEBUG)
    print(add(2,3))
    spam()

```

### 你想写一个装饰器来包装一个函数，并且允许用户提供参数在运行时控制装饰器行为
引入一个访问函数，使用 nolocal 来修改内部变量。 然后这个访问函数被作为一个属性赋值给包装函数。
```python
from functools import wraps, partial
import logging

def attach_wrapper(obj, func=None):
    if func is None:
        return partial(attach_wrapper, obj)
    setattr(obj, func.__name__, func)
    return func

def logged(level, name=None, message=None):
    '''
    Add logging to a function.  level is the logging
    level, name is the logger name, and message is the
    log message.  If name and message aren't specified,
    they default to the function's module and name.
    '''
    def decorate(func):
        logname = name if name else func.__module__
        log = logging.getLogger(logname)
        logmsg = message if message else func.__name__

        @wraps(func)
        def wrapper(*args, **kwargs):
            log.log(level, logmsg)
            return func(*args, **kwargs)

        # Attach setter functions
        @attach_wrapper(wrapper)
        def set_level(newlevel):			#通过attach_wrapper来修改函数的参数
            nonlocal level
            level = newlevel

        @attach_wrapper(wrapper)			#通过attach_wrapper来修改函数的参数
        def set_message(newmsg):
            nonlocal logmsg
            logmsg = newmsg

        return wrapper
    return decorate

# Example use
@logged(logging.DEBUG)
def add(x, y):
    return x + y

@logged(logging.CRITICAL, 'example')
def spam():
    print('Spam!')

# Example involving multiple decorators

import time
def timethis(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        start = time.time()
        r = func(*args, **kwargs)
        end = time.time()
        print(func.__name__, end - start)
        return r
    return wrapper

@timethis
@logged(logging.DEBUG)
def countdown(n):
    while n > 0:
        n -= 1


@logged(logging.DEBUG)
@timethis
def countdown2(n):
    while n > 0:
        n -= 1

if __name__ == '__main__':
    import logging
    logging.basicConfig(level=logging.DEBUG)
    print(add(2, 3))

    # Change the log message
    add.set_message('Add called')
    print(add(2, 3))

    # Change the log level
    add.set_level(logging.WARNING)
    print(add(2, 3))

    countdown(100000)
    countdown.set_level(logging.CRITICAL)
    countdown(100000)

    countdown2(100000)
    countdown2.set_level(logging.CRITICAL)
    countdown2(100000)

```

### 实现带可选参数的装饰器
在装饰器函数上定义参数的默认值.

注意:
```python
@logged
def add(x, y):
	...

#等价于
add=logged(add)

@logged(level=logging.CRITICAL, name='example')
def spam():
	...
#等价于
spam = logged(level=logging.CRITICAL, name='example')(spam)
```

### 你想在类中定义装饰器，并将其作用在其他函数或方法上
在类里面定义装饰器很简单，但是你首先要确认它的使用方式。比如到底是作为一个实例方法还是类方法。
```python
from functools import wraps

class A:
    # Decorator as an instance method
    def decorator1(self, func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            print('Decorator 1')
            return func(*args, **kwargs)
        return wrapper

    # Decorator as a class method
    @classmethod
    def decorator2(cls, func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            print('Decorator 2')
            return func(*args, **kwargs)
        return wrapper

# Example
# As an instance method
a = A()

@a.decorator1
def spam():
    pass

# As a class method
@A.decorator2
def grok():
    pass

spam()
grok()
```

注意上述类方法装饰器. A.decorator1()为实例方法装饰器, 多了个self实例参数; A.decorator2()为类方法装饰器, 多了个cls类参数. 

对于类里面定义的包装器还有一点比较难理解，就是在涉及到继承的时候。 例如，假设你想让在A中定义的装饰器作用在子类B中。你需要像下面这样写：
```python
class B(A):
	@A.decorator2
	def bar(self):
		pass
```
也就是说，装饰器要被定义成类方法并且你必须显式的使用父类名去调用它。 你不能使用 @B.decorator2 ，因为在方法定义时，这个类B还没有被创建。

### 你想使用一个装饰器去包装函数，但是希望返回一个可调用的实例。 你需要让你的装饰器可以同时工作在类定义的内部和外部
为了将装饰器定义成一个实例，你需要确保它实现了 `__call__()` 和 `__get__()` 方法。
```python
# Example of defining a decorator as a class
import types
from functools import wraps
       
class Profiled:
    def __init__(self, func):
        wraps(func)(self)
        self.ncalls = 0

    def __call__(self, *args, **kwargs):
        self.ncalls += 1
        return self.__wrapped__(*args, **kwargs)

    def __get__(self, instance, cls):
        if instance is None:
            return self
        else:
            return types.MethodType(self, instance)

# Example

@Profiled			# 调用Profiled.__call__()
def add(x, y):
    return x + y

class Spam:
    @Profiled		# # 调用Profiled.__get__()
    def bar(self, x):
        print(self, x)

if __name__ == '__main__':
    print(add(2,3))
    print(add(4,5))
    print('ncalls:', add.ncalls)

    s = Spam()
    s.bar(1)
    s.bar(2)
    s.bar(3)
    print('ncalls:', Spam.bar.ncalls)

```

### 为类和静态方法提供装饰器
给类或静态方法提供装饰器是很简单的，不过要确保装饰器在 @classmethod 或@staticmethod 之前。
```python
import time
from functools import wraps

# A simple decorator
def timethis(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        start = time.time()
        r = func(*args, **kwargs)
        end = time.time()
        print(end-start)
        return r
    return wrapper

# Class illustrating application of the decorator to different kinds of methods
class Spam:
    @timethis
    def instance_method(self, n):
        print(self, n)
        while n > 0:
            n -= 1

    @classmethod
    @timethis
    def class_method(cls, n):
        print(cls, n)
        while n > 0:
            n -= 1

    @staticmethod
    @timethis
    def static_method(n):
        print(n)
        while n > 0:
            n -= 1

if __name__ == '__main__':
    s = Spam()
    s.instance_method(10000000)
    Spam.class_method(10000000)
    Spam.static_method(10000000)

```


### 装饰器为被包装函数增加参数
可以使用关键字参数来给被包装函数增加额外参数. 注意, 这种做法并不常见
```python
from functools import wraps

def optional_debug(func):
	@wraps(func)
	def wrapper(*args, debug=False, **kwargs):
		if debug:
			print('Calling', func.__name__)
		return func(*args, **kwargs)

	return wrapper

@optional_debug
def spam(a,b,c):
	print(a,b,c)

spam(1,2,3, debug=True)

#输出
Calling spam
1 2 3
```

### 你想通过反省或者重写类定义的某部分来修改它的行为，但是你又不希望使用继承或元类的方式
```python
def log_getattribute(cls):
    # Get the original implementation
    orig_getattribute = cls.__getattribute__

    # Make a new definition
    def new_getattribute(self, name):
        print('getting:', name)
        return orig_getattribute(self, name)

    # Attach to the class and return
    cls.__getattribute__ = new_getattribute
    return cls

# Example use
@log_getattribute
class A:
    def __init__(self,x):
        self.x = x
    def spam(self):
        pass

if __name__ == '__main__':
    a = A(42)
    print(a.x)
    a.spam()

#输出
getting: x
42
getting: spam
```

### 使用元类控制实例的创建
```python
#只能通过静态方法调用, 不能创建实例对象

class NoInstances(type):
    def __call__(self, *args, **kwargs):
        raise TypeError("Can't instantiate directly")

class Spam(metaclass=NoInstances):
    @staticmethod
    def grok(x):
        print('Spam.grok')

if __name__ == '__main__':
    try:
        s = Spam()
    except TypeError as e:
        print(e)

    Spam.grok(42)

```

通过元类实现单例模式
```python
class Singleton(type):
    def __init__(self, *args, **kwargs):
        self.__instance = None
        super().__init__(*args, **kwargs)

    def __call__(self, *args, **kwargs):
        if self.__instance is None:
            self.__instance = super().__call__(*args, **kwargs)
            return self.__instance
        else:
            return self.__instance

class Spam(metaclass=Singleton):
    def __init__(self):
        print('Creating Spam')

if __name__ == '__main__':
    a = Spam()
    b = Spam()
    print(a is b)

#输出
True
```

如果不使用元类，你可能需要将类隐藏在某些工厂函数后面. 比如:
```python
class _Spam:
	def __init__(self):
		print('Creating Spam')

_spam_instance = None

def Spam():
	global _spam_instance
	if _spam_instance is not None:
		return _spam_instance
	else:
		_spam_instance = _Spam()
	return _spam_instance
```

### 你想定义一个元类，允许类定义时提供可选参数，这样可以控制或配置类型的创建过程
为了使元类支持这些关键字参数，你必须确保在 `__prepare__()` , `__new__()` 和`__init__()` 方法中 都使用强制关键字参数。
`__prepare__()` 方法在所有类定义开始执行前首先被调用，用来创建类命名空间。 通常来讲，这个方法只是简单的返回一个字典或其他映射对象。`__new__()` 方法被用来实例化最终的类对象。它在类的主体被执行完后开始执行。`__init__()` 方法最后被调用，用来执行其他的一些初始化工作。

### *args和**kwargs的强制参数签名
对任何涉及到操作函数调用签名的问题，你都应该使用 inspect 模块中的签名特性。 我们最主要关注两个类： Signature 和 Parameter 。
```python
from inspect import Signature, Parameter

parms = [ Parameter('x', Parameter.POSITIONAL_OR_KEYWORD),
           Parameter('y', Parameter.POSITIONAL_OR_KEYWORD, default=42),
          Parameter('z', Parameter.KEYWORD_ONLY, default=None) ]

sig = Signature(parms)			# 签名定义
print(sig)						# (x, y=42, *, z=None)

def func(*args, **kwargs):
    bound_values = sig.bind(*args, **kwargs)	# 签名和参数绑定
    for name, value in bound_values.arguments.items():
        print(name,value)

func(1, 2, z=3)
func(1)
func(1, z=3)
func(y=2, x=1)
# func(1, 2, 3, 4)
```

### 在类上强制使用编程规约
如果你想监控类的定义，通常可以通过定义一个元类。一个基本元类通常是继承自 type并重定义它的 `__new__()` 方法 或者是 `__init__()` 方法。

### 以编程方式定义类
使用函数 types.new_class() 来初始化新的类对象
```python
# Methods
def __init__(self, name, shares, price):
    self.name = name
    self.shares = shares
    self.price = price

def cost(self):
    return self.shares * self.price

cls_dict = {
    '__init__' : __init__,
    'cost' : cost,
}

# Make a class
import types

Stock = types.new_class('Stock', (), {}, lambda ns: ns.update(cls_dict))

if __name__ == '__main__':
    s = Stock('ACME', 50, 91.1)
    print(s)
    print(s.cost())
```

### 在定义的时候初始化类的成员
使用 `__new__()` 方法.跟 `__init__()` 不同的是， `__new__()` 方法在实例被创建之前被触发。 由于元组是不可修改的，所以一旦它们被创建了就不可能对它做任何改变。而 `__init__()` 会在实例创建的最后被触发.


### 定义上下文管理器的简单方法
实现一个新的上下文管理器的最简单的方法就是使用 contexlib 模块中的@contextmanager 装饰器。
```python
import time
from contextlib import contextmanager

@contextmanager
def timethis(label):
    start = time.time()
    try:
        yield
    finally:
        end = time.time()
        print('{}: {}'.format(label, end - start))

# Example use
with timethis('counting'):
    n = 10000000
    while n > 0:
        n -= 1

```

在函数 timethis() 中， yield 之前的代码会在上下文管理器中作为 `__enter__()` 方法执行， 所有在 yield 之后的代码会作为 `__exit__()` 方法执行。 如果出现了异常，异常会在yield语句那里抛出。

通常情况下，如果要写一个上下文管理器，你需要定义一个类，里面包含一个`__enter__()` 和一个 `__exit__()` 方法
```python
import time

class timethis:
	def __init__(self, label):
		self.label = label
	
	def __enter__(self):
		self.start = time.time()
	
	def __exit__(self, exc_ty, exc_val, exc_tb):
		end = time.time()
		print('{}: {}'.format(self.label, end - self.start))
```

### 在局部变量域中执行代码
先看个例子
```python
def test():
	a = 13
	exec('b = a + 1')
	print(b)

test()		# 抛出 NameError
```

为了修正这样的错误，你需要在调用 exec() 之前使用 locals() 函数来得到一个局部变量字典。
```python
def test():
	a = 13
	loc = locals()
	exec('b = a + 1')
	b = loc['b']
	print(b)

test()		# 14
```

### 拆解Python字节码
dis 模块可以被用来输出任何Python函数的反编译结果