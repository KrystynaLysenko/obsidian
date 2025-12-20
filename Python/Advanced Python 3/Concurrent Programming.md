Python uses *3 modules* to implement concurrent programming:
- `threading`
- `asyncio`
- `multithreading`

## `threading` module
A _thread_ is a unique flow of execution. In Python, threads do not actually run simultaneously. they merely appear to do so. Generally, threading will perform much better than sequential programming if tasks within your program spend a lot of time waiting for external events to occur.

To *create* a thread instance in Python, we use the following code:
```
import threading
example_thread = threading.Thread(target=some_function, args=(some_arg,))
```

- `target`: this is the function you want to execute with thread(s). It defaults to `None`.
- `args`: this is the argument or set of arguments applied to the target function. It is a tuple and defaults to `None`.

After creating a thread, we need to start it:
```
example_thread.start()
```


### Joining a thread
We use `join()` to tell one thread to wait for the other thread to complete.


## `asyncio` module
This module uses `async` and `wait`  to execute asynchronous code.

The `async` keyword declares a function as a coroutine. *Coroutines* are functions that may return normally with a value or may suspend themselves internally and return a continuation. They allow the tasks to be pause and resumed to mimic multitasking. The are a part of asynchronous programs in Python.

The `await` keyword suspends execution of the current task until what is awaited is completed.

```
import asyncio  
async def hello_async():  
  print("hello")  
  await asyncio.sleep(3)  
  print("how are you?")
```

To run the coroutine, we have to use the following syntax:

```
loop = asyncio.get_event_loop()
loop.run_until_complete(hello_async())
```

> **Note**: this syntax *has been updated* as of Python 3.7. It is now:

```
asyncio.run(hello_async)
```

If we wanted to run multiple tasks, we can do a setup that is similar to how we created multiple threads. Let’s walk through the following code:

```
async def main(): 
	tasks = [task1(arg1), task2(arg2), task3(arg3)]  
	await asyncio.gather(*tasks) 
```

## `multiprocessig` module
This module is different from `threading` and `asyncio`, cause it allows the user to leverage multiple processors on a given machine at the same time. It is powered by *subprocesses*, instead of asynchronous tasks.

To create a process in Python, we do the following:

```
import multiprocessing

p = multiprocessing.Process(target=target_function, args=(arg,)) 
# arguments are identical to threading
```

Also identical to the threading module, to start the process, we use:

```
p.start()
```

We can create a list of processes with *list comprehension*, and also we can `join` processes the same way as threads.