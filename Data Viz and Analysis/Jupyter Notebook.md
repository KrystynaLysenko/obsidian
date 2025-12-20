Commands and shortcuts:
- `ctrl + Enter` - run code in a cell, also enters *command mode*
	- When in command mode, can *switch cells with arrows*, click `Enter` to choose a cell, or  `Esc` to exit the edit mode.
- `D, D` - will remove the cell in command mode
- `Z` - cancels our previous action if in command mode
- `X` - cuts a cell out
- `M` - makes a code cell into a mark down cell
- `Shift + Tab` keys show arguments (in case we forgot them)
- If you want to select more than one row, multicursor functionality can be accessed with `alt + mouse click`.
##### Basic Commands
- Basic navigation: **Enter**, **Shift**-**Enter**, **Up**/**k**, **Down**/**j**.
- Saving the notebook: **s**.
- Change Cell types: **m** to change the current cell to Markdown, **y** to change it back to code.
- Cell creation: **a** to insert a new cell above the current cell, **b** to insert a new cell below.
- Cell editing: **x**, **c**, **v**, **d**, **z**
- Delete Current Cell: **d** + **d** (press the key twice).
- Kernel operations: **i**, **0** (press twice).
- Split the current cell into two: **Ctrl** + **Shift** + **-**.
- Find and replace on your code: **Esc** + **f**
- Toggle cell output: **Esc** + **O**

Notebooks will only *display the result of the last line* in a cell:
![[Pasted image 20240731210917.png]]

Declared variables are *accessible everywhere in the notebook* (but the order matters):
![[Pasted image 20240731210758.png]]

When we close a notebook, it still runs on the server, so we have to make sure to shut is don't if we no longer need them:
![[Pasted image 20240731210727.png]]

**Edit Mode**
![[Pasted image 20240731211141.png]]

**Command Mode**
![[Pasted image 20240731211215.png]]

