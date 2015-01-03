[Back to Home](https://github.com/SpazeDog/rootfw/wiki)

______________________________
**This page is not yet finished and the related class has not yet been committed**
______________________________

The `Disk` class, which is extended from the [Filesystem](https://github.com/SpazeDog/rootfw/wiki/Filesystem-Utils) class, is used to get information and perform different tasks on a specific disk or partition. 

### Mount Operations

1. `Disk.mount` mount a partition or bind a folder to a location. It can also be used to change options on existing mount points.
2. `Disk.unmount` unmount a disk or bonded folder from a location.
3. `Disk.move` moves a mount point from one location to another. 

```java
Disk disk = RootFW.getDisk("/dev/block/mmcblk0p1");

// Change mount options on existing mounted partition
disk.mount(new String[]{"rw", "relatime"});

// Mount this partition to the location '/folder'
disk.mount("/folder");

// Mount this partition with additional options
disk.mount("/folder", "ext4", new String[]{"rw", "relatime"})
```
Like mentioned above, it is also possible to bind to folders in an easy way. 
```java
Disk disk = RootFW.getDisk("/mountPoint1");

// Bind this mount point to another location
disk.mount("/mountPoint2");
```
Or you can move the mount point from one location to another.
```java
Disk disk = RootFW.getDisk("/mountPoint1");

// Move this mount point
disk.move("/mountPoint2");
```
And if you don't want it, just unmount it.
```java
Disk disk = RootFW.getDisk("/mountPoint1");

// Unmount this location
disk.unmount();
```

### Details

1. `Disk.getMountDetails` get mount information from `/proc/mounts`.
2. `Disk.getDiskDetails` get mount information from the `df` linux command.
3. `Disk.getFsDetails` get mount information from `fstab` or one of the `init.*.rc` files, depending on your device type and Android version. 

```java
// Get the device file mounted at /data
Disk disk = RootFW.getDisk("/data");
disk.getMountDetails().device();

// Get the mount point for a device file
Disk disk = RootFW.getDisk("/dev/block/mmcblk0p1");
disk.getMountDetails().location();

// Get partition size
Disk disk = RootFW.getDisk("/data");
disk.getDiskDetails().size();
```