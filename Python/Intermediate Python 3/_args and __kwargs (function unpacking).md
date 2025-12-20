- `*args`: number of arguments, created an iterable *tuple*.

- `*kwargs`: number of keyword arguments, creates a standard `dict` where the *keywords are **keys***, and *arguments are **values***. We can use `dict` functions on them.
When used with positional arguments, they should come first, followed by `**kwargs`, otherwise we get a `SyntaxError`.
We can use **any words** after asterisks.

Python **allows for all arguments to be used together** in the *following order:*
1. Standard positional arguments
2. `*args`
3. Standard keyword arguments
4. `**kwargs`
Example:
```
def print_animals(animal1, animal2, *args, animal4, **kwargs):  
  print(animal1, animal2)  
  print(args)  
  print(animal4)  
  print(kwargs)
  
print_animals('Snake', 'Fish', 'Guinea Pig', 'Owl', animal4='Cat', animal5='Dog')
```
Result:
![[Pasted image 20240608224855.png]]

We can also use function unpacking, when *calling functions*:
```
my_num_list = [3, 6, 9]  
  
def sum(num1, num2, num3):  
  print(num1 + num2 + num3)  
  
sum(*my_num_list)
```
We can use use them even with **built-in functions**. For example:
```
range_values = range(*start_and_stop)
```
Also, packing *can be combined* with unpacking.