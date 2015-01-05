[Back to Home](https://github.com/SpazeDog/rootfw/wiki)

______________________________

This class is used to handle individual processes. It can perform tasks such as get the pid based on the process name, get the name based on the pid, terminate the process and more. 

```java
Process process = RootFW.getProcess(1928);

if (process.getName().equels("some name")) {
    process.kill();
}
```

The instance of the `Process` class determines how actions are performed. The above example will only terminate that specific pid. Processes might however contain multiple pids, and we would have to kill the process name in order to terminate all it's processes. 

```java
Process process = RootFW.getProcess("some name");
process.kill();
```