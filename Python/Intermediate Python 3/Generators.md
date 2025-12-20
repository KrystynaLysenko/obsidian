>[!NOTE] What is a *generator*?
>In Python, a _generator_ allows for the creation of [iterators](https://www.codecademy.com/resources/docs/python/iterators) without having to implement `__iter__()` and `__next__()` methods. They improve code readability, save memory by allowing for iterative access of elements, and allow for the traversal of infinite streams of data.

## Types of generators
There are ==2 types== of generators in Python:
1. Generator Functions
2. Generator Expressions

> The contents of the generators are *not stored in memory*, unlike list's.

![[image2vector.svg]]
## *Generator Functions*
They are similar to regular functions, except they **must** return an *iterator*. Instead of using `return`, they use `yield`.

>[!NOTE] `return` vs. `yield`
> *Any code* that is written after `yield`, *will execute on the next iteration of the iterator*. The code written after `return`, however, will NOT execute.
> Also, `yield` expression *will suspend the execution of the function* and *preserve* any local variables that exist within the function.

An example of the generator function with `yield`statements:
```
def course_generator():  
  yield 'Computer Science'  
  yield 'Art'  
  yield 'Business'
```
This function will return an iterator that contains the string values ‘Computer Science’, ‘Art’, and ‘Business’. On each iteration of the iterator, each yield will return its corresponding course value.
```
courses = course_generator()  
for course in courses:  
    print(course)
```

### `next()`
To retrieve the next value from a *generator object*, we use built-in `next()` method. It looks for the next `yield` and raises `StopIteration` error, if no `yield` is found.
This operation is not limited to a single `yeild`, we also use **loops** were `yield` occurs.

## *Generator Expressions*
They allow for *clean*, *single-line* definition of an iterator. Their syntax resembles of that of *list comprehension*. But they differ in the following ways:

| Generator Expressions            | List Comprehensions                        |
| -------------------------------- | ------------------------------------------ |
| Returns a newly defined iterator | Returns a new list                         |
| Uses parentheses                 | Uses brackets                              |
Let’s look at an example of how the two compare:

```
# List comprehension
a_list = [i*i for i in range(4)]

# Generator comprehension
a_generator = (i*i for i in range(4)) #cannot be accessed directly like a list, needs to traversed
```


## Generator Methods
### `.send()`


### `.throw()`
Provides the ability to **throw an exception inside a generator** from the caller point. This is useful when we want to end the generator at a certain value or under a certain condition.
Example:
```
def generator():  
  i = 0  
  while True:  
    yield i  
    i += 1  
  
my_generator = generator()  
for item in my_generator:  
    if item == 3:  
        my_generator.throw(ValueError, "Bad value given")
```

### `.close()`
Is used to **terminate the generator early**. Once `close()` is called, the generator is finished, just like a `for` loop. Any further iteration attempts will raise `StopIteration`. `close()` raises `GeneratorException` (generally ignored, but can be handled with `try` and `except`).
Putting the `yield` expression in a `try` block we can handle the `GeneratorExit` exception. After *catching the exception* in `while` loop, we have to end the loop with `break` statement (otherwise `RuntimeError` will be occur).
Example:
```
def generator():  
  i = 0  
  while True:  
    yield i  
    i += 1  
  
my_generator = generator()  
next(my_generator)  
next(my_generator)  
my_generator.close()  
next(my_generator) # raises StopGenerator exception
```

## Connection Generators
Sometimes, it is useful to **combine multiple generators into 1**.  It is similar to using `itertools` `chain()` method that combines iterators.
==In order to combine generators, we use `yield from` statement.==

Example:
```
def cs_courses():  
    yield 'Computer Science'  
    yield 'Artificial Intelligence'  
  
def art_courses():  
    yield 'Intro to Art'  
    yield 'Selecting Mediums'  
  
  
def all_courses():  
    yield from cs_courses()  
    yield from art_courses()  
  
combined_generator = all_courses()
```

## Generator Pipelines (nested generators)
To pipeline generators, the output of one generator function can be the input of another generator function. That resulting generator can then be used as input for another generator function, and so on.
```
def number_generator():  
  i = 0  
  while True:  
    yield i  
    i += 1  
      
def even_number_generator(numbers):  
  for n in numbers:  
    if n % 2 == 0:  
      yield n  
  
even_numbers = even_number_generator(number_generator())  
  
for e in even_numbers:  
  print(e)  
  if e == 100:  
    break
```

