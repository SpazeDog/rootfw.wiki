[Back to Home](https://github.com/SpazeDog/rootfw/wiki)

______________________________

The `Device` class is used to get information about or control the device processes, like list all running processes or shut them all down and reboot/halt the device. The class also contains the sub-class [Process](https://github.com/SpazeDog/rootfw/wiki/Process-Utils) which is used to handle individual processes. 

### Process Listing

You can get a list of all currently running processes and information like their pid, name and such, by using the `Device.getProcessList` method.

```java
Device device = RootFW.getDevice();
ProcessInfo[] processes = device.getProcessList();
``` 

### Power Management 

1. `Device.shotdown` halts the device. 
2. `Device.reboot` reboot the device normally.
3. `Device.rebootSoft` produces a soft reboot of the device.
4. `Device.rebootRecovery` reboots the device into the recovery.  

Many devs uses `toolbox reboot` as the main and only power manager, but the problem is that a lot of toolbox versions does not support the `reboot` command. RootFW also makes use of this command, but it also has fail-safes in cases where toolbox support is missing. 

```java
Device device = RootFW.getDevice();
device.reboot();
```