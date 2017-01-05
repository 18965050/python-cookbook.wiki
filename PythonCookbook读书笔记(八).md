## 类和对象

### 改变对象的字符串显示
要改变一个实例的字符串表示，可重新定义它的 `__str__()` 和 `__repr__()` 方法。
- `__repr__()` 方法返回一个实例的代码表示形式，通常用来重新构造这个实例。 内置的`repr()` 函数返回这个字符串，跟我们使用交互式解释器显示的值是一样的。 `__str__()`方法将实例转换为一个字符串，使用 `str()` 或 `print()` 函数会输出这个字符串。

- !r 格式化代码指明输出使用 `__repr__()` 来代替默认的 `__str__()`

- `__repr__()` 生成的文本字符串标准做法是需要让 `eval(repr(x)) == x` 为真。 如果实在不能这样子做，应该创建一个有用的文本表示，并使用 < 和 > 括起来。

- 如果 `__str__()` 没有被定义，那么就会使用 `__repr__()` 来代替输出

```python
class Pair:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __repr__(self):
        return 'Pair({0.x!r}, {0.y!r})'.format(self)	#!r表示使用__repr__()方法字符串表示x,y

    def __str__(self):
        return '({0.x}, {0.y})'.format(self)

p = Pair(3, 4)
p		# Pair(3, 4) 是 __repr__() output
print(p)	# (3, 4) 是 __str__() output		
```

### 如何通过 format() 函数和字符串方法使得一个对象能支持自定义的格式化
为了自定义字符串的格式化，我们需要在类上面定义 `__format__()` 方法
```python
_formats = {
    'ymd' : '{d.year}-{d.month}-{d.day}',
    'mdy' : '{d.month}/{d.day}/{d.year}',
    'dmy' : '{d.day}/{d.month}/{d.year}'
    }

class Date:
    def __init__(self, year, month, day):
        self.year = year
        self.month = month
        self.day = day

    def __format__(self, code):
        if code == '':
            code = 'ymd'
        fmt = _formats[code]
        return fmt.format(d=self)

d = Date(2012, 12, 21)
format(d)							# '2012-12-21'
format(d, 'mdy')					# '12/21/2012'
'The date is {:ymd}'.format(d)		# 'The date is 2012-12-21'
'The date is {:mdy}'.format(d)		# 'The date is 12/21/2012'	
```

### 让对象支持上下文管理协议(with语句)
为了让一个对象兼容 with 语句，你需要实现 `__enter__()` 和 `__exit__()` 方法。
```python
from socket import socket, AF_INET, SOCK_STREAM

class LazyConnection:
    def __init__(self, address, family=AF_INET, type=SOCK_STREAM):
        self.address = address
        self.family = AF_INET
        self.type = SOCK_STREAM
        self.sock = None

    def __enter__(self):
        if self.sock is not None:
            raise RuntimeError('Already connected')
        self.sock = socket(self.family, self.type)
        self.sock.connect(self.address)
        return self.sock
		
    def __exit__(self, exc_ty, exc_val, tb):
        self.sock.close()
        self.sock = None

if __name__ == '__main__':
    from functools import partial

    c = LazyConnection(('www.python.org', 80))
    # Connection closed
    with c as s:
        # c.__enter__() executes: connection open
        s.send(b'GET /index.html HTTP/1.0\r\n')
        s.send(b'Host: www.python.org\r\n')
        s.send(b'\r\n')
        resp = b''.join(iter(partial(s.recv, 8192), b''))
        # c.__exit__() executes: connection closed

    print('Got %d bytes' % len(resp))

```

不管 with 代码块中发生什么，上面的控制流都会执行完，就算代码块中发生了异常也是一样的。 事实上， `__exit__()` 方法的第三个参数包含了异常类型、异常值和追溯信息(如果有的话)。 `__exit__()` 方法能自己决定怎样利用这个异常信息，或者忽略它并返回一个None值。 如果 `__exit__()` 返回 True ，那么异常会被清空，就好像什么都没发生一样，with 语句后面的程序继续在正常执行。

注意上面的例子中LazyConnection with语句不能再嵌套LazyConnection with语句, 否则会抛出 `RuntimeError('Already connected')` 异常. 如果要求支持, 可如下实现
```python
from socket import socket, AF_INET, SOCK_STREAM

class LazyConnection:
    def __init__(self, address, family=AF_INET, type=SOCK_STREAM):
        self.address = address
        self.family = AF_INET
        self.type = SOCK_STREAM
        self.connections = []

    def __enter__(self):
        sock = socket(self.family, self.type)
        sock.connect(self.address)
        self.connections.append(sock)
        return sock
                
    def __exit__(self, exc_ty, exc_val, tb):
        self.connections.pop().close()
```

### 创建大量对象时节省内存方法
对于主要是用来当成简单的数据结构的类而言，你可以通过给类添加 `__slots__` 属性来极大的减少实例所占的内存
```python
class Date:
	__slots__ = ['year', 'month', 'day']

	def __init__(self, year, month, day):
		self.year = year
		self.month = month
		self.day = day
```

当你定义 `__slots__` 后，Python就会为实例使用一种更加紧凑的内部表示。 实例通过一个很小的固定大小的数组来构建，而不是为每个实例定义一个字典，这跟元组或列表很类似。 在 `__slots__` 中列出的属性名在内部被映射到这个数组的指定小标上。 使用slots一个不好的地方就是我们不能再给实例添加新的属性了，只能使用在 `__slots__` 中定义的那些属性名。

### 在类中封装属性名
Python程序员不去依赖语言特性去封装数据，而是通过遵循一定的属性和方法命名规约来达到这个效果。 第一个约定是任何以单下划线_开头的名字都应该是内部实现
```python
class A:
	def __init__(self):
		self._internal = 0 # An internal attribute
		self.public = 1 # A public attribute
	
	def public_method(self):
		'''
		A public method
		'''
		pass
	
	def _internal_method(self):
		pass
```

Python并不会真的阻止别人访问内部名称(这里指以单下划线开头的变量), 但是如果你这么做肯定是不好的. python中以两个下划线(`__`)开头的变量为私有变量, 私有变量访问可通过 `_<类名称>__<变量名>` 的方式方法. 私有变量不能通过继承覆盖. 

### 创建可管理的属性
自定义某个属性的一种简单方法是将它定义为一个property。
```python
# Example of managed attributes via properties

class Person:
    def __init__(self, first_name):
        self.first_name = first_name		#注意: 这里不要写成 self._first_name = first_name, 因为self.first_name=first_name会引发first_name @setter

    # Getter function
    @property
    def first_name(self):
        return self._first_name

    # Setter function
    @first_name.setter
    def first_name(self, value):
        if not isinstance(value, str):
            raise TypeError('Expected a string')
        self._first_name = value

	# Deleter function (optional)
	@first_name.deleter
	def first_name(self):
		raise AttributeError("Can't delete attribute")

if __name__ == '__main__':
   a = Person('Guido')
   print(a.first_name)
   a.first_name = 'Dave'
   print(a.first_name)
   try:
       a.first_name = 42
   except TypeError as e:
       print(e)
	del a.first_name

```

上述代码中有三个相关联的方法，这三个方法的名字都必须一样。 第一个方法是一个getter 函数，它使得 first_name 成为一个属性。 其他两个方法给 first_name 属性添加了 setter 和 deleter 函数。 需要强调的是只有在 first_name 属性被创建后， 后面的两个装饰器 @first_name.setter 和 @first_name.deleter 才能被定义。

如果对于已经存在的类方法上添加property, 可以
```python
name = property(get_first_name, set_first_name, del_first_name)
```

### 调用父类方法
使用 super() 函数
```python
class A:
	def spam(self):
		print('A.spam')

class B(A):
	def spam(self):
		print('B.spam')

super().spam() # Call parent spam()
```
super()函数一般用在子类 `__init__()` 方法中, 用于对父类的初始化.

有时候, 我们会看到直接调用父类的方法, 而不是通过super()函数. 虽然这在绝对部分情况下没什么问题, 但有时可会有微小的差别. 
```python
# 父类直接调用
class Base:
	def __init__(self):
		print('Base.__init__')

class A(Base):
	def __init__(self):
		Base.__init__(self)
		print('A.__init__')

class B(Base):
	def __init__(self):
		Base.__init__(self)
		print('B.__init__')

class C(A,B):
	def __init__(self):
		A.__init__(self)
		B.__init__(self)
		print('C.__init__')

c = C()

#输出
Base.__init__
A.__init__
Base.__init__
B.__init__
C.__init__

#如果将上述代码中直接对父类调用换成 super.__init__(self),输出为
Base.__init__
B.__init__
A.__init__
C.__init__

```

Python类继承遵循方法解析顺序(MRO)列表, 可通过`__mro__`查看调用顺序
```python
C.__mro__
```

MRO遵循如下三个规则:
- 子类会先于父类被检查
- 多个父类会根据它们在列表中的顺序被检查
- 如果对下一个类存在两个合法的选择，选择第一个父类

### 子类中扩展property
先看个例子:
```python
class Person:
    def __init__(self, name):
        self.name = name

    # Getter function
    @property
    def name(self):
        return self._name

    # Setter function
    @name.setter
    def name(self, value):
        if not isinstance(value, str):
            raise TypeError('Expected a string')
        self._name = value

    @name.deleter
    def name(self):
        raise AttributeError("Can't delete attribute")

class SubPerson(Person):
    @property
    def name(self):
        print('Getting name')
        return super().name

    @name.setter
    def name(self, value):
        print('Setting name to', value)
        super(SubPerson, SubPerson).name.__set__(self, value)

    @name.deleter
    def name(self):
        print('Deleting name')
        super(SubPerson, SubPerson).name.__delete__(self)

s = SubPerson('Guido')	# Setting name to Guido
s.name					# Getting name
s.name = 'Larry'		# Setting name to Larry
```

可见, 子类的property属性替换了父类的property属性. 但如下写法是不行的.
```python
class SubPerson(Person):
	@property # Doesn't work
	def name(self):
		print('Getting name')
		return super().name

s = SubPerson('Guido')		# 会报异常 AttributeError: can't set attribute
```

这是由于property其实是getter、setter 和 deleter 方法的集合，而不是单个方法。 因此，但你扩展一个property的时候，你需要先确定你是否要重新定义所有的方法还是说只修改其中某一个。上面的例子可以这样修改
```python
class SubPerson(Person):
	@Person.getter		# 覆盖property中的get
	def name(self):
		print('Getting name')
		return super().name

	@Person.name.setter		#覆盖property中的set
	def name(self, value):
		print('Setting name to', value)
		super(SubPerson, SubPerson).name.__set__(self, value)
```

### 创建一个新的拥有一些额外功能的实例属性类型，比如类型检查
使用描述器(descriptor). 比如:
```python
# Descriptor attribute for an integer type-checked attribute
class Integer:
    def __init__(self, name):		#(2),(4)
        self.name = name		

    def __get__(self, instance, cls):	#(9)
        if instance is None:		
            return self
        else:
            return instance.__dict__[self.name]

    def __set__(self, instance, value): 	#(6),(8)
        if not isinstance(value, int):	
            raise TypeError('Expected an int')
        instance.__dict__[self.name] = value

    def __delete__(self, instance):
        del instance.__dict__[self.name]

class Point:
    x = Integer('x')			# 执行顺序(1)
    y = Integer('y')			#(3)
    def __init__(self, x, y):
        self.x = x				#(5)
        self.y = y				#(7)

if __name__ == '__main__':
    p = Point(2, 3)
    print(p.x)
    p.y = 5						
    try:
        p.x = 2.3
    except TypeError as e:
        print(e)

```
一个描述器就是一个实现了三个核心的属性访问操作(get, set, delete)的类， 分别为`__get__()` 、`__set__()` 和 `__delete__()` 这三个特殊的方法。 这些方法接受一个实例作为输入，之后相应的操作实例底层的字典。

### 延迟计算属性,并具有属性缓存功能
定义一个延迟属性的一种高效方法是通过使用一个描述器类
```python
class lazyproperty:
    def __init__(self, func):
        self.func = func
    def __get__(self, instance, cls):
        if instance is None:
            return self
        else:
            value = self.func(instance)
            setattr(instance, self.func.__name__, value)
            return value
        
if __name__ == '__main__':
    import math
    class Circle:
        def __init__(self, radius):
            self.radius = radius

        @lazyproperty
        def area(self):
            print('Computing area')
            return math.pi * self.radius ** 2

        @lazyproperty
        def perimeter(self):
            print('Computing perimeter')
            return 2 * math.pi * self.radius

    c = Circle(4.0)
    print(c.radius)
    print(c.area)
    print(c.area)			#第二次调用不会触发__get__()方法调用
    print(c.perimeter)
    print(c.perimeter)		#第二次调用不会触发__get__()方法调用

# 输出
4.0
Computing area
50.26548245743669
50.26548245743669
Computing perimeter
25.132741228718345
25.132741228718345
```

### 简化数据结构的初始化, 不需要给每个类定义`__init__`初始化方法
```python
class Structure:
    # Class variable that specifies expected fields
    _fields= []
    def __init__(self, *args):
        if len(args) != len(self._fields):
            raise TypeError('Expected {} arguments'.format(len(self._fields)))

        # Set the arguments
        for name, value in zip(self._fields, args):
            setattr(self, name, value)
        
# Example class definitions
if __name__ == '__main__':
    class Stock(Structure):
        _fields = ['name', 'shares', 'price']

    class Point(Structure):
        _fields = ['x','y']

    class Circle(Structure):
        _fields = ['radius']
        def area(self):
            import math
            return math.pi * self.radius ** 2

if __name__ == '__main__':
    s = Stock('ACME', 50, 91.1)
    print(s.name, s.shares, s.price)

    p = Point(2,3)
    print(p.x, p.y)

    c = Circle(4.5)
    print(c.radius)

    try:
        s2 = Stock('ACME', 50)
    except TypeError as e:
        print(e)

```

### 定义接口或者抽象基类
使用abc模块
```python
from abc import ABCMeta, abstractmethod

class IStream(metaclass=ABCMeta):
    @abstractmethod
    def read(self, maxbytes=-1):
        pass
    @abstractmethod
    def write(self, data):
        pass

# Example implementation
class SocketStream(IStream):
    def read(self, maxbytes=-1):
        print('reading')
    def write(self, data):
        print('writing')
```

抽象类不能被实例化, 让别的类继承它并实现特定的抽象方法;抽象基类的一个主要用途是在代码中检查某些类是否为特定类型，实现了特定接口
```python
# Example of type checking
def serialize(obj, stream):
    if not isinstance(stream, IStream):
        raise TypeError('Expected an IStream')
    print('serializing')
```

除了继承这种方式外，还可以通过注册方式来让某个类实现抽象基类
```python
import io

IStream.register(io.IOBase)	#让io.IOBase继承IStream
f = open('foo.txt')
isinstance(f, IStream) 		# Returns True
```

### 定义某些在属性赋值上面有限制的数据结构
使用描述器
```python
class Descriptor:
    def __init__(self, name=None, **opts):
        self.name = name
        self.__dict__.update(opts)

    def __set__(self, instance, value):
        instance.__dict__[self.name] = value

# Descriptor for enforcing types
class Typed(Descriptor):
    expected_type = type(None)

    def __set__(self, instance, value):
        if not isinstance(value, self.expected_type):
            raise TypeError('expected ' + str(self.expected_type))
        super().__set__(instance, value)

# Descriptor for enforcing values
class Unsigned(Descriptor):
    def __set__(self, instance, value):
        if value < 0:
            raise ValueError('Expected >= 0')
        super().__set__(instance, value)

class MaxSized(Descriptor):
    def __init__(self, name=None, **opts):
        if 'size' not in opts:
            raise TypeError('missing size option')
        self.size = opts['size']
        super().__init__(name, **opts)

    def __set__(self, instance, value):
        if len(value) >= self.size:
            raise ValueError('size must be < ' + str(self.size))
        super().__set__(instance, value)

class Integer(Typed):
    expected_type = int

class UnsignedInteger(Integer, Unsigned):
    pass

class Float(Typed):
    expected_type = float

class UnsignedFloat(Float, Unsigned):
    pass

class String(Typed):
    expected_type = str

class SizedString(String, MaxSized):
    pass
```

### 实现自定义容器
collections 定义了很多抽象基类，当你想自定义容器类的时候它们会非常有用。
```python
import collections
class A(collections.Iterable):
	pass

a=A()	# 报TypeError: Can't instantiate abstract class A with abstract methods __iter__
```

我们可以在调用时根据抛出的异常判断具体需要实现哪些方法. 

### 将某个实例的属性访问代理到内部另一个实例中去
使用代理模式来实现. 简单的比如
```python
class A:
	def spam(self, x):
		pass
	
	def foo(self):
		pass

class B1:
	"""简单的代理"""
	def __init__(self):
		self._a = A()	#创建被代理对象

	def spam(self, x):
		# Delegate to the internal self._a instance
		return self._a.spam(x)

	def foo(self):
		# Delegate to the internal self._a instance
		return self._a.foo()

```

如果类的大量方法需要代理, 可使用`__getattr()__`
```python
class B2:
	"""使用__getattr__的代理，代理方法比较多时候"""
	def __init__(self):
		self._a = A()

	def bar(self):
		pass

	# Expose all of the methods defined on class A
	def __getattr__(self, name):
		"""这个方法在访问的attribute不存在的时候被调用
		the __getattr__() method is actually a fallback method
		that only gets called when an attribute is not found"""
		return getattr(self._a, name)

# 测试
b = B()
b.bar() # Calls B.bar() (exists on B)
b.spam(42) # Calls B.__getattr__('spam') and delegates to A.spam
```

也可以定义一个通用的代理类
```python
class Proxy:
    def __init__(self, obj):
        self._obj = obj

    # Delegate attribute lookup to internal obj
    def __getattr__(self, name):
        return getattr(self._obj, name)

    # Delegate attribute assignment
    def __setattr__(self, name, value):
        if name.startswith('_'):
            super().__setattr__(name, value)    # Call original __setattr__
        else:
            setattr(self._obj, name, value)

if __name__ == '__main__':
    class A:
        def __init__(self, x):
            self.x = x
        def spam(self):
            print('A.spam')

    a = A(42)
    p = Proxy(a)
    print(p.x)
    print(p.spam())
    p.x = 37
    print('Should be 37:', p.x)
    print('Should be 37:', a.x)

    
# 输出
42
A.spam
None
Should be 37: 37
Should be 37: 37
```

### 除了`__init()__`方法,还想在类中定义多个构造器
使用类方法
```python
import time

class Date:
    # Primary constructor
    def __init__(self, year, month, day):
        self.year = year
        self.month = month
        self.day = day

    # Alternate constructor
    @classmethod
    def today(cls):
        t = time.localtime()
        return cls(t.tm_year, t.tm_mon, t.tm_mday)

if __name__ == '__main__':
    a = Date(2012, 12, 21)
    b = Date.today()
    print(a.year, a.month, a.day)
    print(b.year, b.month, b.day)

```

类方法的一个主要用途就是定义多个构造器。它接受一个 class 作为第一个参数(cls)。你应该注意到了这个类被用来创建并返回最终的实例。在继承时也能工作的很好
```python
class NewDate(Date):
    pass

c = Date.today()
d = NewDate.today()
print('Should be Date instance:', Date)
print('Should be NewDate instance:', NewDate)

```

### 创建不调用init方法的实例
以通过 `__new__()` 方法创建一个未初始化的实例。
```python
class Date:
    def __init__(self, year, month, day):
        self.year = year
        self.month = month
        self.day = day

d = Date.__new__(Date)	# 会绕过__init__()方法
print(d)		# <__main__.Date object at 0x1006716d0>
d.year			# 报AttributeError: 'Date' object has no attribute 'year

# 手动初始化
data = {'year':2012, 'month':8, 'day':29}
for key, value in data.items():
	setattr(d, key, value)
```

### 你有很多有用的类及方法, 但不想通过继承方式来使用
方案一, 通过定义Mixin类来实现
```python
# 定义多个Mixin类
class LoggedMappingMixin:
    '''
    Add logging to get/set/delete operations for debugging.
    '''
    __slots__ = ()

    def __getitem__(self, key):
        print('Getting ' + str(key))
        return super().__getitem__(key)

    def __setitem__(self, key, value):
        print('Setting {} = {!r}'.format(key, value))
        return super().__setitem__(key, value)

    def __delitem__(self, key):
        print('Deleting ' + str(key))
        return super().__delitem__(key)
    
class SetOnceMappingMixin:
    '''
    Only allow a key to be set once.
    '''
    __slots__ = ()
    def __setitem__(self, key, value):
        if key in self:
            raise KeyError(str(key) + ' already set')
        return super().__setitem__(key, value)

class StringKeysMappingMixin:
    '''
    Restrict keys to strings only
    '''
    __slots__ = ()
    def __setitem__(self, key, value):
        if not isinstance(key, str):
            raise TypeError('keys must be strings')
        return super().__setitem__(key, value)


# Examples

print('# ---- LoggedDict Example')

class LoggedDict(LoggedMappingMixin, dict):
    pass

d = LoggedDict()
d['x'] = 23
print(d['x'])
del d['x']
```

混入类在标志库中很多地方都出现过，通常都是用来像上面那样扩展某些类的功能。 它们也是多继承的一个主要用途. 比如，当你编写网络代码时候， 你会经常使用socketserver 模块中的 ThreadingMixIn 来给其他网络相关类增加多线程支持。

对于混入类，有几点需要记住。
- 首先是，混入类不能直接被实例化使用。 
- 其次，混入类没有自己的状态信息，也就是说它们并没有定义 __init__() 方法，并且没有实例属性。这也是为什么我们在上面明确定义了 __slots__ = () 。

方案二, 使用类装饰器
```python
# Class decorator alternative to mixins

def LoggedMapping(cls):
    cls_getitem = cls.__getitem__
    cls_setitem = cls.__setitem__
    cls_delitem = cls.__delitem__

    def __getitem__(self, key):
        print('Getting %s' % key)
        return cls_getitem(self, key)

    def __setitem__(self, key, value):
        print('Setting %s = %r' % (key, value))
        return cls_setitem(self, key, value)

    def __delitem__(self, key):
        print('Deleting %s' % key)
        return cls_delitem(self, key)

    cls.__getitem__ = __getitem__
    cls.__setitem__ = __setitem__
    cls.__delitem__ = __delitem__
    return cls

@LoggedMapping
class LoggedDict(dict):
    pass

d = LoggedDict()
d['x'] = 23
print(d['x'])
del d['x']

```

### 实现状态对象或者状态机
使用状态模式

### 通过字符串调用对象方法
这指的是Python的反射机制, 通过getattr()实现
```python
import math
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __repr__(self):
        return 'Point({!r:},{!r:})'.format(self.x, self.y)

    def distance(self, x, y):
        return math.hypot(self.x - x, self.y - y)

p = Point(2,3)

# Method 1 : Use getattr
d = getattr(p, 'distance')(0, 0)     # Calls p.distance(0, 0)
print(d)
```

另外一种方法是使用 operator.methodcaller()
```python
import operator
operator.methodcaller('distance', 0, 0)(p)
```

### 让类支持比较操作
Python类对每个比较操作都需要实现一个特殊方法来支持。称之为操作符重载




