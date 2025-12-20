The `map` function is a built-in function in Python that applies a given function to each item in an iterable (like a list, tuple, or string) and returns a new iterable as a result.

*Syntax*:
```
map(function, iterable, [iterable1, iterable2, ...])
```
- *function* is applied to each item in the iterable
- *iterable* or optionally *multiple iterables*

*Example*:
```

# Converting strings to integers 

str_nums = ['1', '2', '3', '4', '5'] 

int_nums = list(map(int, str_nums)) 

print(int_nums)  # Output: [1, 2, 3, 4, 5] 
```

### Multiple Iterables with map()

`map()` can work with multiple iterables assuming that the function can take multiple inputs:
```
list1 = [1, 2, 3]
list = [10, 20, 30]

result = list(map(lambda x, y: x + y, list1, list2))

print(result) #Output : [11, 22, 33]
```

### When to Use map()

Use `map()` when:

1. We need to apply a function to every item in an iterable.

2. We want to transform data without explicitly writing a for loop.

3. We’re working with large datasets and want to avoid creating intermediate lists.

### Alternatives to `map()`
1. List comprehension
2. Generator expressions
3. `for` loops
