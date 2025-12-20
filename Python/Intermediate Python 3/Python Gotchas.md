1. **Mutable default arguments**:

	If we use **mutable** objects as default arguments, they are evaluated only once when the function is defined. This means that changing this argument will modify an existing value. We can confirm this by checking their memory address with `id(argument)`.

	When we use an **immutable** value as an argument, changing it will create a new value in memory. For example, it is better to use a tuple, instead of a list, because the tuple cannot be modified.
	
	***The None Workaround***
	If we suspect, we would want to use a mutable value as an argument, we can use None as a default argument.
	We can write an **if** clause, to check whether the argument was provided. If not, we will create a new value, while creating an object.

2. **Variable scope in comprehensions and lambdas**: 
	Variables defined in list comprehensions or lambda functions have a different scope than variables defined in regular functions, which can lead to unexpected behavior if not understood properly.
    
3. **Integer division**:
	In Python 2, dividing two integers would result in integer division by default, potentially leading to unexpected results. This behavior has changed in Python 3, *where dividing integers results in float division by default*.
    
4. **Unintended shallow copies**:
	Assigning one list to another variable does not create a copy of the list; instead, it creates a reference to the same list. Modifying one list will affect the other.
    
5. **Identity versus equality**:
	In Python, the `is` operator checks for identity (whether two objects are the same object in memory), while the `==` operator checks for equality (whether two objects have the same value)
