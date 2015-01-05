[Back to Home](https://github.com/SpazeDog/rootfw/wiki)

______________________________

This is an extension of the [Swap](https://github.com/SpazeDog/rootfw/wiki/Swap-Utils) class. The difference between it and this class, is that this one specifically handles CompCache/ZRam Swap devices. It will automatically locate the CompCache/ZRam device upon creation and also make sure to load the modules if not already done during boot. 

The `setSwapOn()` has been modified to set the disk size ad create a swap partition, the `setSwapOff` has been modified to release the device from RAM. 

```java
// This will load modules if needed and search for the CompCache/ZRam device
CompCache cache = RootFW.getCompCache();

if (cache.hasCompCacheSupport()) {
    /* This will set the disk size to '18%' of the total device RAM ammount, 
     * create a swap partition on the device and enable it with priority '1'
     */
    cache.setSwapOn(1, 18);

    // This will disable the device and release it from RAM
    cache.setSwapOff();
}
```