## 字符串和文本

### 如何将一个字符串分割为多个字段，但是分隔符(还有周围的空格)并不是固定的
string.split()方法只适用于简单的字符串分隔. 复杂情况考虑使用re.split
```python
line = 'asdf fjdk; afed, fjek,asdf, foo'
import re
re.split(r'[;,\s]\s*', line)
```

使用re.split()方法,有个地方需要注意: 正则是否使用了分组, 使用情况下, 分组匹配内容也会出现在结果集中
```python
fields = re.split(r'(;|,|\s)\s*', line)
print(fields)
```

### 字符串开头或结尾匹配
使用string.startswith()/string.endswith()方法. 如果你想检查多种匹配可能，只需要将所有的匹配项放入到一个元组中去， 然后传给
startswith() 或者 endswith() 方法
```python
import os
filenames = os.listdir('.')

[name for name in filenames if name.endswith(('.c', '.h')) ]
```

### 用Shell通配符匹配字符串
Python re模块使用的是Perl风格的正则. 要使用Shell通配符, 可考虑使用fnmatch模块的fnmatch() 和 fnmatchcase().
```python
from fnmatch import fnmatch, fnmatchcase

print(fnmatch('foo.txt', '*.txt'))
print(fnmatch('foo.txt', '?oo.txt'))
print(fnmatch('Dat45.csv', 'Dat[0-9]*'))

names = ['Dat1.csv', 'Dat2.csv', 'config.ini', 'foo.py']
res=[name for name in names if fnmatch(name, 'Dat*.csv')]
print(res)
```

fnmatch()方法依赖底层操作系统对大小写是否敏感, 而fnmatchcase()则完全依赖匹配规则
```python
# On OS X (Mac)
fnmatch('foo.txt', '*.TXT')		#False
# On Windows
fnmatch('foo.txt', '*.TXT')		#True

fnmatchcase('foo.txt', '*.TXT') 	#False
```

### 匹配或者搜索特定模式的文本
使用re模块
```python
re.match(r'\d+/\d+/\d+', text1)			#正则字符串前面的r表示这是个raw string,这条语句等价于 re.match('\\d+/\\d+/\\d+', text1)

datepat = re.compile(r'\d+/\d+/\d+')	#预编译为模式对象, 用于多个字符串相同规则匹配
m=datepat.match(text1) 					#返回match对象, 不匹配时为None
m.group(0)								#返回第一个分组

datepat.findall(text)					#返回匹配的字符串
datepat.finditer(text					#返回迭代对象
```

### 字符串中搜索和替换指定的文本模式
简单的搜索和替换可使用string.replace()方法, 复杂的考虑使用re.sub()函数
```python
text = 'Today is 11/27/2012. PyCon starts 3/13/2013.'
import re
print(re.sub(r'(\d+)/(\d+)/(\d+)', r'\3-\1-\2', text))      #反斜杠数字比如\3 指向前面模式的捕获组号
```

### 以忽略大小写的方式搜索与替换文本字符串
re模块在正则匹配方法中提供了flags标志, 可设置为re.IGNORECASE, 用于忽略大小写

### 最短匹配模式

### 多行匹配模式

### 删除字符串中不需要的字符
使用string.strip()/string.lstrip()/string.rstrip()来实现

### 字符串对齐
使用string.ljust()/string.rjust()/string.center()方法

### 合并拼接字符串
使用string.join()方法. 如果要合并的字符串比较少, 也可使用加号(+). 加号的问题是效率比较低, 每次都返回一个新的字符串对象

### 创建一个内嵌变量的字符串
使用string.format()方法, 也可以使用%
```python
s = '{name} has {n} messages.'
s.format(name='Guido', n=37)

print('%(name)s has %(n)d messages.' % {"name":"hello","n":1})		#注意: 变量名称后面要添加s(字符串), d(数字)等
```

### 以指定列宽格式化字符串
使用 textwrap 模块来格式化字符串的输出

### 处理理html和xml文本中的特殊字符
html或xml文件中有些特殊字符(比如<,>)等需要处理, 可使用html.escape()等方法
