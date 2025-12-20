Through _redirection_ you can direct the input and output of a command to and from other files and programs, and chain commands together in a **pipeline**.

1. _standard input_, abbreviated as `stdin`, is information inputted into the terminal through the keyboard or input device.

2. _standard output_, abbreviated as `stdout`, is the information outputted after a process is run.

3. _standard error_, abbreviated as `stderr`, is an error message outputted by a failed process

**echo** takes `stdin` and transforms it to `stdout`

Redirection reroutes standard input, standard output, and standard error to or from a different location.

- **>** - redirects and replaces `stdout` to a file
- **>>** -  redirects and appends `stdout` to a file
- **<** - takes an input from file instead of keyboard
- **|** - a "pipe", takes `stdout` from the command on the left and *pipes* it as a standard input to the command on the right (*it is like connecting two commands together, it allows to use the output of one command as an input for another command*)

A number of other commands are powerful when combined with redirection commands:

- `sort`: sorts lines of text alphabetically.
- `uniq`: filters duplicate, adjacent lines of text.
- `grep`: searches for a text pattern and outputs it.
- `sed` : searches for a text pattern, modifies it, and outputs it