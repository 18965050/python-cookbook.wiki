## 数据编码和处理

### 读写CSV数据
使用 csv 库
```python

#stocks.csv内容:
Symbol,Price,Date,Time,Change,Volume
"AA",39.48,"6/11/2007","9:36am",-0.18,181800
"AIG",71.38,"6/11/2007","9:36am",-0.15,195500
"AXP",62.58,"6/11/2007","9:36am",-0.46,935000
"BA",98.31,"6/11/2007","9:36am",+0.12,104800
"C",53.08,"6/11/2007","9:36am",-0.25,360900
"CAT",78.29,"6/11/2007","9:36am",-0.23,225400


import csv
with open('stocks.csv') as f:
	f_csv = csv.reader(f)
	headers = next(f_csv)
	for row in f_csv:		#row为一个tuple
		# Process row
		...

#如果使用nametuple
from collections import namedtuple
with open('stock.csv') as f:
	f_csv = csv.reader(f)
	headings = next(f_csv)
	Row = namedtuple('Row', headings)
	for r in f_csv:
		row = Row(*r)
		# Process row
		...
```

如果想读取以tab分割的数据,可以
```python
f_tsv = csv.reader(f, delimiter='\t')
```

### 读写JSON数据
json 模块提供了一种很简单的方式来编码和解码JSON数据。 其中两个主要的函数是json.dumps() 和 json.loads() ， 要比其他序列化函数库如pickle的接口少得多。
```python
import json
data = {
	'name' : 'ACME',
	'shares' : 100,
	'price' : 542.23
}
json_str = json.dumps(data)
data = json.loads(json_str)
```

对读取json数据的表示可使用pprint()函数, 此函数会进行格式化.对写入json数据的格式化使用json.dumps()的indent参数. 如果想将json数据直接赋值给某个对象, 可以给 json.loads() 传递object_pairs_hook或object_hook参数
```python
s = '{"name": "ACME", "shares": 50, "price": 490.1}'
from collections import OrderedDict
data = json.loads(s, object_pairs_hook=OrderedDict)		#json赋值给对象

print(json.dumps(data, indent=4))
```

### 解析简单的XML数据
可以使用 xml.etree.ElementTree 模块从简单的XML文档中提取数据
```python
from urllib.request import urlopen
from xml.etree.ElementTree import parse

# Download the RSS feed and parse it
u = urlopen('http://planet.python.org/rss20.xml')
doc = parse(u)

# Extract and output tags of interest
for item in doc.iterfind('channel/item'):
	title = item.findtext('title')
	date = item.findtext('pubDate')
	link = item.findtext('link')
```
xml.etree.ElementTree.parse() 函数解析整个XML文档并将其转换成一个文档对象。 然后，你就能使用 find() 、iterfind() 和findtext() 等方法来搜索特定的XML元素了。这些函数的参数就是某个指定的标签名，例如 channel/item 或 title 。每次指定某个标签时，你需要遍历整个文档结构。每次搜索操作会从一个起始元素开始进行。 同样，每次操作所指定的标签名也是起始元素的相对路径。 例如，执行doc.iterfind('channel/item') 来搜索所有在 channel 元素下面的 item 元素。 doc 代表文档的最顶层(也就是第一级的 rss 元素)。 然后接下来的调用 item.findtext() 会从已找到的 item 元素位置开始搜索。ElementTree 模块中的每个元素有一些重要的属性和方法，在解析的时候非常有用。 tag属性包含了标签的名字， text 属性包含了内部的文本，而 get() 方法能获取属性值。

### 你想使用尽可能少的内存从一个超大的XML文档中提取数据
任何时候只要你遇到增量式的数据处理时，第一时间就应该想到迭代器和生成器

### 将dict转换为XML
```python
from xml.etree.ElementTree import Element

def dict_to_xml(tag, d):
	'''
	Turn a simple dict of key/value pairs into XML
	'''
	elem = Element(tag)
	for key, val in d.items():
		child = Element(key)
		child.text = str(val)
		elem.append(child)
	return elem
```

### 你想读取一个XML文档，对它做一些修改，然后将结果写回XML文档
使用 xml.etree.ElementTree 模块可以很容易的处理这些任务
```python
from xml.etree.ElementTree import parse, Element
doc = parse('pred.xml')
root = doc.getroot()
# 通过root对xml进行操作

doc.write('newpred.xml', xml_declaration=True)

```

### 与关系型数据库的交互
使用Python标准库中的 sqlite3 模块.
- 执行 connect() 函数,连接数据库
- 创建一个游标
- 执行sql语句

```python
import sqlite3
db = sqlite3.connect('database.db')

c = db.cursor()
c.execute('create table portfolio (symbol text, shares integer, price real)')	#创建表

c.executemany('insert into portfolio values (?,?,?)', stocks)  #DML操作

db.commit()

for row in db.execute('select * from portfolio'):
	print(row)
```

一个难点是数据库中的数据和Python类型直接的映射。 对于日期类型，通常可以使用datetime 模块中的 datetime 实例， 或者可能是 time 模块中的系统时间戳。 对于数字类型，特别是使用到小数的金融数据，可以用 decimal 模块中的 Decimal 实例来表示。不幸的是，对于不同的数据库而言具体映射规则是不一样的，你必须参考相应的文档。

另外一个更加复杂的问题就是SQL语句字符串的构造。 你千万不要使用Python字符串格式化操作符(如%)或者 .format() 方法来创建这样的字符串。 如果传递给这些格式化操作符的值来自于用户的输入，那么你的程序就很有可能遭受SQL注入攻击

### 编码和解码十六进制数
使用　binascii 模块
```python
# Initial byte string
s = b'hello
# Encode as hex
import binascii
h = binascii.b2a_hex(s)

# Decode back to bytes
binascii.a2b_hex(h)
```

### 编码解码Base64数据
base64 模块中有两个函数 b64encode() and b64decode() 可以帮你解决这个问题

### 你需要处理一个很大的数据集并需要计算数据总和或其他统计量
对于任何涉及到统计、时间序列以及其他相关技术的数据分析问题，都可以考虑使用Pandas库 。

### python struct模块
详见 python doc中的介绍