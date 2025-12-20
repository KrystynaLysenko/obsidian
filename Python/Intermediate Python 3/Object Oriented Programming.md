## Overriding Methods
We can **override** parent class methods in order to change their behavior for a child class. It has the same name, but different behavior.
## `super()`
`super()` gives us the ability to access methods of the parent class.
```
class Animal:  
  def __init__(self, name, sound="Grrrr"):  
    self.name = name  
    self.sound = sound  
  
  def make_noise(self):  
    print("{} says, {}".format(self.name, self.sound))  
  
class Cat(Animal):  
  def __init__(self, name):  
    super().__init__(name, "Meow!")  
  
pet_cat = Cat("Rachel")  
pet_cat.make_noise() # Rachel says, Meow!
```

## Multiple Inheritance
Python allows a subclass to inherit from more *than one* superclass. 
One form of multiple [inheritance](https://www.codecademy.com/resources/docs/python/inheritance) is when there are multiple levels of inheritance. This means a class inherits members from its superclass and its super-superclass.
Another form of multiple inheritance involves a subclass that inherits directly from two (*or more*) [classes](https://www.codecademy.com/resources/docs/python/classes) and can use the attributes and methods of both.

## Polymorphism
In computer programming, _polymorphism_ is the ability to apply an identical operation onto different types of objects.The identical method name with different behaviors is a form of polymorphism.

### Dunder Methods ( **Double UNDER**scores)
When working with different object types like, `int`, `str` or `list`, the `+` operator performs different [functions](https://www.codecademy.com/resources/docs/python/functions). This is known as _operator overloading_ and is another form of polymorphism.
To implement this behavior, we first need to learn about *dunder methods*. Every defined class in Python has access to a group of these *special* methods. Examples are: `__init__()` and  `__repr__()` (similar to `toString()` in Java, invoked by calling `print()` on a class instance).

## Abstraction
Abstraction in Python is similar to interfaces in Java. It provides a way to define methods that must be implemented by derived classes. It is done by using **abstract base classes (ABCs)** from `abc` module.
```
from abc import ABC, abstractmethod  
  
class Animal(ABC):  
  def __init__(self, name):  
    self.name = name  
  
  @abstractmethod  
  def make_noise(self):  
    pass
```
Abstract class cannot be instantiated (will cause a `TypeError`).

## Encapsulation
_Encapsulation_ is the process of making methods and data hidden inside the object they relate to. Languages accomplish this with what are called access modifiers like:

- Public
- Protected
- Private

==Python doesn’t have any inbuilt mechanism to prevent access from any member (i.e. all members are public in Python).== However, there is a common convention amongst developers to use a single underscore `self._x`  **to indicate that a member is protected**. Accessing a protected member outside of the module will not cause an error, it is added by developers to inform other developers that they should be careful when accessing this member in such a manner.

==name starts with `_` = protected member==

Similarly, we can declare a member as **private with two leading underscores** `self.__x`. This is more than just a convention in Python because of a mechanism called _name mangling_.

==name starts with  `__` = private member

Note that this is **different from the [dunder methods](https://www.codecademy.com/resources/docs/python/dunder-methods)** we discussed earlier. A dunder method has two leading and two trailing underscores and is treated differently than a private member. One important difference is that dunder method names are not mangled.

`dir()` is a built-in Python function that returns a list of all class members, including dunder methods.

## Getters, Setters and Deleters
Getters, setters and deletes provide one of the ways to implement encapsulation in Python.
```
class Animal:  
  def __init__(self, name):  
    self._name = name  
    self._age = None  
  
  def get_age(self):  
    return self._age  
  
  def set_age(self, new_age):  
    if isinstance(new_age, int):  
      self._age = new_age  
    else:  
      raise TypeError  
  
  def delete_age(self):  
    print("_age Deleted")  
    del self._age
```