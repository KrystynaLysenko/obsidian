Each time launch the terminal it creates a new session. The session loads settings and preferences, that make up out *command line environment*.
We can create aliases for our commands, also configure the environment to support our own commands and programs.

## .bash_profile
A *bash profile* is a file that is used to store env settings for your terminal. Most computer have in the **~** or *home* directory under the name **.bash_profile**.
We can edit bash profile with **nano** text editor.
When we edit a bash profile we cab add commands that will execute every time the terminal is launched.
To activate the changes made in a current session (without restarting the terminal), we can use a command **source .bash_profile**.

## Aliases
In **.bash_profile** we can also create an alias. For example, **alias pd="pwd"**. The `alias`command allows you to create keyboard shortcuts, or aliases, for commonly used commands. We can add as many aliases as we want.

## Environmental variables
_Environment variables_ are variables that can be used across commands and programs and hold information about the environment.
- `export VARIABLE="Value"` sets and exports an environment variable.
- `USER` is the name of the current user.
- `PS1` is the command prompt.
- `HOME` is the home directory. It is usually not customized.
- `PATH` returns a colon `:` separated list of file paths. It is customized in advanced cases.
- `env` returns a list of [environment variables](https://www.codecademy.com/resources/docs/command-line/environment-variables). You can redirect the output, using `grep` to select the variable you want to see.

### Home Environmental Variable
This variable displays the path to the **home  directory** `~`. You can change this variable, tho in most cases, it is not needed.

### PATH Environmental Variable
`PATH` stores a list of directories separated by a colon.

```
$ echo $PATH/home/ccuser/.gem/ruby/2.0.0/bin:/usr/local/sbin:/usr/local/bin:/usr/bin:/usr/sbin:/sbin:/bin
```

`echo $PATH` lists the following directories, separated by "**:**".

Each directory contains scripts for the command line to execute. The `PATH` variable simply lists which directories contain scripts. Most of the basic commands are **contained** inside of the `/bin/` directory. Running `/bin/ls` has the same effect as running `pwd` command.
In advanced cases, you can customize the `PATH` variable when adding scripts of your own.

### env
Stands for the "*environment*", and returns the list of the *environmental variables* for the current user (including `PATH`, `PWD`, `PS1` and `HOME`).
To select value from a particular variable, we can use `grep` command like this:
```
env | grep PATH
```
*this is the same as outputting `echo $PATH`*

