# RootFW 4

### Table of content

* Basic
    * [Getting Started](https://github.com/SpazeDog/rootfw/wiki/Getting-Started)
    * [ShellStreamer](https://github.com/SpazeDog/rootfw/wiki/ShellStreamer)
    * [Full Docmentation](https://spazedog.github.io/rootfw/RootFW4-Docs/index.html)
* I/O
    * [FileReader](https://github.com/SpazeDog/rootfw/wiki/FileReader)
    * [FileWriter](https://github.com/SpazeDog/rootfw/wiki/FileWriter)
* Containers
    * [Data](https://github.com/SpazeDog/rootfw/wiki/Data-Container)
* Utils
    * [File](https://github.com/SpazeDog/rootfw/wiki/File-Utils)
    * [FileSystem](https://github.com/SpazeDog/rootfw/wiki/Filesystem-Utils)
        * [Disk](https://github.com/SpazeDog/rootfw/wiki/Disk-Utils)
    * [Device](https://github.com/SpazeDog/rootfw/wiki/Device-Utils)
        * [Process](https://github.com/SpazeDog/rootfw/wiki/Process-Utils)
    * [Memory](https://github.com/SpazeDog/rootfw/wiki/Memory-Utils)
        * [Swap](https://github.com/SpazeDog/rootfw/wiki/Swap-Utils)
        * [CompCache](https://github.com/SpazeDog/rootfw/wiki/CompCache-Utils)

### About
> What is RootFW?

RootFW is a large SuperUser library. Android is an OS build on top of the Linux kernel, which means that it is capable of performing tasks as the build-in linux administrator 'root'. However, Android's main environment is running inside a custom Java VM server, which has no 'root' support, as it is using it's own mechanism to maintain privileges. This means that 'root' tasks can only be performed in the Linux shell, by using Gnu/Linux binaries (shell commands) to manipulate files and kernel entries. This is what RootFW can help do in an easy way. 

> How does RootFW differ from other simular libraries? 

Since Android was never meant to act as a normal Linux based operating system, the shell has not been build for anything other than some minor tasks, mostly boot related. In other words, Android has a very little collection of binaries, and the few that it has is even trimmed down to the bare minimum. RootFW, other than providing a shell to work with, also has a large collection of tools that is build to work with this trimmed down environment. About 70% of the library will work with just commands like `ls` and `cat` available, which means that it can easily be used on environments that does not have the additional `busybox` all-in-one binary. Although the library is of course more optimized if this binary is available. 

RootFW has been tested on a lot of different environments and is able to handle almost any kind, no mater how trimmed down it may be. Most other similar libraries does not offer more than the shell itself, leaving all the hard work to each developer using them. 