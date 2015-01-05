[Back to Home](https://github.com/SpazeDog/rootfw/wiki)

______________________________

This class does not do all that much. You can use it to get information about the memory of the device, information such as usage, total and more for both normal memory and active swap devices. But the real power of this class lies in the extended versions [Swap](https://github.com/SpazeDog/rootfw/wiki/Swap-Utils) and [CompCache](https://github.com/SpazeDog/rootfw/wiki/CompCache-Utils).

### Get Memory Information
```java
Memory memory = RootFW.getMemory();
MemStat stat = memory.getUsage();

stat.total() // Total amount of memory in bytes, including SWAP space
stat.free() // Free amount of memory in bytes, including SWAP space and cached memory
stat.cached() // Amount of cached memory including SWAP space
stat.usage() // Amount of used memory including SWAP (Cached memory not included)
stat.percentage() // Memory usage in percentage, including SWAP space (Cached memory not included)

stat.memTotal() // Total amount of memory in bytes
stat.memFree() // Free amount of memory in bytes, including cached memory
stat.memCached() // Amount of cached memory
stat.memUsage() // Amount of used memory (Cached memory not included)
stat.memPercentage() // Memory usage in percentage (Cached memory not included)

stat.swapTotal() // Total amount of SWAP space in bytes
stat.swapFree() // Free amount of SWAP space in bytes, including cached memory
stat.swapCached() // Amount of cached SWAP space
stat.swapUsage() // Amount of used SWAP space (Cached memory not included)
stat.swapPercentage() // SWAP space usage in percentage (Cached memory not included)
```

### SWAP List

You can also get a list of active swap devices along with a few information about them.

```java
Memory memory = RootFW.getMemory();
SwapStat stat = memory.getSwapList();

stat.device() // Path to the SWAP device
stat.size() // SWAP size in bytes
stat.usage() // SWAP usage in bytes
```