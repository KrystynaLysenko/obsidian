## Software Center (`Software Manager` on Mint)
Apps can be installed used both a graphical interface and a command line package manager (**apt**  for Ubuntu and Debian).

Installing apps with help of the  Software Center is pretty straight forward, but it is not allowing to install lower-level packages and system components. 

## APT (`Advanced package tool`) - Debian and Debian-based
To open terminal, use  `Ctrl+Alt+T`.
On the Linux machine, there is an index of all the packages and versions on the Ubuntu servers. It is best practice to update your local list before installing new software. Use the command `sudo apt update`, to pull the latest list of packages onto your machine.
The command to install a software package is `sudo apt install <package name>`. You can use different methods to install applications such as [Snap](https://snapcraft.io/), [Flatpak](https://flatpak.org/), or even installing from source code provided in an archived file.