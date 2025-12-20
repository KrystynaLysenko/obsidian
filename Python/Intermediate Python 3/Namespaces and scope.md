# Names and Namespaces
Python creates namespaces to store hundreds or thousands of *names*. **Names** are *identifiers* of functions and variable we define.
A **namespace** is a collection of names and objects they reference. Python hosts a *dictionary* where the keys are the names, that have been mapped values, that are objects they reference.

## Types of namespaces
![[Pasted image 20240611091819.png]]
1. **Built-in** (total 152)
	- namespaces for *built-in* functions such as `print()` or `str()`
	- they also host a lot of *exceptions*
	- they host `True` and `False`
	- to see them we can type `print(dir(__builtins__))`
2. **Global**
	- exist 1 level below *built-ins*
	- include all ***non-nested** names in a python module* and *names of imported modules* (file)
	- is created when we run out program and *terminates when program is finished running*
	- can be viewed by running a `globals`  (it is a built-in function)
	- depending on where you call it in the script, the output will be different
3. **Local**
	- deepest level of namespaces
	- exist inside of a function *until it terminates*
	- cal be viewed by running `locals()` function (*if ran outside of the function, it returns global namespaces*)
	- they exist inside of the *nested functions* as well
 4. **Enclosing**
	 - exist inside of the enclosing or outer function, *if there is a nested function inside of that function*

# Scope
Similar to *namespaces*, there are **four different levels of scope**. These levels are:
1. Built-in Scope(skipped here)
2. Global Scope
3. Enclosing Scope
4. Local Scope
Each of these scopes has a different level of access to the namespaces our programs generate.
![[Pasted image 20240612120341.png]]
### Local Scope
Each function call creates a new *local* scope. Local score is *deepest level of scope*.

### Enclosing/Non-local scope
Enclosing scope allows *any value defined in an enclosing function to be accessed in nested functions below it.*
- The flow of scope access only flows **upwards**. This means that the deepest level has access to every enclosing namespace above it, but not the other way around.
- *Immutable objects*, such as strings or numbers, can be *accessed* in nested functions, but *cannot be modified*. Python does however provide a way for us to *modify names* in the enclosing scope, by using the `nonlocal` statement.
### Global scope
- highest level of access, can be accessed *anywhere* in a program.
- can be accessed but not modified
- if a variable inside of the function is declared with a `global` keyword, it acts as a *global variable*
- if the variable is already global, and we want to change it in a local context, we have to use `global` keyword
### LEGB rule
![[LEGB-Rule.gif]]