# `iter()` & `__iter__()`
The `iter()` function is user to convert iterable into an **iterator object**. An iterator object is a special object that represents a stream of data that we can operate on. It also operated under the hood, when we use loops.
For example:
```
dog_food_iterator = iter(dog_foods)
```
will create `<dict_keyiterator object at 0x....>`.

To go behind the scenes even further, `iter(dog_foods)` is actually calling a method defined within the iterable called `__iter__()`. ==All iterables have this `__iter__()` method defined==.`iter()` and `__inter__()` can be used interchangeably. For example:
```
sku_iterator_object_one = sku_list.__iter__()

print(sku_iterator_object_one)  

sku_iterator_object_two = iter(sku_list)

print(sku_iterator_object_two)
```
will work the same.

# `next()` & `__next__()`
Both functions work the same, and return a next value in the iterator object. When `next()` method reaches the end of our list, `StopIteration` exception is raised on the last `__next__()` call.


# Custom Iterators
The implementation of `__iter__()` and `__next__()` methods is known as ***the iterator protocol***. 
By default, ==custom classes are not iterable==. If we want to *write our own custom iterator class*, we must implement the **iterator protocol**, which means that we have to define *at least* these 2 methods:
- The `__iter__()` method must always return the iterator object itself. Typically, this is accomplished by returning `self`. It can also include some class member initializing.
- The `__next__()` method must either return the next value available or raise the `StopIteration` exception. It can also include any number of operations.
Example of a customer iterator class:
```
class CustomerCounter:

	# Write your code below:
	
	def __iter__(self):
	
		self.count = 0
		
		return self
	
	  
	
	def __next__(self):
	
		self.count += 1
		
		if self.count > 100:
		
			raise StopIteration
		
		return self.count
	
	  
	
	customer_counter = CustomerCounter()
	
	for customer in customer_counter:
	
		print(customer)
```


# Python’s Itertools: Built-in Iterators
Python offers a convenient, built-in module named _itertools_ that provides the ability to create complex iterator manipulations.
There are **3** categories of itertool iterators:
- **Infinite**: Infinite [iterators](https://www.codecademy.com/resources/docs/python/iterators) will repeat an infinite number of times. They will not raise a `StopIteration` exception and will require some type of stop condition to exit from.
	- Are useful when we have *unbounded streams of data to process*.
	- A useful itertool that is an infinite iterator is the `count()` itertool. This infinite iterator will count from a first value until we provide some type of stop condition.
	
- **Input-Dependent**: Input-dependent iterators are terminated by the input iterable(s) sequence length. This means that the smallest length iterable parameter of an input-dependent iterator will terminate the iterator.
	- They are great for working with and modifying existing [iterators](https://www.codecademy.com/resources/docs/python/iterators).
	- A useful itertool that is an input-dependent iterator is the `chain()` itertool.  The *input value* of `chain()` is one or more iterables of the same or varying iterable types. For example, we could use the `chain()` itertool  ==to combine a list and a set into one iterator==:
```
import itertools  
  
odd = [5, 7, 9]  
even = {6, 8, 10}  
  
all_numbers = itertools.chain(odd, even)  
  
for number in all_numbers:  
  print(number)
```

- **Combinatoric**: Combinatoric iterators are iterators that are combinational, where mathematical [functions](https://www.codecademy.com/resources/docs/python/functions) are performed on the input iterable(s).
	- A useful itertool that is a combinatoric iterator is the `combinations()` itertool. This itertool will produce an iterator of tuples that contain combinations of all elements in the input.
	- The `combinations()` itertool takes in two inputs, the first is an iterable, and the second is a value `r` that represents the length of each combination tuple.
	- The return type of `combinations()` is an iterator that can be used in a `for` loop or can be converted into an iterable type using `list()` or a `set()`.
```
import itertools  
even = [2, 4, 6]  
even_combinations = list(itertools.combinations(even, 2))  
print(even_combinations)

#Output:
#[(2, 4), (2, 6), (4, 6)]
```

>[!NOTE]
>We can use the itertools module by simply supplying an import statement at the top of the module like this:
> `import itertools`

![[Built-in-Iterators.svg]]