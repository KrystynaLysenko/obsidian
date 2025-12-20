  **Objectives**
- Documentation
- File archiving and compression
- Networking
## Documentation
We can access *documentation* in the terminal itself using these files and commands:
- The `/usr/share/doc/` directory
- The `man` command
- The `info` command
### /usr/share/doc/
Contains *README* files for **packages**, simple text files that describe a program, for many packages in the Linux distribution.
### `man` command
Is used to access *manual* pages. For example, `man cat` will display the manual page for the command `cat`.
### The `info` command
Gives detailed, full documentation, that is more recent than `man`. For example, running `info cat` in the terminal will provide detailed information about the command `cat`.
## File archiving and compression
### Compression Utilities
3 popular compression commands are:
- `gzip` - retains *ownership modes*, *access*, *timestamps*. `.gz` extension, can compress all the files in a directory by using `-r` option, and providing *path* to the directory.
- `bzip2` - compressed files will have `.bz2` extension (better compression, but slower speeds compared to `gzip).
- `xz` - compressed files will have `.xz` extension.
**Syntax for file compression** with these utilities looks like this:
```
<compression_utility> [options] <file_name>
```
*Multiple files* can be passed *separated by a whitespace*, or *wildcards* can be used. For example a command `xz *.txt` will compress *all the text files*.
Adding `-k` as an option will *retain the original file*.
Files can be **decompressed** by using `-d` option.
To get more info, use `--help` for each command.
### Archive Utilities
They allow to consolidate multiple files and folders into one reduced size file.
2 popular archive commands are:
- `zip` - creates `.zip` file, directories can be archived with `-r` command, to extract files/directories, we have to use `unzip` command.
		`zip <archive_name>.zip <file1> <file2>`	
 - `tar` - (*tape archive* or *tarball*) - is recommended to use while distributing among *Linux* systems,  archives files with *Unix attributes* stored, creates uncompressed `.tar` archive, retains file *permissions*, and other *metadata*. To archive the file use `-cf` option:
		`tar -cf <archive_name>.tar <files or directories>`
		To extract files, use `-xf` option:
		`tar -xf <archive_name>.tar`
#### Compressing `.tar` files
What makes `tar` powerful, is that we can combine it with other **compression utilities**. `tar -cf` is related to *archiving functionalities*, but we can also call `tar` with other options, that will allow us to compress:
- `-z` - compresses the archive using `gzip`, creates a file with `.gz` extension.
- `-j` - compresses using `bzip2`, extension - `.tar.bz2`.
- `-J` - compresses using `xz`, extension - `.tar.xz`.
#### Decompressing and Extracting `.tar` Files
We have to change `-c` to `-x` option.

### Network Utilities

#### Interaction with the Files Hosted Online
Commands that allow access to files on the Internet thru CL:
- **curl**: Versatile command-line tool for transferring data with URLs, supports a wide range of protocols (HTTP, HTTPS, FTP, etc.), allows for more advanced operations like posting data to a server, supports resuming interrupted downloads, and can display the content of a URL in the terminal.
- **wget**: Primarily designed for downloading files from the internet, supports recursive downloads to mirror websites, allows downloading of entire directories, supports resuming interrupted downloads, and is known for its robustness in downloading large files.
Either command let's us establish the connection to a server, we can also use them to download a file.
`$ curl <URL in quotes>` - displays content of the URL to the terminal.
`$ curl <URL> --output <desired_filename>` - the option `-O` or `-output` combined with a filename, let's us write the contents of the online file to filename.

#### Checking Network Connectivity
- `ping` - sends packets to the target host and waits for replies, if the target is unreachable, returns failure. Runs **indefinitely** by default. To specify the count of packets, use `ping -c 5 <webaddress>`. `-c` stands for count.
	- `HWaddr`: MAC address of the Ethernet interface
	- `inet`: IPv4 address assigned to the interface
	- `inet6`: IPv6 address assigned to the interface
	- `MTU`: Maximum transmission unit

#### DNS Resolution
With this utility we can find a domain name, or an IP address:
`host <domain or IP>`

#### Network Interface Status
Interface configurator (`ifconfig` command) is one of the network inspection commands. Displays *IP addresses*, *MAC addresses*, and other details.
`iftop` is used to keep an eye on the network, its bandwidth in real time.

