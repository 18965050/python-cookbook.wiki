## 数字, 日期和时间

### 对浮点数执行四舍五入运算
使用内置的round(value, ndigits)方法

### 执行精确的浮点数运算
python原生的浮点数运算由于底层CPU和IEEE 754标准的计算偏差,会产生一定的误差. 可使用decimal模块解决这个问题
```python
a = 4.2
b=2.1
print(a+b)		# 6.300000000000001

from decimal import Decimal
a=Decimal("4.2")	#注意: 构造器参数为字符串, 不是number类型
b=Decimal("2.1")
print(a+b)		# 6.3
```

### 数字的格式化输出
使用内置的format()函数
```python
x = 1234.56789
print(format(x, '0.2f'))		#1234.57
print(format(x, '>10.1f'))		#    1234.6
print(format(x, '<10.1f'))		#1234.6    
print(format(x, '^10.1f'))		#  1234.6  
print(format(x, ','))			#1,234.56789
print(format(x, '0,.1f'))		#1,234.6
print(format(x, 'e'))			#1.234568e+03
print(format(x, '0.2E'))		#1.23E+03
```	

### 转换或者输出使用二进制，八进制或十六进制表示的整数
使用bin(), oct(), hex()方法分别转换为2,8,16进制. 2,8,16进制分别用 `0b`, `0o`, `0x` 表示

### 字节字符串和整数之间的转换
通过int.from_bytes()将字节转换为整数, 通过int.to_bytes()将整数转换为字节字符串

### 复数的数学运算
复数可以用使用函数 complex(real, imag) 或者是带有后缀j的浮点数来指定
```python
a = complex(2, 4)
b = 3 - 5j
print(a)		# (2+4j)
print(b)		# (3-5j)
```

### 无穷大与NaN
Python并没有特殊的语法来表示这些特殊的浮点值，但是可以使用 float() 来创建它们.
```python
a = float('inf')
b = float('-inf')
c = float('nan')
```
为了测试这些值的存在，使用 math.isinf() 和 math.isnan() 函数。
```python
math.isinf(a)	#True
math.isnan(c)	#True
```

### 分数运算
使用fractions 模块进行分数运算
```python
from fractions import Fraction
a = Fraction(5, 4)
b = Fraction(7, 16)
print(a + b)			# 27/16
print(a * b)			# 35/64
```

### 大型数组运算
使用numpy

### 生成随机数
使用random模块
```python
import random
values = [1, 2, 3, 4, 5, 6]
random.choice(values)		# 返回values中随机的一个数字
random.sample(values, 2)	# 返回values中随机2个元素组成的list
random.shuffle(values)		# 随机打乱values元素顺序
random.random()				# 生成0~1范围内的随机浮点数
random.getrandbits(10)		# 获取10位随机位(二进制)的整数
```
另外, 可以通过random.seed()方法来修改随机数种子.
```python
random.seed() # Seed based on system time or os.urandom()
random.seed(12345) # Seed based on integer given
random.seed(b'bytedata') # Seed based on byte data
```

### 创建日期对象
使用datetime模块

### 字符串转换为日期
使用datetime.strptime()方法
```python
from datetime import datetime
text = '2012-09-20'
y = datetime.strptime(text, '%Y-%m-%d')
```

### 结合时区的日期操作
使用pytz模块. 