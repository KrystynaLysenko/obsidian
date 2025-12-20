## Bash to Windows Command Prompt Translation Guide

Here’s a quick table of Bash commands and their Windows Command Prompt equivalents if you want to try them out on Windows!

### Navigation

|**Action**|**Mac/Linux Command**|**Windows Command**|
|---|---|---|
|List files/directories|`ls`|`dir`|
|Print working directory|`pwd`|`chdir`|
|Change directory|`cd`|`cd`|
|Create new directory|`mkdir`|`md`|
|Create new file|`touch`|`echo "hello world" > hello.txt`|
|Clear screen|`clear`|`cls`|

### Manipulation

|**Action**|**Mac/Linux Command**|**Windows Command**|
|---|---|---|
|View contents of an individual file|`cat`|`type`|
|Copy file or directory|`cp`|`copy`|
|Move files (without making copy)|`mv`|`ren`|
|Delete files or directories|`rm`|`del`|

### Redirection

|**Action**|**Mac/Linux Command**|**Windows Command**|
|---|---|---|
|Redirect output|`>`|`>`|
|Pipe, or transfer, output|`\|`|`\|`|
|Append output to another file|`>>`|`>>`|
|Search files for a pattern match|`grep`|`find`|

### Environment

In Windows, there are two types of environment variables: System Variables and User Variables. Each variable is in the form of a name and a value.

You can view and edit the variables through a GUI by opening the Start menu and search “Edit environment variables” to open up the following window:

![The image shows the Windows Edit Environment Variables GUI, which allows you to add, edit, and delete environment variables from both User and System variables.](https://static-assets.codecademy.com/Courses/learn-command-line/windows/env-variables.PNG)  
To read the environment variables in the command line, these are the Windows commands compared to the Mac/Linux Bash command.  
  

|**Action**|**Mac/Linux Command**|**Windows Command**|
|---|---|---|
|View all environment variables|`env`|`set`|
|Set an environment variable|`export VAR=value`|`setx variable value` (administrator mode)|
|Print specific variable|`echo $VAR`|`echo %VAR%`|