## 模块与包

### 构建一个模块的层级包
封装成包是很简单的。在文件系统上组织你的代码，并确保每个目录都定义了一个`__init__.py`文件. 引用可以:
```python
import graphics.primitive.line
from graphics.primitive import line
import graphics.formats.jpg as jpg
```

定义模块的层次结构就像在文件系统上建立目录结构一样容易。 文件`__init__.py`的目的是要包含不同运行级别的包的可选的初始化代码。 举个例子，如果你执行了语句`import graphics`， 文件`graphics/__init__.py`将被导入,建立`graphics`命名空间的内容。像`import
graphics.format.jpg`这样导入，文件`graphics/__init__.py`和文件`graphics/graphics/formats/__init__.py`将在文件`graphics/formats/jpg.py`导入之前导入。

绝大部分时候让`__init__.py`空着就好。但是有些情况下可能包含代码。 举个例子，`__init__.py`能够用来自动加载子模块:
```python
# graphics/formats/__init__.py
from . import jpg
from . import png
```

像这样一个文件,用户可以仅仅通过`import grahpics.formats`来代替`import graphics.formats.jpg`以及`import graphics.formats.png`。

敏锐的程序员会发现，即使没有`__init__.py`文件存在，python仍然会导入包。如果你没有定义`__init__.py`时，实际上创建了一个所谓的“命名空间包”

### 当使用 `from module import *` 语句时，希望对从模块或包导出的符号进行精确控制
在你的模块中定义一个变量 `__all__` 来明确地列出需要导出的内容
```python
# somemodule.py
def spam():
	pass

def grok():
	pass

blah = 42

# Only export 'spam' and 'grok'
__all__ = ['spam', 'grok']
```

### 使用相对路径名导入包中子模块
在包内，既可以使用相对路径也可以使用绝对路径来导入。 举个例子：
```python
# mypackage/A/spam.py
from mypackage.A import grok # OK
from . import grok # OK
import grok # Error (not found)
```

像mypackage.A这样使用绝对路径名的不利之处是这将顶层包名硬编码到你的源码中。如果你想重新组织它，你的代码将更脆弱，很难工作。 举个例子，如果你改变了包名，你就必须检查所有文件来修正源码。 同样，硬编码的名称会使移动代码变得困难

尽管使用相对导入看起来像是浏览文件系统，但是不能到定义包的目录之外。也就是说，使用点的这种模式从不是包的目录中导入将会引发错误。

如果包的部分被作为脚本直接执行，那它们将不起作用 例如：
```python
% python3 mypackage/A/spam.py # Relative imports fail
```

另一方面，如果你使用Python的-m选项来执行先前的脚本，相对导入将会正确运行。 例如：
```python
% python3 -m mypackage.A.spam # Relative imports work
```

### 你想将一个模块分割成多个文件。但是你不想将分离的文件统一成一个逻辑模块时使已有的代码遭到破坏
程序模块可以通过变成包来分割成多个独立的文件

### 利用命名空间导入目录分散的代码
在统一不同的目录里统一相同的命名空间，但是要删去用来将组件联合起来的 `__init__.py` 文件。

在这里工作的机制被称为“包命名空间”的一个特征。从本质上讲，包命名空间是一种特殊的封装设计，为合并不同的目录的代码到一个共同的命名空间。对于大的框架，这可能是有用的，因为它允许一个框架的部分被单独地安装下载。它也使人们能够轻松地为这样的框架编写第三方附加组件和其他扩展。

包命名空间的关键是确保顶级目录中没有`__init__.py`文件来作为共同的命名空间。缺失`__init__.py`文件使得在导入包的时候会发生有趣的事情：这并没有产生错误，解释器创建了一个由所有包含匹配包名的目录组成的列表。特殊的包命名空间模块被创建，只读的目录列表副本被存储在其`__path__`变量中。

包命名空间的一个重要特点是任何人都可以用自己的代码来扩展命名空间。举个例子，假设你自己的代码目录像这样：
```python
my-package/
	spam/
		custom.py
```

如果你将你的代码目录和其他包一起添加到sys.path，这将无缝地合并到别的spam包目录中：
```python
import spam.custom
import spam.grok
import spam.blah
```

一个包是否被作为一个包命名空间的主要方法是检查其`__file__`属性。如果没有，那包是个命名空间。这也可以由其字符表现形式中的“namespace”这个词体现出来。
```python
spam.__file__  # 如果抛出 AttributeError: 'module' object has no attribute '__file__', 则表明其为包命名空间
```

### 重新加载已加载的模块
使用imp.reload()来重新加载先前加载的模块

reload()擦除了模块底层字典的内容，并通过重新执行模块的源代码来刷新它。模块对象本身的身份保持不变。因此，该操作在程序中所有已经被导入了的地方更新了模块。

尽管如此，reload()没有更新像”from module import name”这样使用import语句导入的定义。
```python
# spam.py
def bar():
	print('bar')

def grok():
	print('grok')

import spam
from spam import grok

spam.bar()		# bar
spam.grok()		# grok
```

不退出Python修改spam.py的源码，将grok()函数改成这样：
```python
def grok():
	print('New grok')
```

然后重新加载:
```python
import imp
imp.reload(spam)

spam.bar()		# bar
grok()			# grok , 注意: 不是New grok
spam.grok()		# New grok
```

### 运行目录或压缩文件
如果你的应用程序已经有多个文件，你可以把你的应用程序放进它自己的目录并添加一个 `__main__.py` 文件。举个例子，你可以像这样创建目录：
```python
myapplication/
	spam.py
	bar.py
	grok.py
	__main__.py
```

如果`__main__.py`存在，你可以简单地在顶级目录运行Python解释器：
```shell
bash % python3 myapplication
```

解释器将执行__main__.py文件作为主程序. 如果你将你的代码打包成zip文件，这种技术同样也适用，举个例子：
```shell
bash % ls
spam.py bar.py grok.py __main__.py
bash % zip -r myapp.zip *.py
bash % python3 myapp.zip
... output from __main__.py ...
```

### 读取位于包中的数据文件
假设你的包中的文件组织成如下：
```python
mypackage/
	__init__.py
	somedata.dat
	spam.py
```

现在假设spam.py文件需要读取somedata.dat文件中的内容。你可以用以下代码来完成：
```python
# spam.py
import pkgutil
data = pkgutil.get_data(__package__, 'somedata.dat')
```

要读取数据文件，你可能会倾向于编写使用内置的I/ O功能的代码，如open()。但是这种方法也有一些问题:
- 首先，一个包对解释器的当前工作目录几乎没有控制权。因此，编程时任何I/O操作都必须使用绝对文件名。由于每个模块包含有完整路径的`__file__`变量，这弄清楚它的路径不是不可能，但它很凌乱。
- 包通常安装作为.zip或.egg文件，这些文件像文件系统上的一个普通目录一样不会被保留。因此，你试图用open()对一个包含数据文件的归档文件进行操作，它根本不会工作。

### 将文件夹加入到sys.path
有几种常用的方式将新目录添加到sys.path。
- 你可以使用PYTHONPATH环境变量来添加。

- 创建一个.pth文件，将目录列举出来，像这样：

	```python
	# myapplication.pth
	/some/dir
	/other/dir
	```

	这个.pth文件需要放在某个Python的site-packages目录，通常位于/usr/local/lib/python3.3/site-packages 或者 ~/.local/lib/python3.3/sitepackages。当解释器启动时，.pth文件里列举出来的存在于文件系统的目录将被添加到sys.path

- 通过硬编码的方式
	```python
	import sys
	sys.path.insert(0, '/some/dir')
	sys.path.insert(0, '/other/dir')
	```

	这种方式尽量不要使用

### 通过字符串名导入模块
使用 `importlib.import_module()` 函数来手动导入名字为字符串给出的一个模块或者包的一部分。
```python
import importlib
math = importlib.import_module('math')
```

如果你正在使用的包，import_module()也可用于相对导入。但是，你需要给它一个额外的参数。例如：
```python
import importlib
# Same as 'from . import b'
b = importlib.import_module('.b', __package__)
```

### 安装私有的包
Python 有一个用户安装目录，通常类似 `˜/.local/lib/python3.3/site-packages` 。要强制在这个目录中安装包，可使用安装选项 `–user`。例如：
```python
python3 setup.py install --user
pip install --user packagename
```

在sys.path 中用户的 `site-packages` 目录位于系统的 `site-packages` 目录之前。因此，你安装在里面的包就比系统已安装的包优先级高

### 创建新的Python 环境
你可以使用pyvenv 命令创建一个新的“虚拟”环境。这个命令被安装在Python解释器同一目录，或Windows 上面的Scripts 目录中。
```python
pyvenv Spam
```

传给pyvenv 命令的名字是将要被创建的目录名。当被创建后，Span 目录像下面这样：
```python
cd Spam
ls 			# bin include lib pyvenv.cfg
```

在bin 目录中，你会找到一个可以使用的Python 解释器. 有了一个新的虚拟环境，下一步就是安装一个包管理器，比如distribute 或pip。但安装这样的工具和包的时候，你需要确保你使用的是虚拟环境的解释器。它会将包安装到新创建的site-packages 目录中去。

如果你想将一个已经安装的包作为虚拟环境的一部分，可以使用“–system-site-packages”选项来创建虚拟环境
```python
bash % pyvenv --system-site-packages Spam
```

### 你已经编写了一个有用的库，想将它分享给其他人
- 第一件事就是给它一个唯一的名字，并且清理它的目录结构。例如，一个典型的函数库包会类似下面这样：
	```python
	projectname/
		README.txt
		Doc/
			documentation.txt
		projectname/
			__init__.py
			foo.py
			bar.py
			utils/
				__init__.py
				spam.py
				grok.py
		examples/
			helloworld.py
	```

- 编写setup.py
	```python
	# setup.py
	from distutils.core import setup
	setup(name='projectname',
	version='1.0',
	author='Your Name',
	author_email='you@youraddress.com',
	url='http://www.you.com/projectname',
	packages=['projectname', 'projectname.utils'],
	)
	```

- 下一步，就是创建一个MANIFEST.in 文件，列出所有在你的包中需要包含进来的非源码文件
	```python
	# MANIFEST.in
	include *.txt
	recursive-include examples *
	recursive-include Doc *
	```
- 创建源码分发包
	```python
	bash python3 setup.py sdist
	```