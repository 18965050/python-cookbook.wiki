## 脚本与系统管理

### 通过重定向/管道/文件接受输入
使用fileinput 模块
```python
#!/usr/bin/env python3
import fileinput
with fileinput.input() as f_input:
	for line in f_input:
		print(line, end='')

# 调用
$ ls j ./filein.py # Prints a directory listing to stdout.
$ ./filein.py /etc/passwd # Reads /etc/passwd to stdout.
$ ./filein.py < /etc/passwd # Reads /etc/passwd to stdout.
```

fileinput还能输出文件名, 行号等等
```python
import fileinput
with fileinput.input() as f_input:
	for line in f_input:
		print(f.filename(), f.lineno(), line, end='')
```

### 你想向标准错误打印一条消息并返回某个非零状态码来终止程序运行
使用SystemExit
```python
raise SystemExit('It failed!')
```

它会将消息在sys.stderr 中打印，然后程序以状态码1 退出。

### 解析命令行选项
使用argparse模块
```python
import argparse
parser = argparse.ArgumentParser(description='Search some files')   #命令描述

parser.add_argument(dest='filenames',metavar='filename', nargs='*') #参数存放在dest中, metavar 参数被用来生成帮助信息

parser.add_argument('-p', '--pat',metavar='pattern', required=True,
                    dest='patterns', action='append',               # action='append'用于将多个值合并
                    help='text pattern to search for')

parser.add_argument('-v', dest='verbose', action='store_true',      # action='store_true' 用于存放Boolean值
                    help='verbose mode')

parser.add_argument('-o', dest='outfile', action='store',           # action='store' 用于存放字符串
                    help='output file')

parser.add_argument('--speed', dest='speed', action='store',
                    choices={'slow','fast'}, default='slow',        # choices表示只能取设置的值. default表示默认值
                    help='search speed')

args = parser.parse_args()

# Output the collected arguments
print(args.filenames)
print(args.patterns)
print(args.verbose)
print(args.outfile)
print(args.speed)

# 调用一
bash % python3 search.py -h

usage: search.py [-h] [-p pattern] [-v] [-o OUTFILE] [--speed {slow,fast}]
			[filename [filename ...]]

Search some files

positional arguments:
	filename

optional arguments:
	-h, --help show this help message and exit
	-p pattern, --pat pattern
	text pattern to search for
	-v verbose mode
	-o OUTFILE output file
	--speed {slow,fast} search speed

# 调用二
bash % python3 search.py foo.txt bar.txt
usage: search.py [-h] -p pattern [-v] [-o OUTFILE] [--speed {fast,slow}]
		[filename [filename ...]]

search.py: error: the following arguments are required: -p/--pat

# 调用三
bash % python3 search.py -v -p spam --pat=eggs foo.txt bar.txt
filenames = ['foo.txt', 'bar.txt']
patterns = ['spam', 'eggs']
verbose = True
outfile = None
speed = slow

# 调用四
bash % python3 search.py -v -p spam --pat=eggs foo.txt bar.txt -o results
filenames = ['foo.txt', 'bar.txt']
patterns = ['spam', 'eggs']
verbose = True
outfile = results
speed = slow

# 调用五
bash % python3 search.py -v -p spam --pat=eggs foo.txt bar.txt -o results --speed=fast
filenames = ['foo.txt', 'bar.txt']
patterns = ['spam', 'eggs']
verbose = True
outfile = results
speed = fast
```

你可能还会碰到使用optparse 库解析选项的代码。尽管optparse 和argparse 很像，但是后者更先进，因此在新的程序中你应该使用它。

### 运行时弹出密码输入提示
使用 getpass 模块
```python
import getpass

user = getpass.getuser()
passwd = getpass.getpass()

print('User:', user)
print('Passwd:', passwd)
```

### 获取终端的大小
使用`os.get_terminal_size()` 函数
```python
import os
sz = os.get_terminal_size()
```

### 执行一个外部命令并以Python 字符串的形式获取执行结果
使用subprocess.check_output() 函数
```python
import subprocess
out_bytes = subprocess.check_output(['netstat','-a'])
```

这段代码执行一个指定的命令并将执行结果以一个字节字符串的形式返回。如果你需要文本形式返回，加一个解码步骤即可
```python
out_text = out_bytes.decode('utf-8')
```

如果被执行的命令以非零码返回，就会抛出异常。下面的例子捕获到错误并获取返回码
```python
try:
	out_bytes = subprocess.check_output(['cmd','arg1','arg2'])
except subprocess.CalledProcessError as e:
	out_bytes = e.output # Output generated before error
	code = e.returncode # Return code
```

默认情况下，check output() 仅仅返回输入到标准输出的值。如果你需要同时收集标准输出和错误输出，使用stderr 参数
```python
out_bytes = subprocess.check_output(['cmd','arg1','arg2'],stderr=subprocess.STDOUT)
```

如果你需要用一个超时机制来执行命令，使用timeout 参数
```python
out_bytes = subprocess.check_output(['cmd','arg1','arg2'], timeout=5)
```

通常来讲，命令的执行不需要使用到底层shell 环境（比如sh、bash）。一个字符串列表会被传递给一个低级系统命令，比如os.execve() 。如果你想让命令被一个shell 执行，传递一个字符串参数，并设置参数shell=True . 有时候你想要Python 去执行一个复杂的shell 命令的时候这个就很有用了，比如管道流、I/O 重定向和其他特性
```python
out_bytes = subprocess.check_output('grep python j wc > out', shell=True)
```

使用check output() 函数是执行外部命令并获取其返回值的最简单方式。但是，如果你需要对子进程做更复杂的交互，比如给它发送输入，你得采用另外一种方法。这时候可直接使用subprocess.Popen 类
```python
import subprocess

# Some text to send
text = b'''
hello world
this is a test
goodbye
'''

# Launch a command with pipes
p = subprocess.Popen(['wc'],
          stdout = subprocess.PIPE,
          stdin = subprocess.PIPE)

# Send the data and get the output
stdout, stderr = p.communicate(text)

text = stdout.decode('utf-8')
print(text)
```

### 复制或者移动文件和目录
使用shutil 模块
```python
import shutil

# Copy src to dst. (cp src dst)
shutil.copy(src, dst)

# Copy files, but preserve metadata (cp -p src dst)
shutil.copy2(src, dst)

# Copy directory tree (cp -R src dst)
shutil.copytree(src, dst)

# Move src to dst (mv src dst)
shutil.move(src, dst)
```

如果你想保留被复制目录中的符号链接
```python
shutil.copytree(src, dst, symlinks=True)
```

### 创建和解压归档文件
shutil 模块拥有两个函数—— `make_archive()` 和`unpack_archive()` 可派上用场。
```python
import shutil
shutil.unpack_archive('Python-3.3.0.tgz')
shutil.make_archive('py33','zip','Python-3.3.0')
```

### 通过文件名查找文件
使用os.walk() 函数，传一个顶级目录名给它
```python
#!/usr/bin/env python3.3
import os

def findfile(start, name):
	for relpath, dirs, files in os.walk(start):
		if name in files:
			full_path = os.path.join(start, relpath, name)
			print(os.path.normpath(os.path.abspath(full_path)))		#路径正规化, 比如去除多余的斜杠(/)等

if __name__ == '__main__':
	findfile(sys.argv[1], sys.argv[2])
```

### 读取.ini 格式的配置文件
使用configparser 模块. 

假设config.ini文件内容为:
```

; config.ini
; Sample configuration file

[installation]
library=%(prefix)s/lib
include=%(prefix)s/include
bin=%(prefix)s/bin
prefix=/usr/local

# Setting related to debug configuration
[debug]
log_errors=true
show_warnings=False

[server]
port: 8080       
nworkers: 32
pid-file=/tmp/spam.pid
root=/www/root
signature: 
    =================================
    Brought to by the Python Cookbook
    =================================

```

读取程序:
```python
from configparser import ConfigParser
cfg = ConfigParser()
cfg.read('config.ini')
print('sections:', cfg.sections())
print('installation:library', cfg.get('installation','library'))
print('debug:log_errors', cfg.getboolean('debug','log_errors'))
print('server:port', cfg.getint('server','port'))
print('server:nworkers', cfg.getint('server','nworkers'))
print('server:signature', cfg.get('server','signature'))

```

ConfigParser 有个容易被忽视的特性是它能一次读取多个配置文件然后合并成一个配置。

### 给简单脚本增加日志功能
使用logging 模块
```python
import logging

def main():
    # Configure the logging system
    logging.basicConfig(
        filename='app.log',
        level=logging.ERROR,		#高于此level才记录
		format='%(levelname)s:%(asctime)s:%(message)s'	# 格式
    )

    # Variables (to make the calls that follow work)
    hostname = 'www.python.org'
    item = 'spam'
    filename = 'data.csv'
    mode = 'r'

    # Example logging calls (insert into your program)
    logging.critical('Host %s unknown', hostname)
    logging.error("Couldn't find %r", item)
    logging.warning('Feature is deprecated')
    logging.info('Opening file %r, mode=%r', filename, mode)
    logging.debug('Got here')

if __name__ == '__main__':
    main()

```

也可以使用文件进行日志配置. 比如可定义
```
# logconfig.ini 文件内容
[loggers]
keys=root
    
[handlers]
keys=defaultHandler
    
[formatters]
keys=defaultFormatter

[logger_root]
level=INFO
handlers=defaultHandler
qualname=root
    
[handler_defaultHandler]
class=FileHandler
formatter=defaultFormatter
args=('app.log', 'a')
    
[formatter_defaultFormatter]
format=%(levelname)s:%(name)s:%(message)s

```

python代码:
```python
logging.config.fileConfig('logconfig.ini')
```

如果你想要你的日志消息写到标准错误中， 而不是日志文件中， 调用basicConfig() 时不传文件名参数即可
```python
logging.basicConfig(level=logging.INFO)
```

basicConfig() 在程序中只能被执行一次。如果你稍后想改变日志配置，就需要先获取root logger ，然后直接修改它。
```python
logging.getLogger().level = logging.DEBUG
```

### 给某个函数库增加日志功能，但是又不能影响到那些不使用日志功能的程序
该创建一个专属的logger 对象，并且像下面这样初始化配置
```python
import logging
log = logging.getLogger(__name__)
log.addHandler(logging.NullHandler())	#将一个空处理器绑定到刚刚已经创建好的logger 对象上。一个空处理器默认会忽略调用所有的日志消息

# Example function (for testing)
def func():
	log.critical('A Critical Error!')
	log.debug('A debug message')
```

这样当配置过日志系统后, 日志就会打印.而没有配置的情况下不会进行打印

### 记录程序执行多个任务所花费的时间
实现一个计时器.
```python
import time

class Timer:
    def __init__(self, func=time.perf_counter):
        self.elapsed = 0.0
        self._func = func
        self._start = None

    def start(self):
        if self._start is not None:
            raise RuntimeError('Already started')
        self._start = self._func()
        
    def end(self):
        if self._start is None:
            raise RuntimeError('Not started')
        end = self._func()
        self.elapsed += end - self._start
        self._start = None

    def reset(self):
        self.elapsed = 0.0

    @property
    def running(self):
        return self._start is not None

    def __enter__(self):				# 用于with语句
        self.start()
        return self

    def __exit__(self, *args):			# 用于with语句
        self.end()


if __name__ == '__main__':
    def countdown(n):
        while n > 0:
            n -= 1

    t = Timer()
    t.start()
    countdown(1000000)
    t.end()
    print(t.elapsed)

    with t:
        countdown(1000000)
    print(t.elapsed)

```

### 在Unix 系统上面运行的程序设置内存或CPU 的使用限制
使用resource 模块
```python
import signal
import resource
import os

def time_exceeded(signo, frame):
    print("Time's up!")
    raise SystemExit(1)

def set_max_runtime(seconds):
    # Install the signal handler and set a resource limit
    soft, hard = resource.getrlimit(resource.RLIMIT_CPU)
    resource.setrlimit(resource.RLIMIT_CPU, (seconds, hard))
    signal.signal(signal.SIGXCPU, time_exceeded)

if __name__ == '__main__':
    set_max_runtime(15)
    while True:
        pass

```

### 启动一个WEB 浏览器
使用webbrowser 模块
```python
import webbrowser
webbrowser.open('http://www.python.org')
webbrowser.open_new('http://www.python.org')
webbrowser.open_new_tab('http://www.python.org')
```
