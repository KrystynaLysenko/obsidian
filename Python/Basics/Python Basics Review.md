### **Function**
Functions make code reusable and repeatable.
#### Creating a Functions
To create a function in Python we have to use the following syntax:
```
def my_function(parameter1, parameter2):
	# body of a function
```
1. `def` is a keyword to declare function.
2. `my_function` is the name of the function
3. `(parameter1, parameter2)` is a list of parameters
#### Calling a Function
In order to call a function, we need to type in the name of the function with parentheses.

#### Parameters
Functions can have parameters, they are treated as local variables in the body of the function.

#### Arguments
Arguments are values that can be passed into and used as parameters.

### **Recursion**
A word that describes a process of repeatedly calling a function within itself.
Example of a recursive function:
```
def factorial(num):  
   if num == 1:  
       return 1  
   else:  
       return num * factorial(num-1)
```

A recursive function contains two parts: *recursive step* and *base case*.

##### Recursive Step
The line that calls a function within itself.

##### Base Case
The base case is the case where recursion stops. It helps to avoid *infinite* recursion.
#### Why Recurse?

There are a few advantages of using recursion:

- It produces clear code, reducing the need to repeat code.
- It can be used for advanced data structures problems.
- It splits a complex task into smaller tasks.
### Lambda Functions
It is a simple anonymous function and is defined **without a name**.

#### Lambda Function Syntax
Lambda functions are defined with a **lambda** keyword (instead of `def`) and have *no name*.
It can have *multiple arguments* and usually is contained within one line of code.
```
lamda argument(s): expression
```
Example:
```
add_two = lambda x: x + 2
```
In the example above `x` is an **argument**, `x + 2` is an **expression**. Assigning the lambda function to the variable `add_two`, we can call the function using `add_two()`. The function is still considered *anonymous* because it is created without `def`.

#### Why Use Lambda Functions?
- When we want to write a quick function with one line.
- When we want to combine with other built-in functions such as `map()`, `filter()` and `apply()` to filter data.
### Scope (not finished)
### Object-Oriented Programming in Python
#### Objects and classes
*Object-Oriented Programming (OOP)* is a programming paradigm that allows for the organization of code with data states and functionalities. It makes the code more abstract, modular and easy to maintain.

##### Classes
A *class* is a **data type** that encapsulates information and functions as a **blueprint** for objects.
To create a class we use a **class** keyword with *class name* followed by `:`.  A new indented line marks the beginning of the *class body*.

###### Class contains of:
1. **Class definition**.
2. **Attributes** (*Variables* that belong to the class)
	- **Instance Attributes**: defines within methods and are unique for every instance.
	- **Class Attributes**: defined within a class outside of any methods and are shared across all the instances.
3. **Methods** (*Functions* that describe the behavior of the objects created from the class)
	- **Instance Methods**: require a class instance `self` as a first parameter.
	- **Class Methods**: use the `@classmethod` decorator and take `cls` as a first parameter, representing a class itself.
	- **Static Methods**: use the `@staticmethod` decorator and do not take `self` or `cls` as a first parameter.
4. **Constructor Method** (`__init__`)
	It is automatically called when the class is created, allowing to initialize instance attributes.

###### Objects
An *abject* is an instance of a class. It contains everything from that class.

**Example of a Complete Class**
```
class Dog:
    species = "Canis familiaris"  # Class attribute

    def __init__(self, name, age):
        self.name = name  # Instance attribute
        self.age = age    # Instance attribute

    def bark(self):  # Instance method
        print(f"{self.name} says Woof!")

    @classmethod
    def common_species(cls):  # Class method
        return cls.species

    @staticmethod
    def is_dog(animal):  # Static method
        return animal in ["Dog", "Canine"]

# Creating an instance of Dog
pepper = Dog("Pepper", 5)

# Accessing instance attributes
print(pepper.name)  # Output: Pepper
print(pepper.age)   # Output: 5

# Calling instance method
pepper.bark()  # Output: Pepper says Woof!

# Calling class method
print(Dog.common_species())  # Output: Canis familiaris

# Calling static method
print(Dog.is_dog("Dog"))  # Output: True
print(Dog.is_dog("Cat"))  # Output: False

```

#### Destructors
Destructors are special functions that are called when an object gets deleted. In **Python**, the `__del__()` method is commonly used as the destructor and is called *when an object is deleted*.
```
class ClassSchedule:  
   def __init__(self, course):  
       self.course = course  
    
   def __del__(self):  
       print('You successfully deleted your schedule')
```
You can also call "**del** *object name*" and it will also trigger the **__del__()**.
#### Access modifiers
Python provides three levels of access control:
1. **Public**: Members are accessible from anywhere.
	- By default, all members within the class are **public**. These members can be *easily accessed outside of the class*, in another part of the program.
2. **Protected _**: Members are accessible within the class and its sub-classes.
	- **Protected** access, denoted with a *prefix* `_`.
	- Members *cannot be access outside of the class*, unless it's from a *subclass*.
3. **Private**: Members are accessible only within the class itself.
	- **Private** access, denoted with a prefix `__`.
	- Members can be *accessed within the class only*.
	

#### Encapsulation
In OOP Encapsulation means *wrapping* variables and methods into one unit. A popular example of encapsulation is a **class**, as it *encapsulates* **members**, such as variables and methods, forming a unit.
#### Inheritance
In OOP, it enables transferring methods and properties from one class to another. It allows for **re-usability** of code as well as **extending** the capabilities of new classes. Main components of inheritance are: **parent class** and **child class**.
##### Parent class
Also known as **base class**, is the class whose methods and properties are being given to the child class. We can define it as any other class.

##### Child class
Also known as **derived class**, is the class that is *inherits* (extends) methods and properties from the parent class. Child class **must have** the following:
- *Name* of the parent class in its definition.
- *Constructor* of the parent class *called within its constructor*.

Example: 
```
class Person:  # parent class

  def __init__(self, name, age):  # parent constructor
      self.name = name  
      self.age = age  
  def print_info(self):  
      print(self.name)  
      print(self.age)  
  
class Teacher(Person): # child class that is defined with a parent class in parenthesis 

  def __init__(self, name, age, subject):  
      self.subject = subject  
  
      Person.__init__(self, name, age) # construct of the parent class is being called inside of the child class's constructor with child parametes being passed into it
```
#### Polymorphism
Is a OOP concept of classes *sharing methods with the same name*.
Polymorphism in Python allows objects of different classes to be treated as objects of a common superclass. It enables a single function to process objects differently based on their class type, promoting flexibility and code reusability.
Example:
```
class Checking():  
   def type(self):  
       print('You have a checking account at the Codecademy Bank.')  
  
   def balance(self):  
       print('$20 left in your checking.')  
  
class Savings():  
   def type(self):  
       print('You have a savings account at the Codecademy Bank.')  
    
   def balance(self):  
       print('$1000 left in your savings.')
 
account_a = Checking()  
account_b = Savings()  
  
for account in (account_a, account_b):  
   account.type()  
   account.balance()
```
This is the output:

```
You have a checking account at the Codecademy Bank.
$20 left in your checking.
You have a savings account at the Codecademy Bank.
$1000 left in your checking.
```

### String methods
Strings in Python are defined with single quotes `''` or double quotes `""` and can contain a combination of letters, numbers, symbols and spaces.

#### String Indexing and Slicing
##### Indexing
We can access a character in a string by using its **index** (starting from `0` for the 1st character).
#### Slicing
Also, we can apply **slicing**, using the range of indexes to access multiple characters. Indexes should be separated by `:`.
We can also use **negative indices** to print letters from the back.

#### Common Build-in Functions
- **len()** - counts characters in a string (including whitespaces).
- **str.lower()**, **str.upper()**, **str.title()** - converts all letters to lower or upper case, or makes the first letter of every word uppercase, respectively.
- **str.split()** - takes a string, splits it and returns a list of strings. By default, splits by *whitespace*, but the *separator can be changed*.
### Lists
Lists in Python are **ordered collection of items** that contain *different data types* such as strings, integers, floats, and many more.
They are created with `[]`, items inside are separated with commas `,`.

#### Lists Indexing and Slicing
Items can by accessed by their indexes. We can also apply slicing, using a range of indices to access multiple items. When slicing a list in Python, the brackets should contain the ==start index, stop index, and optionally, the step==, separated by `:`.

```
list[start:stop:step]

```
#### Common Build-in Methods
- `len()` counts the items in the list
- `.append(item)` appends the item to the end of the list
- `.remove(item)` removes the item that is passed as an argument (removes the first instance of it in the list)
- `.pop(index)` removes an item at the passes index
- `.pop()` removes the last item in the list
- `.count(item)` searches for the item in the list and returns the number of matching entries found
- `.sort()` sorts the list (depending on the types of items), if numbers - ascending order, if strings - in alphabetical order, modifies the original list, no return
- `sorted(list)` will return a new sorted list
- `.insert(index, item)` 
### Tuples
They are *more memory efficient and slightly more efficient* than lists. Tuples are **immutable**. They are great to work with if working with data and won't need to be changed in the code.
The are created with `()` and comma-separated values. Just like lists, they *can hold different type of data*.
They are capable on holding one item, if it is followed by a comma.

#### Tuple Indexing and Slicing
Items can be accessed by their index. While slicing, we also use the same syntax as for lists.

#### Common Built-in Functions
- `len()` counts items, returns length
- `max()` returns tuple's maximum value (all items have to be *the same  type*)
- `min()` returns minimum value -//-
- `.index(item)` returns index of an item
- `.count(item)` returns number of item's occurrences
### Dictionaries
In Python, dictionaries are defined with `{}`, they contain **key-value** pairs, separated by `:`.
They can hold and be a mix of different data types. ==Keys must be immutable data types, such as **strings**, **numbers** or **tuples**.==

#### Accessing and Writing Values
There are no build-in ways to indexing and slicing, or accessing values in the certain order in  the dictionaries. A value can be accessed and updated **thru its key**.
Similarly, a new key-value pair can be added to a dictionary.
```
dictionary[key] = value
```

#### Common Build-in Functions
- `len()` count key-value pairs 
- `original_dictionary.update(new_dict)` takes a new dictionary and adds it to the original one, if the key already exists the value will be **overridden** (updated).
- `.keys()` - returns a list of keys
- `.values()` - returns a list of values
- `.items()` returns key-value pairs as a list of tuples

###  Sets
A build-in data structure in Python. It is an immutable (or **mutable**, different sources say different things), unordered collection of unique elements. Can consist of **immutable** objects, **ints**, **floats**, **strings** and **tuples**. Sets *cannot hold* mutable objects (like lists, other sets or dict).
They are created with `{}`, items are separated by *commas*. Also, a build-in function **set()** can be used with a list of arguments, that creates a set from that list.
**NOTE**: A set is technically a**mutable** data structure, cause the items can be *added* or *removed*, the *individual items cannot be changed*.

#### Accessing and Writing Values
*Sets **do not have** indexes or keys*. We can use `in` to check is the elements is in the set.
```
students = {'Jane', 'Carlos', 'Amy'}

print('Carlos' in students)  # returns True
```


#### Common Built-in Methods
- `.add(element)` - adds an element to the set
- `.update(new_elemets)` - takes an iterable and adds it to the set, modifies the original set. Any duplicates will not be added.
- `.union(new_set)` - takes 2 sets, and returns a *new joined set*.
- `.remove(element_to_remove)` - removes an element from a set.

Sets can be also used with **for** loops.
### Queues and Stacks
They are data structures that *can hold a collection of items*. They are **not build into Python**, but we can create them based on built-in data structures such as lists.

The difference between the two is that **queue** stores items **FIFO**, whereas a **stack** - **LIFO**.
#### Queues
A collection of items that follows ==*FIFO protocol* ==to store and remove data (something like a line in a shop).
We need to use **nodes** to implement the *Queue class*. An example of a queue:
```
class Queue:  
def __init__(self):  
   self.head = None  
   self.tail = None  
   self.size = 0  
    
def enqueue(self, value):  #adds an item to the queue
   if self.has_space():  #  if a queue has space
     item_to_add = Node(value)  # create a new node with the value
     print("Adding " + str(item_to_add.get_value()) + " to the queue!")  
     if self.is_empty():  # if the queue is emtpy
       self.head = item_to_add  # make the new node the head
       self.tail = item_to_add  # make the new node the tail
     else:  # if the queue is not empty
       self.tail.set_next_node(item_to_add)  # link a new node to the queue's tail
       self.tail = item_to_add  # setthe new node to be the queue's tail
     self.size += 1  # increase the size of the queue
   else:  
     print("Sorry, no more room!")  # if the queue is full, print the message
         
def dequeue(self):  # removes an item from the queue  
   if self.get_size() > 0:  # if the queue is not empty    
     item_to_remove = self.head # assing an item to remove to the head  
     print(str(item_to_remove.get_value()) + " is served!")  
     if self.get_size() == 1:  # if the size of the queue is 1, set head and tail to None  
       self.head = None  
       self.tail = None  
     else:  
       self.head = self.head.get_next_node()  # otherwise, set the next node to be the head
     self.size -= 1  # decrease the size of the queue  
     return item_to_remove.get_value()  # return the value of an item we just removed  
   else:  
     print("The queue is totally empty!")
       
  def peek(self):  
   if self.size > 0:  # if the queue is not empty, then return the value of the first item (head)  
     return self.head.get_value()  
   else: # if the queue is empty, print a message
     print("No orders waiting!")  
     
  def get_size(self):  
   return self.size  # returns the size of the queue  
   
def is_empty(self):  
   return self.size == 0  # returns True if the queue is empty

Methods implemented:
- `enqueue()` - adds an item to the queue, if there is space or the queue is empty, if there is no room, prints a message.
- `dequeue()` - removes the first item from the queue or prints a message if the queue is empty.
- `peek()` - returns the front value from the queue, if no values, prints a message.
- `get_size()` - returns the size of the queue.
- `is_empty()` - checks to see if the queue is empty.
```

#### Stacks
Like queues, stacks are collections of data that is added and removed in a certain order. Stacks follow the **LIFO** (think about a pile of plates as an example) protocol.

Stacks are also implemented using **nodes**. It is also possible to *create a stack just using lists* (utilizing `.append()` and `.pop()`).

This code implements a stack, using nodes:
```
from node import Node  
  
class Stack:  
  def __init__(self, limit=1000):  
    self.top_item = None  
    self.size = 0  
    
  def push(self, value):  
    if self.has_space():  
      item = Node(value) # if the stack has space, create a new node with a given value 
      item.set_next_node(self.top_item)  
      self.top_item = item  
      self.size += 1  
    else:  
      print("All out of space!")  
  
  def pop(self):  
    if self.size > 0:  
      item_to_remove = self.top_item  
      self.top_item = item_to_remove.get_next_node()  
      self.size -= 1  
      return item_to_remove.get_value()  
    else:  
      print("This stack is totally empty.")  
    
  def peek(self):  
    if self.size > 0:  
      return self.top_item.get_value()  
    else:  
      print("Nothing to see here!")  
  
    
  def is_empty(self):  
    return self.size == 0
```
Methods implemented:
- `pop()` - adds a value to a stack, or prints a message if the stack in full.
- `pop()` - if the stack is not empty, removes the top value, otherwise, prints a message
- `peek()` - if the stack is not empty, returns the top value in the stack, otherwise prints a message
- `is_empty()` - checks to see if the stack is empty, returns true, or false
# Dynamically accessing variables
You can access variables dynamically with `glocals()` function.
Example:
```
globals()[f'string{n}']
```
This code replaces the end of the variable name with `n`.