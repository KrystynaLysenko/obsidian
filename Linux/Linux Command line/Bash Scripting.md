# Creating and Running Scripts
**Bash scripts** are *files we can write to programmatically call Bash commands*.
A bash script should start with a line `#!/bin/bash`. This tells the computer which type of interpreter to use.
	When saving a script file, it is  a common practice to put script into `~/bin/` directory. You must add a directory with script to `PATH`. They also need to have a permission to execute, it can be added with the following command:
	
==`chmod +x script.sh`==

Terminal runs a file every time it is opened to load its configuration. `~/.bashrc` is automatically executed by the Bash shell when a new interactive shell session is started.
To **RUN** a script that is in the current directory, you have to put `./` in front of the name of a script.
*Indentation* is not important, it is only recommended for better readability.

# Variables
Variables are set similarly to other programming languages languages, but there should be **NO spaces** before and after the equal sign.
To **access** the variables, the name of the variable should be *prepended* with `$`, for example:
`echo $greeting`

# Conditionals
Use `if` to start a conditional, followed by a condition inside of `[ ]`. There SHOULD be **space** between a bracket and the conditional statement. `then` starts the code that will run will run if the condition **is met**. `else` begins the code, that will run if the condition **is not met**. Lastly, the condition is closed with the backwards `if`, `fi`.
Bash scripts use a specific list operators for comparison.
Example:
```
if [ $index -lt 5 ]  
then  
  echo $index  
else  
  echo 5  
fi
```
 While comparing **strings**, *it is best to put variable names into double quotes*, for example: `if [ "$index == "$bar" ]`. This prevents errors, if the variable is null.
## List of comparison operators for conditional statements:
##### Numbers
- `-eq`: Equal to
- `-ne`: Not equal to
- `-gt`: Greater than
- `-ge`: Greater than or equal to
- `-lt`: Less than
- `-le`: Less than or equal to
##### Strings
- `=`: String comparison for equality
- `!=`: String comparison for inequality
- `-z`: Checks if a string is empty, is null
- `-n`: Checks if a string is not empty
- `=~`: Regular expression match


# Loops
There **3 ways** to loop withing a bash script:
- `for`
- `while`
- `until`
Loops are **opened** with `do` and **closed** with `done`.
### `for` loop
Is used to iterate thru *a list*, and *execute* an action at each step.
Example:
```
for word in $paragraph  
do  
  echo $word  
done
```
`word` is being defined at the top, so there is no `$` prepended to it. We use `$` only when accessing a value of a variable.

### `until` and `while`
Are very similar. `while` keeps looping *while* provided condition is true, `until` loops loop *until* the condition is true. Conditions are established the same as for `if` statements, between `[ ]`. Example:
```
while [ $index -lt 5 ]  
do  
  echo $index  
  index=$((index + 1))  
done
```
`$((...))` is syntax for *arithmetic* in bash scripting.

# Inputs
We can use `read` command to read user input. Another way is to input *arguments* while we run a script, they are entered after a script name, and are separated by spaces.
```
saycolors red green blue
```
These are accessed by `$1`, `$2` and so on.

If we need to accept indefinite number of arguments, we can *iterate* over them using `"$@"` syntax.  For example:
```
for color in "$@":
	--snapped--
```

Lastly, we can access *external files*. We can assign a set of files to a *variable name* using standard bash pattern matching using *regular expressions*, for example `*`.
You can then iterate through each file and do something. Here, lets just print the full path and filename:
```
for file in $filesdo  echo $filedone
```
# Aliases
We can created *aliases* for our scripts within `~/.bashrc` or `.bash_profile`.
Example:
`alias sayhello='./script.sh'`
We can also add *standard input arguments for our aliases*, like so:
`alias sayhello='./script.sh 5'`

