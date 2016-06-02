## 文件与IO

### 读写文本数据
使用带有 rt 模式的 open() 函数读取文本文件。 open()函数的mode有如下几种模式:

| 模式 | 说明 |
|:---|:----|
| 'r' |open for reading (default) |
| 'w' |open for writing, truncating the file first |
| 'a' |open for writing, appending to the end of the file if it exists  |
| 'b' |binary mode  |
| 't' |text mode (default)  |
| '+' |open a disk file for updating (reading and writing) |
| 'U' |universal newline mode |

如果要用指定的编码操作文件, 那么可以通过传递一个可选的 encoding 参数给open()函数. 不同操作系统的换行符也不一致, 可以通过newline参数爱指定
```python
with open('somefile.txt', 'rt', encoding='latin-1', newline='\n') as f:
	......
```

### 打印输出至文件中
在 print() 函数中指定 file 关键字参数
```python
with open('d:/work/test.txt', 'wt') as f:
	print('Hello World!', file=f)
```

### 想使用 print() 函数输出数据，但是想改变默认的分隔符或者行尾符
可以使用在 print() 函数中使用 sep 和 end 关键字参数
```python
print('ACME', 50, 91.5)				# ACME 50 91.5
print('ACME', 50, 91.5, sep=',')	# ACME,50,91.5
print('ACME', 50, 91.5, sep=',', end='!!\n')	# ACME,50,91.5!!
```

### 读写字节数据
使用模式为 rb 或 wb 的 open() 函数来读取或写入二进制数据。在读取二进制数据的时候，字节字符串和文本字符串的语义差异可能会导致一个潜在的陷阱。 特别需要注意的是，索引和迭代动作返回的是字节的值而不是字节字符串。
```python
# Text string
t = 'Hello World'
print(t[0])

#输出
H

# Byte string
b = b'Hello World'
print(b[0])

#输出
72
```

字节字符串和文本字符串转换可通过decode(), encode()方法
```python
with open('somefile.bin', 'rb') as f:
	data = f.read(16)
	text = data.decode('utf-8')

with open('somefile.bin', 'wb') as f:
	text = 'Hello World'
	f.write(text.encode('utf-8'))
```


### 文件不存在才能写入
可以在 open() 函数中使用 x 模式来代替 w 模式的方法来解决这个问题. 这个新特性只有在Python3中才有.这会比先判断文件是否存在要方便

### 通过IO流的方式来操作文本或二进制字符串
使用 io.StringIO() 和 io.BytesIO() 类来创建类文件对象操作字符串数据。
```python
import io
s = io.StringIO()
s.write('Hello World\n')
print('This is a test', file=s)

# Get all of the data written so far
print(s.getvalue())

#输出
Hello World\nThis is a test\n

# Wrap a file interface around an existing string
s = io.StringIO('Hello\nWorld\n')
print (s.read(4))

#输出
Hell
```

io.StringIO 只能用于文本。如果你要操作二进制数据，要使用 io.BytesIO 类来代替。
```python
import io
s = io.BytesIO()
s.write(b'binary data')
print(s.getvalue())

#输出
b'binary data'
```

需要注意的是， StringIO 和 BytesIO 实例并没有正确的整数类型的文件描述符。 因此，它们不能在那些需要使用真实的系统级文件如文件，管道或者是套接字的程序中使用。

### 读写一个gzip或bz2格式的压缩文件
gzip 和 bz2 模块可以很容易的处理这些文件。 两个模块都为 open() 函数提供了另外的实现来解决这个问题。
```python
## 读
# gzip compression
import gzip
with gzip.open('somefile.gz', 'rt') as f:
	text = f.read()

# bz2 compression
import bz2
with bz2.open('somefile.bz2', 'rt') as f:
	text = f.read()

## 写
# gzip compression
import gzip
with gzip.open('somefile.gz', 'wt') as f:
	f.write(text)

# bz2 compression
import bz2
with bz2.open('somefile.bz2', 'wt') as f:
	f.write(text)

```

当写入压缩数据时，可以使用 compresslevel 这个可选的关键字参数来指定一个压缩级别。
```python
with gzip.open('somefile.gz', 'wt', compresslevel=5) as f:
	f.write(text)
```

gzip.open() 和 bz2.open() 还有一个很少被知道的特性， 它们可以作用在一个已存在并以二进制模式打开的文件上。这样就允许 gzip 和 bz2 模块可以工作在许多类文件对象上
```python
import gzip
f = open('somefile.gz', 'rb')
with gzip.open(f, 'rt') as g:
	text = g.read()
```

### 想在一个固定长度记录或者数据块的集合上迭代，而不是在一个文件中一行一行的迭代
可结合使用 iter 和 functools.partial() 函数
```python
from functools import partial
RECORD_SIZE = 32
with open('somefile.data', 'rb') as f:
	records = iter(partial(f.read, RECORD_SIZE), b'')
		for r in records:
			...
```

### 读取二进制数据到可变缓冲区中
使用文件对象的 readinto() 方法. 和普通 read() 方法不同的是， readinto() 填充已存在的缓冲区而不是为新对象重新分配内存再返回它们。使用 f.readinto() 时需要注意的是，你必须检查它的返回值，也就是实际读取的字节数。如果字节数小于缓冲区大小，表明数据被截断或者被破坏了(比如你期望每次读取指定数量的字节)。
```python
record_size = 32 # Size of each record (adjust value)
buf = bytearray(record_size)
with open('somefile', 'rb') as f:
	while True:
		n = f.readinto(buf)
		if n < record_size:
			break
		# Use the contents of buf
		...
```

### 内存映射的二进制文件
使用 mmap 模块来内存映射文件。

### 文件路径名的操作
使用 os.path 模块中的函数来操作路径名。
```python
>>> import os
>>> path = '/Users/beazley/Data/data.csv'
>>> # Get the last component of the path
>>> os.path.basename(path)
'data.csv'
>>> # Get the directory name
>>> os.path.dirname(path)
'/Users/beazley/Data'
>>> # Join path components together
>>> os.path.join('tmp', 'data', os.path.basename(path))
'tmp/data/data.csv'
>>> # Expand the user's home directory
>>> path = '~/Data/data.csv'
>>> os.path.expanduser(path)
'/Users/beazley/Data/data.csv'
>>> # Split the file extension
>>> os.path.splitext(path)
('~/Data/data', '.csv')
>>>
```

### 测试文件是否存在
```python
import os
os.path.exists('/etc/passwd')
os.path.isfile('/etc/passwd')
os.path.isdir('/etc/passwd')
os.path.islink('/usr/local/bin/python3')
os.path.getsize('/etc/passwd')
os.path.getmtime('/etc/passwd')
```

### 获取文件夹中的文件列表
使用 os.listdir() 函数来获取某个目录中的文件列表
```python
import os
names = os.listdir('somedir')
```

### 增加或改变已打开文件的编码
如果你想给一个以二进制模式打开的文件添加Unicode编码/解码方式， 可以使用io.TextIOWrapper() 对象包装它。
```python
import urllib.request
import io

u = urllib.request.urlopen('http://www.python.org')
f = io.TextIOWrapper(u, encoding='utf-8')
text = f.read()
```

### 将文件描述符包装成文件对象


### 创建临时文件和文件夹
使用 tempfile

### 序列化Python对象
使用 pickle 模块。
```python
import pickle
data = ... # Some Python object
f = open('somefile', 'wb')
pickle.dump(data, f)

s = pickle.dumps(data)	#将对象转换为string

# Restore from a file
f = open('somefile', 'rb')
data = pickle.load(f)
# Restore from a string
data = pickle.loads(s)
```

注意:　
- 千万不要对不信任的数据使用pickle.load()，因为pickle在加载时有一个副作用就是它会自动加载相应模块并构造实例对象。
- 有些类型的对象是不能被序列化的。这些通常是那些依赖外部系统状态的对象， 比如打开的文件，网络连接，线程，进程，栈帧等等。 用户自定义类可以通过提供 `__getstate__()` 和 `__setstate__()` 方法来绕过这些限制。 如果定义了这两个方法， pickle.dump() 就会调用`__getstate__()` 获取序列化的对象。 类似的， `__setstate__()` 在反序列化时被调用　