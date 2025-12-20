
- **ls** - list files in a current directory
	- **ls -l** - will list the files in a **long** format
		**drwxr-xr-x 5  cc  eng  4096 Jun 24 16:51  action  
		drwxr-xr-x 4  cc  eng  4096 Jun 24 16:51  comedy**
		1. drwxr-xr-x - permissions to read and write and execute the file
		2.  5 - links
		3.  cc - username of the file owner
		4. eng - group that owns the file
		5. 4096 - size in bytes
		6.  date and time it was last modified
		7.  name of the file directory
	- **ls -a** - will list all of the files, even hidden ones (that start with a dot) that **ls** ignores
	- **-a** and **-l** are called **options**. There is also an option that displays the files ordered by time and date - **-t**. 
	- Options can also be combined, for example **ls -alt**. `ls -alt` lists all contents, including hidden files and directories, in long format, ordered by the date and time they were last modified.
	- **ls -d \*/** - list only directories
- `date` - shows current date and time
- `cal` - shows calendar in the terminal (did not work for me, had to install)
- **pwd** - print working directory
- **rm filename**- remove file
- **rm** - removes files and directories
	- The `-r`  (stands for recursive) option is used to delete a directory and all of its child directories.
	- Be careful when you use `rm`! It deletes files and directories permanently. There isn’t an undelete command, so once you delete a file or directory with `rm`, it’s gone
- **rm -r dirname**- remove directory
- **rm -rf dirname** - force remove directory without confirmation
- **cd dirname** - change directory
	- `.. `- argument that means "the directory above the current directory"
	- `../..` can be read: the directory above and the directory above that
	-  **/**  -  root
- **mkdir dirname** - creates a new directory (folder)
- **touch filename.txt** - create an empty file
- **clear** - clears the terminal
- **cat filename.txt** - prints file contents to the terminal
- **cp filename** - copies files or directories
	- **cp source.txt destination.txt** - is used to copy the contents of a source file into the destination file
	- **cp terminator.txt terminator.bak** - makes backup of a terminator file in the same directory
		- NOTE: The “**.bak**“ file extension is commonly used to notate a file as a backup of a file with the same name.
	- To copy multiple files into a directory, use `cp` with a list of source files as the first arguments, and the destination directory as the last argument
		- **cp file1.txt file2.txt my_directory/**
- **mv** - moves files, similar to **cp**
	- To move multiple files into a directory, use `mv` with a list of source files as the first arguments, and the destination directory as the last argument.
	- can also be used to rename a file
		- **mv file_original.txt file_renamed.txt** 
			- By moving **file_original.txt** to **file_renamed.txt**, we rename the file as **file_renamed.txt** within the working directory.
- **echo** - prints a specific string to the terminal
- `echo "Your text here" > filename.txt` - we can also write to a file with **echo**
- `cat > filename.txt` and **cat**
- **sort** - takes `stdin` and orders it alphabetically for the `stdout`, it doesn't change the file itself
-  **uniq** - filters out **adjacent,** duplicate lines in a file, but only if the duplicate directly follows the previous instance, to sort out all the duplicates we can call a **sort** command first and pass the output of **sort** as an input for **uniq**, also **prints** the output to the terminal
- **grep** *pattern filename* - `global regular expression print` - searches files for line that match a pattern and then returns the result
	- **grep -i** - makes the command case insensitive
	- **grep -R** searches all the files in a directory and returns the name of a file and the lines containing the pattern (-R stands for recursive)
	- **grep -Rl** - searches all the files for the pattern and return only the filenames
- **sed** - `stream editor` - "find and replace" command, at the end prints the results to the terminal
	
	`sed 's/snow/rain/' forests.txt`
	
	Let’s look at the expression '`s/snow/rain/`':

	1. `s` stands for “substitution.” It is always used when using `sed` for substitution.
	2. `snow` the search string, or the text to find.
	3. `rain` the replacement string, or the text to add in place.
	
	The `-i` option edits files in place.
	
	*The command will only support the first instance of `snow`.*
	To replace the all instances of `snow`, use `g` expression  in '`s/snow/rain/g`' (stands for *global*).

	`sed` will only rewrite the command line, an actual file won't be changed. In order to change the file, we need to used `-i` option.
	
	`sed -i 's/snow/rain/g' forests.txt`

	The above command will rewrite `forests.txt` and replace all instances (since we’re also using `g`) of “`snow`” with “`rain`”.
- **rmdir dirname** - only removes directory if it is empty
- **history** - provides a list of commands used in the current session
- **journalctl | grep -i "suspend\|resume"** logs when the system was suspended and resumed
- **read** - is used to read user input
	- also can be used to *split a string* into an array by using the following syntax
		`read -a splitstring <<< $string`
		and them select a word by specifying its index: `${foo[index]}`
- **head**
- **chmod** *permissions filename* - changes file/dir permission, 
- **chown** *name filename* - changes an owner
- **useradd** *name* - adds a user
- **sudo apt remove** <app-name> - removes the app


## Wildcards - Shell Globbing
- * - selects a group op files
	- *\*.txt* - selects only text files
	- we can use also prefixes, for example **w*.txt** selects all of the files that start with **w** and end with **.txt**
	1. **at\*** - expands to all the filenames that start with 'at'.
	2. **\*at** - expands to all the filenames that end with 'at'.
	3. **\*at\*** - expands to all the filenames that contain 'at'.
- **?** - instructs the shell that there is exactly 1 arbitrary char. For example, **b?at** matches both **boat** and **brat** (useful for **grep** and **find**).
If you don't want the glob to be expanded, enclose it in single quotes. For example, **echo '\*'** prints a star.
