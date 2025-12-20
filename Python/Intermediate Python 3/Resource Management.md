Computer resources are: *memory, storage, and power*. One of the ways to manage resources is the use of *context managers*.
A *context manager* is an *object* that takes care of the *assigning* and *releasing* of resources (files, database connections, etc).
Proper use of the context managers gives the following benefits:
- Preventing resource leaks
- Preventing crashes
- Decreasing the vulnerability of our data
- Preventing program slow-down.

### Class based Context Managers
We can write our own *context managers*.
They should override the following methods:
1. `__init__()`: initializes our context manager, usually has 3 parameters:
	1. `self`: standard for all class methods
	2. `file` : a path to a file
	3. `mode`: file mode, reading `r`, writing `w`,or both `r+` ([[File Modes]]).
		    
2. `__enter__()`: takes care of opening resources, begins *runtime context*. Usually, *returns opened file*.
3. `__exit__()`: closes open resources that are no longer in use.

Example:
```
class ContextManager:  
  def __init__(self):  
    print('Initializing class...')  
  
  def __enter__(self):  
    print('Entering context...')  
  
  def __exit__(self, *exc):  
    print('Exiting context...')
```

By defining these two methods, we are implementing the _context management protocol_ - a guideline for the required methods for a context manager.
```
with ContextManager() as cm:  
  print('Code inside with statement')
```

Output:
```
Initializing class...  
Entering context...  
Code inside with statement  
Exiting context...
```

#### Contextlib
We can create context managers with `contextlib` module. They use *generator functions* (they use `yield`) and `@contexmanager` decorator. We don't have to create a class, we can use a simple function.
1. first we import:
```
from contextlib import contextmanager
```
2. we wrap our function with the decorator
```
@contextmanager  
def open_file_contextlib(file, mode):  
  opened_file = open(file, mode)  
try:  
   yield opened_file  
finally:  
   opened_file.close()
```