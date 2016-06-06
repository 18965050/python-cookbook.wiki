## 并发编程
<font color="red">
在进行本章开始前, 需要先了解下Python中的GIL(Global Interpreter Lock). 以下内容摘自网上:

首先需要明确的一点是 GIL 并不是Python的特性，它是在实现Python解析器(CPython)时所引入的一个概念。就好比C++是一套语言（语法）标准，但是可以用不同的编译器来编译成可执行代码。有名的编译器例如GCC，INTEL C++，Visual C++等。Python也一样，同样一段代码可以通过CPython，PyPy，Psyco等不同的Python执行环境来执行。像其中的JPython就没有GIL。然而因为CPython是大部分环境下默认的Python执行环境。所以在很多人的概念里CPython就是Python，也就想当然的把 GIL 归结为Python语言的缺陷。所以这里要先明确一点：GIL并不是Python的特性，Python完全可以不依赖于GIL 

那么CPython实现中的GIL又是什么呢？GIL全称 Global Interpreter Lock 为了避免误导，我们还是来看一下官方给出的解释：
In CPython, the global interpreter lock, or GIL, is a mutex that prevents multiple native threads from executing Python bytecodes at once. This lock is necessary mainly because CPython’s memory management is not thread-safe. (However, since the GIL exists, other features have grown to depend on the guarantees that it enforces.)

好吧，是不是看上去很糟糕？一个防止多线程并发执行机器码的一个Mutex，乍一看就是个BUG般存在的全局锁嘛！别急，我们下面慢慢的分析。

**为什么会有GIL**

由于物理上得限制，各CPU厂商在核心频率上的比赛已经被多核所取代。为了更有效的利用多核处理器的性能，就出现了多线程的编程方式，而随之带来的就是线程间数据一致性和状态同步的困难。 即使在CPU内部的Cache也不例外 ，为了有效解决多份缓存之间的数据同步时各厂商花费了不少心思，也不可避免的带来了一定的性能损失。

Python当然也逃不开，为了利用多核，Python开始支持多线程。 而解决多线程之间数据完整性和状态同步的最简单方法自然就是加锁。 于是有了GIL这把超级大锁，而当越来越多的代码库开发者接受了这种设定后，他们开始大量依赖这种特性（即默认python内部对象是thread-safe的，无需在实现时考虑额外的内存锁和同步操作）。

慢慢的这种实现方式被发现是蛋疼且低效的。但当大家试图去拆分和去除GIL的时候，发现大量库代码开发者已经重度依赖GIL而非常难以去除了。有多难？做个类比，像MySQL这样的“小项目”为了把Buffer Pool Mutex这把大锁拆分成各个小锁也花了从5.5到5.6再到5.7多个大版为期近5年的时间，本且仍在继续。MySQL这个背后有公司支持且有固定开发团队的产品走的如此艰难，那又更何况Python这样核心开发和代码贡献者高度社区化的团队呢？

所以简单的说GIL的存在更多的是历史原因。如果推到重来，多线程的问题依然还是要面对，但是至少会比目前GIL这种方式会更优雅。

**GIL的影响**

从上文的介绍和官方的定义来看，GIL无疑就是一把全局排他锁。毫无疑问全局锁的存在会对多线程的效率有不小影响。甚至就几乎等于Python是个单线程的程序。那么读者就会说了，全局锁只要释放的勤快效率也不会差啊。只要在进行耗时的IO操作的时候，能释放GIL，这样也还是可以提升运行效率的嘛。或者说再差也不会比单线程的效率差吧。理论上是这样，而实际上呢？Python比你想的更糟。

下面我们就对比下Python在多线程和单线程下得效率对比。测试方法很简单，一个循环1亿次的计数器函数。一个通过单线程执行两次，一个多线程执行。最后比较执行总时间。测试环境为双核的Mac pro。注：为了减少线程库本身性能损耗对测试结果带来的影响，这里单线程的代码同样使用了线程。只是顺序的执行两次，模拟单线程。
<pre>
```python
#! /usr/bin/python
from threading import Thread
import time
def my_counter():
  i = 0
  for _ in range(100000000):
    i = i + 1
  return True
def main():
  thread_array = {}
  start_time = time.time()
  for tid in range(2):
    t = Thread(target=my_counter)
    t.start()
    thread_array[tid] = t
  for i in range(2):
    thread_array[i].join()
  end_time = time.time()
  print("Total time: {}".format(end_time - start_time))
if __name__ == '__main__':
  main()
```
</pre>

同时执行的两个并发线程(multi_thread.py)
<pre>
```python
#! /usr/bin/python
from threading import Thread
import time
def my_counter():
  i = 0
  for _ in range(100000000):
    i = i + 1
  return True
def main():
  thread_array = {}
  start_time = time.time()
  for tid in range(2):
    t = Thread(target=my_counter)
    t.start()
    thread_array[tid] = t
  for i in range(2):
    thread_array[i].join()
  end_time = time.time()
  print("Total time: {}".format(end_time - start_time))
if __name__ == '__main__':
  main()
```
</pre>

结果发现, python在多线程的情况下居然比单线程整整慢了45%. 原因也很简单, 各个线程调度之间是存在上下文切换的, 这个需要耗时. 

**如何避免受到GIL的影响**
说了那么多，如果不说解决方案就仅仅是个科普帖，然并卵。GIL这么烂，有没有办法绕过呢？我们来看看有哪些现成的方案。

*用multiprocess替代Thread*

multiprocess库的出现很大程度上是为了弥补thread库因为GIL而低效的缺陷。它完整的复制了一套thread所提供的接口方便迁移。唯一的不同就是它使用了多进程而不是多线程。每个进程有自己的独立的GIL，因此也不会出现进程之间的GIL争抢。

当然multiprocess也不是万能良药。它的引入会增加程序实现时线程间数据通讯和同步的困难。就拿计数器来举例子，如果我们要多个线程累加同一个变量，对于thread来说，申明一个global变量，用thread.Lock的context包裹住三行就搞定了。而multiprocess由于进程之间无法看到对方的数据，只能通过在主线程申明一个Queue，put再get或者用share memory的方法。这个额外的实现成本使得本来就非常痛苦的多线程程序编码，变得更加痛苦了。

*用其他解析器*
之前也提到了既然GIL只是CPython的产物，那么其他解析器是不是更好呢？没错，像JPython和IronPython这样的解析器由于实现语言的特性，他们不需要GIL的帮助。然而由于用了Java/C#用于解析器实现，他们也失去了利用社区众多C语言模块有用特性的机会。所以这些解析器也因此一直都比较小众。毕竟功能和性能大家在初期都会选择前者， Done is better than perfect 。 

*所以没救了么？*

当然Python社区也在非常努力的不断改进GIL，甚至是尝试去除GIL。并在各个小版本中有了不少的进步。

- 将切换颗粒度从基于opcode计数改成基于时间片计数

- 避免最近一次释放GIL锁的线程再次被立即调度

- 新增线程优先级功能（高优先级线程可以迫使其他线程释放所持有的GIL锁）

**总结**
Python GIL其实是功能和性能之间权衡后的产物，它尤其存在的合理性，也有较难改变的客观因素。从本分的分析中，我们可以做以下一些简单的总结：

- 因为GIL的存在，只有IO Bound场景下得多线程会得到较好的性能
- 如果对并行计算性能较高的程序可以考虑把核心部分也成C模块，或者索性用其他语言实现
- GIL在较长一段时间内将会继续存在，但是会不断对其进行改进

</font>


### 启动与停止线程
使用threading模块
```python
# Code to execute in an independent thread
import time
def countdown(n):
	while n > 0:
		print('T-minus', n)
		n -= 1
		time.sleep(5)

# Create and launch a thread
from threading import Thread
t = Thread(target=countdown, args=(10,))
t.start()
```

当你创建好一个线程对象后，该对象并不会立即执行，除非你调用它的start()方法（当你调用start() 方法时，它会调用你传递进来的函数，并把你传递进来的参数传递给该函数）。Python 中的线程会在一个单独的系统级线程中执行（比如说一个POSIX 线程或者一个Windows 线程），这些线程将由操作系统来全权管理。线程一旦启动，将独立执行直到目标函数返回。你可以查询一个线程对象的状态，看它是否还在执行：
```python
if t.is_alive():
	print('Still running')
else:
	print('Completed')
```

你也可以将一个线程加入到当前线程，并等待它终止
```python
t.join()
```

如果要在后台运行, 可以
```python
t = Thread(target=countdown, args=(10,), daemon=True)
```

也可以通过继承Thread类.
```python
from threading import Thread
import time

class CountdownTask:
    def __init__(self):
        self._running = True

    def terminate(self):
        self._running = False

    def run(self, n):
        while self._running and n > 0:
            print("T-minus", n)
            n -= 1
            time.sleep(5)

c = CountdownTask(5)
c.start()

# 或者
c = CountdownTask()
t = Thread(target=c.run, args=(10,))
t.start()
```

### 判断线程是否已经启动
其实这个问题讲的是线程的同步机制. 可以使用event
```python
from threading import Thread, Event
import time

# Code to execute in an independent thread
def countdown(n, started_evt):
    print("countdown starting")
    started_evt.set() 
    while n > 0:
        print("T-minus", n)
        n -= 1
        time.sleep(5)

# Create the event object that will be used to signal startup
started_evt = Event()

# Launch the thread and pass the startup event
print("Launching countdown")
t = Thread(target=countdown, args=(10,started_evt))
t.start()

# Wait for the thread to start
started_evt.wait()
print("countdown is running")

```

event 对象最好单次使用，就是说，你创建一个event 对象，让某个线程等待这个对象，一旦这个对象被设置为真，你就应该丢弃它。如果一个线程需要不停地重复使用event 对象，你最好使用Condition 对象来代替
```python
import threading
import time

class PeriodicTimer:
    def __init__(self, interval):
        self._interval = interval
        self._flag = 0
        self._cv = threading.Condition()

    def start(self):
        t = threading.Thread(target=self.run)
        t.daemon = True
        t.start()

    def run(self):
        '''
        Run the timer and notify waiting threads after each interval
        '''
        while True:
            time.sleep(self._interval)
            with self._cv:
                 self._flag ^= 1
                 self._cv.notify_all()

    def wait_for_tick(self):
        '''
        Wait for the next tick of the timer
        '''
        with self._cv:
            last_flag = self._flag
            while last_flag == self._flag:
                self._cv.wait()

# Example use of the timer
ptimer = PeriodicTimer(5)
ptimer.start()

# Two threads that synchronize on the timer
def countdown(nticks):
    while nticks > 0:
        ptimer.wait_for_tick()
        print("T-minus", nticks)
        nticks -= 1

def countup(last):
    n = 0
    while n < last:
        ptimer.wait_for_tick()
        print("Counting", n)
        n += 1

threading.Thread(target=countdown, args=(10,)).start()
threading.Thread(target=countup, args=(5,)).start()

```

### 线程间通信
从一个线程向另一个线程发送数据最安全的方式可能就是使用queue 库中的队列了. 创建一个被多个线程共享的Queue 对象，这些线程通过使用put() 和get() 操作来向队列中添加或者删除元素
```python
from queue import Queue
from threading import Thread

# A thread that produces data
def producer(out_q):
	while True:
	# Produce some data
		...
		out_q.put(data)

# A thread that consumes data
def consumer(in_q):
	while True:
		# Get some data
		data = in_q.get()
		# Process the data
		...

# Create the shared queue and launch both threads
q = Queue()
t1 = Thread(target=consumer, args=(q,))
t2 = Thread(target=producer, args=(q,))
t1.start()
t2.start()
```

Queue 对象已经包含了必要的锁，所以你可以通过它在多个线程间多安全地共享数据。当使用队列时，协调生产者和消费者的关闭问题可能会有一些麻烦。一个通用的解决方法是在队列中放置一个特殊的值，当消费者读到这个值的时候，终止执行。
```python
from queue import Queue
from threading import Thread

# Object that signals shutdown
_sentinel = object()

# A thread that produces data
def producer(out_q):
	while running:
		# Produce some data
		...
		out_q.put(data)
		# Put the sentinel on the queue to indicate completion
		out_q.put(_sentinel)

# A thread that consumes data
def consumer(in_q):
	while True:
		# Get some data
		data = in_q.get()
		# Check for termination
		if data is _sentinel:
			in_q.put(_sentinel)
			break
		# Process the data
		...
```

使用队列来进行线程间通信是一个单向、不确定的过程。通常情况下，你没有办法知道接收数据的线程是什么时候接收到的数据并开始工作的。不过队列对象提供一些基本完成的特性，比如下边这个例子中的`task_done()` 和`join()` 
```python
from queue import Queue
from threading import Thread

# A thread that produces data
def producer(out_q):
	while running:
		# Produce some data
		...
		out_q.put(data)

# A thread that consumes data
def consumer(in_q):
	while True:
		# Get some data
		data = in_q.get()
		# Process the data
		...
	
		# Indicate completion
		in_q.task_done()

# Create the shared queue and launch both threads
q = Queue()
t1 = Thread(target=consumer, args=(q,))
t2 = Thread(target=producer, args=(q,))
t1.start()
t2.start()

# Wait for all produced items to be consumed
q.join()
```

如果一个线程需要在一个“消费者”线程处理完特定的数据项时立即得到通知，你可以把要发送的数据和一个Event 放到一起使用，这样“生产者”就可以通过这个Event 对象来监测处理的过程了。
```python
from queue import Queue
from threading import Thread, Event

# A thread that produces data
def producer(out_q):
	while running:
		# Produce some data
		...
		# Make an (data, event) pair and hand it to the consumer
		evt = Event()
		out_q.put((data, evt))
		...
		# Wait for the consumer to process the item
		evt.wait()

# A thread that consumes data
def consumer(in_q):
	while True:
		# Get some data
		data, evt = in_q.get()
		# Process the data
		...
		# Indicate completion
		evt.set()
```

Queue 对象提供一些在当前上下文很有用的附加特性。比如在创建Queue 对象时提供可选的size 参数来限制可以添加到队列中的元素数量。对于“生产者”与“消费者”速度有差异的情况，为队列中的元素数量添加上限是有意义的。比如，一个“生产者”产生项目的速度比“消费者”“消费”的速度快，那么使用固定大小的队列就可以在队列已满的时候阻塞队列，以免未预期的连锁效应扩散整个程序造成死锁或者程序运行失常。在通信的线程之间进行“流量控制”是一个看起来容易实现起来困难的问题。如果你发现自己曾经试图通过摆弄队列大小来解决一个问题，这也许就标志着你的程序可能存在脆弱设计或者固有的可伸缩问题。get() 和put() 方法都支持非阻塞方式和设定超时
```python
import queue
q = queue.Queue()
try:
	data = q.get(block=False)
except queue.Empty:
	...

try:
	q.put(item, block=False)
except queue.Full:
	...

try:
	data = q.get(timeout=5.0)
except queue.Empty:
	...
```

### 你需要对多线程程序中的临界区加锁以避免竞争条件
使用threading 库中的Lock 对象
```python
import threading

class SharedCounter:
    '''
    A counter object that can be shared by multiple threads.
    '''
    def __init__(self, initial_value = 0):
        self._value = initial_value
        self._value_lock = threading.Lock()

    def incr(self,delta=1):
        '''
		Increment the counter with locking
		'''
        with self._value_lock:
             self._value += delta

    def decr(self,delta=1):
        '''
        Decrement the counter with locking
        '''
        with self._value_lock:
             self._value -= delta
```

with 语句会在这个代码块执行前自动获取锁，在执行结束后自动释放锁。 如果不使用with语句, 应该这么写:
```python
import threading

class SharedCounter:
    '''
    A counter object that can be shared by multiple threads.
    '''
    def __init__(self, initial_value = 0):
        self._value = initial_value
        self._value_lock = threading.Lock()

    def incr(self,delta=1):
        '''
		Increment the counter with locking
		'''
        self._value_lock.acquire()
		self._value += delta
		self._value_lock.release()

    def decr(self,delta=1):
        '''
        Decrement the counter with locking
        '''
		self._value_lock.acquire()
		self._value -= delta
		self._value_lock.release()
```

相比于这种显式调用的方法，with 语句更加优雅，也更不容易出错，特别是程序员可能会忘记调用release() 方法或者程序在获得锁之后产生异常这两种情况（使用with语句可以保证在这两种情况下仍能正确释放锁）。为了避免出现死锁的情况，使用锁机制的程序应该设定为每个线程一次只允许获取一个锁

如果使用可重入锁(当一个线程已经获取锁情况下, 在调用同样使用这个锁的方法时，无需再次获取锁)RLock, 并且希望所有线程共享一个锁, 则可将锁对象定义成类级别的对象
```python
import threading
class SharedCounter:
	'''
	A counter object that can be shared by multiple threads.
	'''
	_lock = threading.RLock()

	def __init__(self, initial_value = 0):
		self._value = initial_value

	def incr(self,delta=1):
		'''
		Increment the counter with locking
		'''
		with SharedCounter._lock:
			self._value += delta

	def decr(self,delta=1):
		'''
		Decrement the counter with locking
		'''
		with SharedCounter._lock:
			self.incr(-delta)
```

### 防止死锁的加锁机制
在多线程程序中，死锁问题很大一部分是由于线程同时获取多个锁造成的。举个例子：一个线程获取了第一个锁，然后在获取第二个锁的时候发生阻塞，那么这个线程就可能阻塞其他线程的执行，从而导致整个程序假死。解决死锁问题的一种方案是为程序中的每一个锁分配一个唯一的id，然后只允许按照升序规则来使用多个锁，这个规则使用上下文管理器是非常容易实现的

### 保存线程的状态信息
thread.local() 创建一个本地线程存储对象(类似Java中的ThreadLocal)
```python
from socket import socket, AF_INET, SOCK_STREAM
import threading

class LazyConnection:
    def __init__(self, address, family=AF_INET, type=SOCK_STREAM):
        self.address = address
        self.family = AF_INET
        self.type = SOCK_STREAM
        self.local = threading.local()

    def __enter__(self):
        if hasattr(self.local, 'sock'):
            raise RuntimeError('Already connected')
        self.local.sock = socket(self.family, self.type)
        self.local.sock.connect(self.address)
        return self.local.sock
		
    def __exit__(self, exc_ty, exc_val, tb):
        self.local.sock.close()
        del self.local.sock
```

### 创建一个线程池
使用concurrent.futures.ThreadPoolExecutor(类似于Java中的ThreadPoolExecutor).
```python
from socket import AF_INET, SOCK_STREAM, socket
from concurrent.futures import ThreadPoolExecutor

def echo_client(sock, client_addr):
    '''
    Handle a client connection
    '''
    print('Got connection from', client_addr)
    while True:
        msg = sock.recv(65536)
        if not msg:
            break
        sock.sendall(msg)
    print('Client closed connection')
    sock.close()

def echo_server(addr):
    print('Echo server running at', addr)
    pool = ThreadPoolExecutor(128)
    sock = socket(AF_INET, SOCK_STREAM)
    sock.bind(addr)
    sock.listen(5)
    while True:
        client_sock, client_addr = sock.accept()
        pool.submit(echo_client, client_sock, client_addr)

echo_server(('',15000))

```

### 简单的并行编程(利用多核CPU)
concurrent.futures 库提供了一个ProcessPoolExecutor 类，可被用来在一个单独的Python 解释器中执行计算密集型函数.
```python
from concurrent import futures
def find_all_robots(logdir):
	'''
	Find all hosts across and entire sequence of files
	'''
	files = glob.glob(logdir+'/*.log.gz')
	all_robots = set()
	with futures.ProcessPoolExecutor() as pool:
		for robots in pool.map(find_robots, files):
		all_robots.update(robots)
	return all_robots
```

ProcessPoolExecutor 的典型用法如下：
```python
from concurrent.futures import ProcessPoolExecutor
with ProcessPoolExecutor() as pool:
	...
	do work in parallel using pool
	...
```

被提交到池中的工作必须被定义为一个函数。有两种方法去提交。如果你想让一个列表推导或一个map() 操作并行执行的话，可使用pool.map()
```python
# A function that performs a lot of work
def work(x):
	...
	return result

# Nonparallel code
results = map(work, data)

# Parallel implementation
with ProcessPoolExecutor() as pool:
	results = pool.map(work, data)
```

另外，你可以使用pool.submit() 来手动的提交单个任务
```python
# Some function
def work(x):
	...
	return result

with ProcessPoolExecutor() as pool:
	...
	# Example of submitting work to the pool
	future_result = pool.submit(work, arg)

	# Obtaining the result (blocks until done)
	r = future_result.result()
	
	# 通过回调函数, 不阻塞
	future_result.add_done_callback(when_done)
```

### GIL问题
- 使用multiprocessing替代multithreading

- 使用C扩展编程技术。主要思想是将计算密集型任务转移给C，跟Python 独立，在工作的时候在C代码中释放GIL。


### 定义一个Actor任务
简单来讲，一个actor 就是一个并发执行的任务，只是简单的执行发送给它的消息任务。响应这些消息时，它可能还会给其他actor 发送更进一步的消息。actor 之间的通信是单向和异步的。因此，消息发送者不知道消息是什么时候被发送，也不会接收到一个消息已被处理的回应或通知。
```python
from queue import Queue
from threading import Thread, Event

# Sentinel used for shutdown
class ActorExit(Exception):
    pass

class Actor:
    def __init__(self):
        self._mailbox = Queue()

    def send(self, msg):
        '''
        Send a message to the actor
        '''
        self._mailbox.put(msg)

    def recv(self):
        '''
        Receive an incoming message
        '''
        msg = self._mailbox.get()
        if msg is ActorExit:
            raise ActorExit()
        return msg

    def close(self):
        '''
        Close the actor, thus shutting it down
        '''
        self.send(ActorExit)

    def start(self):
        '''
        Start concurrent execution
        '''
        self._terminated = Event()
        t = Thread(target=self._bootstrap)
        t.daemon = True
        t.start()

    def _bootstrap(self):
        try:
            self.run()
        except ActorExit:
            pass
        finally:
            self._terminated.set()

    def join(self):
        self._terminated.wait()

    def run(self):
        '''
        Run method to be implemented by the user
        '''
        while True:
            msg = self.recv()

# Sample ActorTask
class PrintActor(Actor):
    def run(self):
        while True:
            msg = self.recv()
            print("Got:", msg)

if __name__ == '__main__':
    # Sample use
    p = PrintActor()
    p.start()
    p.send("Hello")
    p.send("World")
    p.close()
    p.join()

```

### 使用生成器(协程, 又被成为用户级线程或绿色线程)代替线程
这部分内容参见 fluent python, 这里不做详细说明

### 多个线程队列轮询
使用select()或poll()函数
```python
import queue
import socket
import os

class PollableQueue(queue.Queue):
    def __init__(self):
        super().__init__()
        # Create a pair of connected sockets        
        if os.name == 'posix':
            self._putsocket, self._getsocket = socket.socketpair()
        else:
            # Compatibility on non-POSIX systems
            server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
            server.bind(('127.0.0.1', 0))
            server.listen(1)
            self._putsocket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
            self._putsocket.connect(server.getsockname())
            self._getsocket, _ = server.accept()
            server.close()

    def fileno(self):
        return self._getsocket.fileno()

    def put(self, item):
        super().put(item)
        self._putsocket.send(b'x')

    def get(self):
        self._getsocket.recv(1)
        return super().get()

# Example code that performs polling:

if __name__ == '__main__':
    import select
    import threading
    import time

    def consumer(queues):
        '''
        Consumer that reads data on multiple queues simultaneously
        '''
        while True:
            can_read, _, _ = select.select(queues,[],[])
            for r in can_read:
                item = r.get()
                print('Got:', item)

    q1 = PollableQueue()
    q2 = PollableQueue()
    q3 = PollableQueue()
    t = threading.Thread(target=consumer, args=([q1,q2,q3],))
    t.daemon = True
    t.start()

    # Feed data to the queues
    q1.put(1)
    q2.put(10)
    q3.put('hello')
    q2.put(15)

    # Give thread time to run
    time.sleep(1)

```

### 在Unix 系统上面启动守护进程
大体思想是这样的，首先，一个守护进程必须要从父进程中脱离。这是由os.fork() 操作来完成的，并立即被父进程终止。在子进程变成孤儿后，调用os.setsid() 创建了一个全新的进程会话，并设置子进程为首领。它会设置这个子进程为新的进程组的首领，并确保不会再有控制终端。