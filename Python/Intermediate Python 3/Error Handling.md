## Exceptions
### `raise`
We can throw our own exceptions with a `raise` keyword. We want to raise it when we think a mistake night occur in our program. 
This allows us to stop the program and provides a useful error message, instead of allowing an error to occur. We have to pair `raise` with a specific exception class name.
```
raise NameError  # calls contructor method without any arguments (no custom message)
# or  
raise NameError('Custom Message')
```
When no built-in exception makes sense, we use a generic `Exception` class with a custom error message. As a general rule of thumb, use an exception that provides the best explanation for the expected error for both the user and anyone that will read the code.

### `try / except`
Exception handling allows our program to continue executing even after the exception was encountered. 
We have to be as specific as possible with exceptions. We can use an exception name on it's own, we can also assign a variable name to is with a `as` keyword.
We can catch *multiple exceptions* with *one* except clause:
```
try:  
    # Some code to try!  
except (NameError, ZeroDivisionError) as e:  
    print('We hit an Exception!')  
    print(e)
```
Or we can use an except clause for each exception:
```
try:  
    # Some code to try!  
except NameError:  
    print('We hit a NameError Exception!')  
except KeyError:  
    print('We hit a TypeError Exception!')  
except Exception:  
    print('We hit an exception that is not a NameError or TypeError!')
```
We also add an `else` clause. Python will only execute the `else` clause if no exception was encountered in the `try` clause.
`finaly` clause executes no matter what. `finaly` can be used without the `except` or `else` clauses:
```
try:  
    check_password()  
finally:  
    load_footer()  
    # Other code we always want to run
```
## User-defined exceptions
User-defined exceptions are exceptions that we create to allow for better readability in our program’s [errors](https://www.codecademy.com/resources/docs/python/errors). The core syntax looks like this:

```
class CustomError(Exception):    pass
```
They have to inherit from the `Exception` class. Usually, names of exception classes *end with* `Error` word.
To *customize* user-defined exceptions, we can add a constructor with parameters, and override `__str__()` method, to *return* a custom message when the exception is hit.

***Traceback*** is a summary of an exception included in a program’s output which includes the exception type, a message, and the series of function calls that lead to the exception.

