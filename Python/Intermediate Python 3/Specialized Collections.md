## Sets
Sets are a *mutable*, *unordered* collection of *unique* elements that are enclosed in `{}`.

>[!Note]
>**Frozenset** is a type of set, that  is *immutable*. You can *create* frozenset, only by using its constructor `frozenset()`.

Sets can contain *various data types* as long as they are *unique*.
#### Creating of a *set*
Sets can be created:
- *empty* set, by assigning variable name to `set()` (using `{}` creates an empty dictionary).
- list comprehension
- *set comprehension*
- putting values into `{}`

>[!Note]
>*Non-unique* items will be *excluded*!

#### Adding to a set
Ways to add to a set:
- `.add()` method: adds single element.
- `.update()` method: can add multiple elements.

>[!Note]
>Duplicates will NOT be added!

#### Removing from a set
Ways to remove from a set:
- `.remove()` method: searches and removes an element from a set, if not found `KeyError` is thrown.
- `.discard()` method: similar to `.remove()`, but *does not throw* an exception.

#### Finding elements in a set
In Python, `set` and `frozenset` items cannot be accessed by a spec. index.  However, like most *containers* we can use `in` keyword to to test if the element is in set.

## Set Operations
![[Set Operations.svg]]

#### Set Union
One of the most common operations performed on `sets` and `frozensets` is `merge`. To do that, we can return the *union* of those 2 sets with using `.union()` method or `|` operator.
Doing so will return a *new* set (or frozenset) containing all the items from both sets *without duplicates*. We can perform this operation of *2 or more sets*.

>![NOTE]
> The **type** of created set depends on the element *on the left*.

#### Set Intersection
Returns the set of elements that 2 sets *both* have. Can be done using `.intersection()` method or `&` operator.

#### Set Difference
Returns set of elements that are unique to the set *on the left*.  Can be done with `.difference()` method or `-` operator.

#### Symmetric Difference
Returns elements that are unique to *both* sets, common elements are *excluded*. Can be done with `.symmetric_difference()` method or `^` operator.

## Collections
Has to be imported in order to be used.
```
import collections
```
Here are some of the containers  that we can use with `collections`:

*Advanced Containers module*
- [`deque`](https://www.codecademy.com/resources/docs/python/deque)
- [`namedtuple`](https://www.codecademy.com/resources/docs/python/collections-module/namedtuple)
- `Counter`
- [`defaultdict`](https://www.codecademy.com/resources/docs/python/collections-module/defaultdict)
- `OrderedDict`
- `ChainMap`

*Container Wrappers*
- `UserDict`
- `UserList`
- `UserString`
#### Deque
`deque` is ordered data structure where we can access elements both at the head and at the tail.

Methods:
- `append()` appends to the tail of the deque
- `appendleft()` appends to the head of the deque
- `pop()` removes and returns item from the tail of the deque
- `popleft()` removes and returns item from the head of the list.

#### Named Tupples
Just like `tuple`, they keep ordered immutable data. Great for storing data that doesn't have to be changed in the future.
In `namedtuple` every element becomes *self-documented*.
```
from collections import namedtuple    
ActorData = namedtuple('ActorData', ['name', 'birth_year', 'movie', 'movie_release_date'])
```
In this example, `ActorData` is a *typename*. It is like creating a *label* for the type of data inside the tuple.

We can then define an instance of our `ActorData`:
```
actor_data = ActorData('Leonardo DiCaprio', 1974, 'Titanic', 1997)
```
This then allows us to access the mapped property value to its associated name from before using the `.` notation:
```
print(actor_data.name)
```

>![Note]
> 1. We have to use *CapWord* convention when defining `namedtuples` (because they are a subclass).
> 2. The `field_names` argument can alternatively be a single string with each fieldname separated by whitespace and/or commas, for example, `'x y'` or `'x, y'`.
> 3. `dict` vs `namedtuple`:
> 	1. They are immutable and maintain their order, while a dictionary does not.
> 	2. They are more lightweight than `dict` and take no more memory than a regular tuple.
> 	3. We can convert `namedtuple` to `dict`.

```
from collections import namedtuple

  

ClothingItem = namedtuple('ClothingItem', ['type', 'color', 'size', 'price'])

  

new_coat = ClothingItem('coat', 'black', 'small', 14.99)

  

coat_cost = new_coat.price
```


#### DefaultDict
Has a *default value* for missing keys.
Example of setting a default value for non-existing key with `lambda` expression:
```
from collections import defaultdict  
  
validate_prices = defaultdict(lambda: 'No Price Assigned')
```
Then we work with `defaultdict` just like with regular dictionary.

#### OrderedDict
Order of data is preserved when using `OrderedDict`; they can be converted to `list` to make items accessible by indexes:
```
orders_list = list(orders.items())  
third_order = orders_list[2]
```
We also can use its methods to *move data around* (move data to the front or to the back, or pop it from the front or from the back):

> [!NOTE]
> Boolean arguments are *optional*. If there are not provided, `last` default to `True` for both methods.

1. **`move_to_end(key, last=True)`**: This method moves an existing key to either the end (right side) or the beginning (left side) of the `OrderedDict`. The `last` parameter is a boolean argument where:
    - If `last=True` (the default), the key is moved to the end.
    - If `last=False`, the key is moved to the beginning.
     
2. **`popitem(last=True)`**: This method removes and returns a `(key, value)` pair from the `OrderedDict`. The `last` parameter determines from which end of the dictionary the pair is popped:
    - If `last=True` (the default), the last (rightmost) key-value pair is popped.
    - If `last=False`, the first (leftmost) key-value pair is popped.

#### ChainMap
A `ChainMap` container allows us to store many mappings in an ordered group, but lookups (accessing the value using a key) are repeated for every mapping inside of the `ChainMap` until something is found or the end is reached. If we try to modify the data in any way, then only the first mapping in the `ChainMap` will receive the changes.
When accessing data, one way to think of the `ChainMap` is that it treats all of the stored dictionaries as one large dictionary, where if there are repeated keys, then the first found result is returned.
You can add new elements to the front of the map with `.new_child()` metod.

#### Counter
The `Counter` container instantly counts elements for any hashable object. It stores the data as a dictionary where the keys are the elements and the values are the number of occurrences. Here is what the same problem looks like, but with the `Counter` container:

```
from collections import Counter  
  
counted_items = Counter(clothes_list)  
print(counted_items)
```
#### Container Wrappers
In Python, wrappers are *modifications* to *functions* or *classes* which change the behavior in some way. They are called wrappers because they “wrap” around the existing code to modify it. This is most commonly used with *function wrapping*, but we can also wrap classes (a wrapper class *stores an object of the class* we are wrapping around).
Example:
```
class CustomerWrap(Customer):  
  
  def __init__(self, name, age, address, phone_number):  
    self.customer = Customer(name, age, address, phone_number)  
  
  def display_customer_info(self):  
    print('Name: ' + self.customer.name)  
    print('Age: ' + str(self.customer.age))  
    print('Address: ' + self.customer.address)  
    print('Phone Number: ' + self.customer.phone_number)
```
Wrapper classes allow us to create different variations of classes with different purposes while avoiding duplicate code.

The three wrapper containers we will be looking at are:
- `UserDict`
- `UserList`
- `UserString`

##### UserDict
This container allows us to create our own version of a `dict`. Contains all the functionality of a normal `dict`, except we can access the dictionary data though the `data` property.
##### UserList
Allows us to create our own `list`. Same as `list`, except `data` property.

##### UserString
This contains all of the functionality of a regular string, but it includes the string’s data inside of a property called `data`.
