### Objectives
This example shows how to

1. Read a command line string
* Understand how a process communicates through a pipe
* Use the `walk` and `xo` programs
* Ask those program for help

***

### Problem Statement
Imagine the following problem: You need to some set of DLL files on a Windows system. The locations of interest reside in any top level directory on the C: drive matching the string "Prog". Particular examples are:

* Program Files
* Program Files (x86)
* Program Data

The solution is immediately presented:

`walk -d -t 1 C:\ | xo -i Prog | walk -f - | xo \.dll\n` 

***
### Process Pipes
Above are four commands interconnected with vertical pipes. After the command line is inserted into a command interpreter such as BASH or cmd, each command becomes a processes that communicates through an anonymous pipe represented by the vertical pipe character. Processes are born from right to left, so starting from the right-hand-side, the standard output of the processes to the left of the pipe is connected to the standard input to the processes to the right of the pipe. This is done until the left-most process is reached.

Although processes on a command line start from right-to-left, data conveys from left to right across corresponding pipes. The process generating the data is usually on the left of the first pipe, it acts as the data source.

### walk

The `walk -d -t 1 C:\` command is the data source process. Walk traverses a list of files, in this case, the root of the `C:\` drive on the Windows machine. The `-d` flag tells walk to print only directories, while the `-t` flag limits the traversal depth to `1` directory level deep. The result is that walk prints out directories in the root of `C:\` to standard output. The standard output is connected to the first pipe.

### xo

In the `xo -i Prog` command, `xo` is a superset of the UNIX grep or windows findstr programs. It searches for the string `Prog` in the input structure (the `-i` flag makes it do this in a case-insensitive manner). By default, `xo` defines the structure using a regular expression (or regexp) for a line containing one or more characters. This makes `xo` almost identical to line based scanners like grep or findstr. 

When `xo` finds the substring `Prog`, it prints the entire structure (line) to standard output, which is conveyed to the second pipe.

### walk (part 2)

The next command is `walk -f -`, the dash at the end of the command tells walk to treat standard input as a list of directories. This gives walk the ability to ascertain which directories to traverse after the process has already started. Walk reads from standard input line by line, and for each line it reads, it treats that line as a named directory to traverse. 

The result so far is that we enumerated three directories in the root of C:\ that were relevant to our interests and then piped them back to `walk` so it could enumerate the contents of those directories for us.

The reader may question why two walks are necessary instead of just one. The answer is that `xo` and `walk` do separate things. The `walk` program traverses directories, so it shouldn't know how to filter directories or strings by a regular expression, and the `xo` program shouldn't know how to traverse a directory, because all it does is filter strings. The author recommends studying the GNU find program, which bundles the two functionalities using a chaotic set of command line flags. Instead of doing such silly things, we use independent programs with one role that communicate the result of their work.

### xo (part 2)

The last command is `xo dll\n`, which searches for files ending with a dll suffix. As a result, the final output we see on the terminal is the output that makes it out of the final xo process: the list of DLL files inside the three directories. 

***

### Moving forward

At this time, we have defined a command line that composes communicating process. The output is the list of all DLL file names or paths residing in directories named "Proc" in the root of C:

`walk -d -t 1 C:\ | xo -i Prog | walk -f - | xo \.dll\n` 

The next step is to generate a list of all these files along with the corresponding sha1 hash of their contents. This will allows us to store a list of these files on the file system and compare them to another list generated in the future. There are now several forks in the road, we can:

***

* Download sha1sum for Windows  
* Write a batch file or shell script  
* `select the file from the file list`
* `run a sha1sum digest on the file contents` 
* then that past that sha1 digest is pasted alongside the file's name in the file list
* repeat this for every file

***

However, the steps above are slow, daunting, and platform specific. The Torgo way is not.

***

* `walk -d -t 1 C:\ | xo -i Prog | walk -f - | xo \.dll\n | hash sha1 -`

The first four commands are as they were before. The `hash sha1 -` command reads the list of DLLs, opens each one, hashes its contents, and outputs a list of tab separated digests and file names. The final task is comparing the implementation complexity of the two methods, left as a exercise to the reader.

### Help

The documentation for Torgo programs reside in the programs themselves. They can be accessed by asking the programs (`walk`, `xo`, `hash`, ...) for help using the `-h` flag or the `-?` flag. Some Windows users will expect /? to show the help too. Expect the unexpected: slashes are not argument separators, they are path separators along with the backslash character. 


