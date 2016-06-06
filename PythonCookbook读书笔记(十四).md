## 测试, 调试和异常

### 测试stdout 输出
使用unittest.mock 模块中的patch() 函数
```python
# mymodule.py

def urlprint(protocol, host, domain):
    url = '{}://{}.{}'.format(protocol, host, domain)
    print(url)

# testmymodule.py
from io import StringIO
from unittest import TestCase
from unittest.mock import patch
import  mymodule

class TestURLPrint(TestCase):
    def test_url_gets_to_stdout(self):
        protocol = 'http'
        host = 'www'
        domain = 'example.com'
        expected_url = '{}://{}.{}\n'.format(protocol, host, domain)

        with patch('sys.stdout', new=StringIO()) as fake_out:
            mymodule.urlprint(protocol, host, domain)
            self.assertEqual(fake_out.getvalue(), expected_url)

if __name__ == '__main__':
    import unittest
    unittest.main()

```

### 单元测试中需要给指定的对象打补丁，用来断言它们在测试中的期望行为
nittest.mock.patch() 函数可被用来解决这个问题。patch() 还可被用作一个装饰器、上下文管理器或单独使用，尽管并不常见
```python
from unittest.mock import patch
import example

@patch('example.func')
def test1(x, mock_func):
	example.func(x) # Uses patched example.func
	mock_func.assert_called_with(x)
```

它还可以被当做一个上下文管理器
```python
with patch('example.func') as mock_func:
	example.func(x) # Uses patched example.func
	mock_func.assert_called_with(x)
```

最后，你还可以手动的使用它打补丁
```python
p = patch('example.func')
mock_func = p.start()
example.func(x)
mock_func.assert_called_with(x)
p.stop()
```

### 在单元测试中测试异常情况
使用assertRaises() 方法
```python
import unittest

# A simple function to illustrate
def parse_int(s):
    return int(s)

class TestConversion(unittest.TestCase):
    # Testing that an exception gets raised
    def test_bad_int(self):
        self.assertRaises(ValueError, parse_int, "N/A")

    # Testing an exception plus regex on exception message
    def test_bad_int_msg(self):
        self.assertRaisesRegex(ValueError, 'invalid literal .*', parse_int, 'N/A') 

# Example of testing an exception along with inspection of exception instance
import errno

class TestIO(unittest.TestCase):
    def test_file_not_found(self):
        try:
            f = open('/file/not/found')
        except IOError as e:
            self.assertEqual(e.errno, errno.ENOENT)
        else:
            self.fail("IOError not raised") 

if __name__ == '__main__':
    unittest.main()

```

### 将测试输出用日志记录到文件中
一般情况下, 我们运行单元测试, 代码会这么写:
```python
import unittest

class MyTest(unittest.TestCase):
	pass

if __name__ == '__main__':
	unittest.main()
```

这样的话测试文件就是可执行的，并且会将运行测试的结果打印到标准输出上。如果你想重定向输出，就需要像下面这样修改main() 函数：
```python
import sys

def main(out=sys.stderr, verbosity=2):
	loader = unittest.TestLoader()
	suite = loader.loadTestsFromModule(sys.modules[__name__])
	unittest.TextTestRunner(out,verbosity=verbosity).run(suite)

if __name__ == '__main__':
	with open('testing.out', 'w') as f:
		main(f)
```

### 你想在单元测试中忽略或标记某些测试会按照预期运行失败
```python
import unittest
import os
import platform

class Tests(unittest.TestCase):
    def test_0(self):
        self.assertTrue(True)

    @unittest.skip('skipped test')
    def test_1(self):
        self.fail("should have failed!")

    @unittest.skipIf(os.name=='posix', 'Not supported on Unix')
    def test_2(self):
        import winreg

    @unittest.skipUnless(platform.system() == 'Darwin', 'Mac specific test')
    def test_3(self):
        self.assertTrue(True)

    @unittest.expectedFailure
    def test_4(self):
        self.assertEqual(2+2, 5)

if __name__ == '__main__':
    unittest.main(verbosity=2)

```

### 处理多个异常
如果多个异常的处理逻辑相同, 可一起放在except 语句, 作为一个元组来处理
```python
try:
	client_obj.get_url(url)
except (URLError, ValueError, SocketTimeout):
	client_obj.remove_url(url)
```

### 捕获所有异常
想要捕获所有的异常，可以直接捕获Exception 即可
```python
try:
	...
except Exception as e:
	...
	log('Reason:', e) # Important!
```

这个将会捕获除了SystemExit 、KeyboardInterrupt 和GeneratorExit 之外的所有异常。如果你还想捕获这三个异常，将Exception 改成BaseException 即可。

### 自定义异常
创建新的异常很简单——定义新的类，让它继承自Exception （或者是任何一个已存在的异常类型）。

### 捕获异常后抛出另外的异常
为了链接异常，使用raise from 语句来代替简单的raise 语句。它会让你同时保留两个异常的信息
```python
def example():
	try:
		int('N/A')
	except ValueError as e:
		raise RuntimeError('A parsing error occurred') from e
```

### 重新抛出被捕获的异常
使用raise
```python
try:
	...
except Exception as e:
	# Process exception information in some way
	...
	# Propagate the exception
	raise
```

### 输出警告信息
使用warning.warn() 函数
```python
import warnings
def func(x, y, logfile=None, debug=False):
	if logfile is not None:
		warnings.warn('logfile argument deprecated', DeprecationWarning)
	...
```

### 调试基本的程序崩溃错误
使用 `-i` 选项执行python脚本. `-i` 选项可让程序结束后打开一个交互式shell。

### 给你的程序做性能测试
使用cProfile 模块
```
bash % python3 -m cProfile someprogram.py

	859647 function calls in 16.016 CPU seconds
Ordered by: standard name

ncalls tottime percall cumtime percall filename:lineno(function)
263169 0.080 0.000 0.080 0.000 someprogram.py:16(frange)
513 0.001 0.000 0.002 0.000 someprogram.py:30(generate_mandel)
262656 0.194 0.000 15.295 0.000 someprogram.py:32(<genexpr>)
1 0.036 0.036 16.077 16.077 someprogram.py:4(<module>)
262144 15.021 0.000 15.021 0.000 someprogram.py:4(in_mandelbrot)
1 0.000 0.000 0.000 0.000 os.py:746(urandom)
1 0.000 0.000 0.000 0.000 png.py:1056(_readable)
1 0.000 0.000 0.000 0.000 png.py:1073(Reader)
1 0.227 0.227 0.438 0.438 png.py:163(<module>)
512 0.010 0.000 0.010 0.000 png.py:200(group)
```
