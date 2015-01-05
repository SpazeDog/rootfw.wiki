[Back to Home](https://github.com/SpazeDog/rootfw/wiki)

______________________________

This is an extension to the [Memory](https://github.com/SpazeDog/rootfw/wiki/Memory-Utils) class that is used to handle swap devices. This class can check the status of a specific device, enable it and disable it. 

```java
Swap swap = RootFW.getSwap("dev/block/mmcblk1p3");

if (swap.hasSwapSupport()) {
    // If the device kernel supports swap, enable it. 
    swap.setSwapOn();
}

if (swap.isActive()) {


} else {

}
```

You can of course also choose the priority of the swap device.

```java
swap.setSwapOn(10);
```

Note that if you want to handle CompCache/ZRam devices, you should instead use the extended [CompCache](https://github.com/SpazeDog/rootfw/wiki/CompCache-Utils) class. 