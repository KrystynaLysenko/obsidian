## `Lambda` functions
In Python, a lambda function (also called anonymous function). Example:
```
add_two = lambda my_input: my_input + 2
```
1. The function is stored in a variable called `add_two`.
2. The `lambda` keyword *declares that this is a lambda function* (similar to how we use `def` to declare a normal function).
3. `my_input` is a *parameter* used to hold the value passed to `add_two`.
4. In the lambda function version, we are returning `my_input + 2` ==*without the use of a `return` keyword*== (the normal Python function explicitly uses the keyword `return`).


**We can also use conditionals in lambda functions**. Example:
```
check_if_A_grade = lambda grade: 'Got an A!' if grade >= 90 else 'Did not get an A.'
```
This is what our line of code does:
1. `lambda grade:` declares a lambda function with the parameter `grade`
2. Return `'Got an A!'` if this statement is true

*Lambda functions are the preferred way of creating one-line functions*. The reduced syntax assists code *readability* and the functions can be implemented *where code reuse is not the primary objective*.

## Higher Order Functions
**Higher order function** is a function that takes another *function as an argument*, or *returns* it.
### Functions as First-Class Objects
In Python, ==all functions==, including the ones we’ve written, are classified as _first-class objects_ (sometimes also called _first-class citizens_ or _first-class functions_). This means they have *four important characteristics:*
1. First-class objects can be stored as **variables**.
2. First-class objects can be passed as **arguments** to a function.
3. First-class objects can be **returned** by a function.
4. First-class objects can be **stored in data structures** (e.g., lists, dictionaries, etc.).

### Built-In Higher-Order Functions
We will take a look at three distinct higher-order functions:

1. `map()`
2. `filter()`
3. `reduce()`

#### ==`map()`==
Takes a name of a **function** and an **iterable** object, and applies the function to every iteration, returns a **map** object. We can make a **list** out of a map object with a `list()` function.

![[Map()-Function 1.gif]]This type of functions works best with *anonymous* (lambda) functions. In that case we don't need to define a new named function, if the function won't be reused anywhere else. Example:
```
doubled = map(lambda input: input*2, int_list)  
  
print(list(doubled))
```

#### ==`filter()`==
Similarly to `map()` takes a function and an iterable as arguments. The goal if to *filter* values out of the iterable. It accomplishes the goal by applying passed filtering to each element in the iterable.
**The filtering function** should be returning a **boolean** value: `True` or `False`. The returned ==`filter` object will hold values that returned `True`==.![[Filter()-Function.gif]]
For example, this filtering function will return only names that start with 'M':
```
names = ["margarita", "Linda", "Masako", "Maki", "Angela"]  
  
M_names = filter(lambda name: name[0] == "M" or name[0] == "m", names)  
  
print(list(M_names))
```
In this example:
1. `filter()` takes filtering function and a `list` of names.
2. The `filter()` iterates thru the names and applies the filtering function.
3. If the condition is `True`, a value is added to a `filter` object.
4. The `filter` object is returned and converted to a `list`

#### ==`reduce()`==
- Must be **imported** from `funtools`.
- Return a **single** value. ![[Reduce()-Function.gif]]
For example, a function to multiply together all values in a list:
```
from functools import reduce  
  
int_list = [3, 6, 9, 12]  
  
reduced_int_list = reduce(lambda x,y: x*y, int_list)  
  
print(reduced_int_list)
```

In this example:
1. `reduce` takes 1 arguments: a function and a list of ints.
2. `lambda` function takes 2 numbers and multiplies them together.
3. `reduce()` function applies a `lambda` function to first 2 arguments.
4. the result of the multiplication is multiplied by a next int in the list, and so on.
5. last value is *returned* by `reduce()`.
### Decorators


 


