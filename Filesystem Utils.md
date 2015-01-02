[Back to Home](https://github.com/SpazeDog/rootfw/wiki)

______________________________
**This page is not yet finished and the related class has not yet been committed**
______________________________

The `Filesystem` utils class is used to get information about the filesystem on the device, information such as mounted disks and fstab entries _(and the Android .rc config files)_. 

**Mount Information**  
```java
Filesystem fs = RootFW.getFilesystem();
MountStat[] stats = fs.getMountList();
```
The above will provide a list of `MountStat` objects, which contains all `/proc/mounts` information for each mounted file system.

**File System Table**
```java
Filesystem fs = RootFW.getFilesystem();
MountStat[] stats = fs.getFsList();
```
The above will provide a list of `MountStat` objects, which contains disk entries from each fstab and/or init.*.rc file. 