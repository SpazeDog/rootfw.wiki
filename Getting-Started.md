[Back to Home](https://github.com/SpazeDog/rootfw/wiki)

______________________________

The first thing to do is to create a new shell connection. There are two ways to do this. 

1. Create a new instance of the `Shell` class. This class will create a connection to a new shell and from here you can execute your shell commands. 
2. You can also use the `RootFW` class which is a static global shared front-end to the `Shell` class. This class makes it easier to share the same connection across multiple classes and threads. 

**Using a new Shell instance**
```java
// Create a new Shell connection
Shell console = new Shell(true); // The argument defines whether or not to use a root or a user connection

if (console.isConnected()) {
    console.execute("echo 'This is a text' > /data/test.txt");
}
```

**Using the shared connection**
```java
// Connect the shared connection
if (RootFW.connect()) {
    RootFW.execute("echo 'This is a text' > /data/test.txt");
}
```

During the course of this HowTo, we will only be dealing with the `RootFW` class in the examples. Since both classes has the same tools, since the one is just a relay on top of the other, it is easy to adopt everything for the `Shell` class. 

### Connection Listener

It can some times be handy to be alerted whenever the connection to shell changes. Especially when dealing with a global shared instance. In these cases we can add an instance of `RootFW.OnConnectionListener` to the shared connection. This interface is extended from `Shell.OnShellConnectionListener` which is used by the `Shell` class for similar reasons. 

```java
RootFW.addConnectionListener(new OnConnectionListener(){
    @Override
    public void onShellConnect() {
        // A shell connection has just been established
    }

    @Override
    public void onShellDisconnect() {
        // The connection has just been closed or lost
    }
});
```

One thing where the `RootFW` class differs from the `Shell` class is connection locks. Since this class uses a shared connection across classes and threads, it can be difficult to determine exactly when to disconnect. To minimize this problem, the `RootFW` class has a lock mechanism that refuses any disconnects until all locks has been removed. 

```java
class TestClass {
    public void init() {
        if (RootFW.connect()) {
            // Add a lock 
            RootFW.lock();
            
            Boolean result = worker();

            if (result) {
                RootFW.execute("Some command");
            }

            // Remove the lock and disconnect
            RootFW.unlock();
            RootFW.disconnect();
        }
    }

    private Boolean worker() {
        if (RootFW.connect()) {
            RootFW.execute("Some command");

            /* This will not disconnect since init() added a lock.
             * It will however work if another class/method calls it without a lock added.
             */
            RootFW.disconnect();

            return true;
        }

        return false;
    }
}
```

Each call to `RootFW.lock` adds a new lock. You need to call `RootFW.unlock` as many time as you called `RootFW.lock` in order to be allowed to close the connection. This means that locks can be added in deep nested calls, without affecting their outer callers. 

If you are certain that you want to close the connection, but not sure if there are any locks left, you can always call `RootFW.disconnect(Boolean force)` to force a disconnect or call `RootFW.isLocked()` to check the locked state. 

### Shell Result

Whenever you execute a shell command, it can be helpful to get the actual shell output along with the status of the execution. Each shell execution will return an instance of `Shell.Result` which is extended from `containers.Data` _(Read more about this class in the Data Container page)_.

Besides the `Data` tools and the actual shell content, the `Result` class also contains the result code and the `wasSuccessful()` method. Now the `wasSuccessful()` method determines the success based on the result code by comparing it to an array of result numbers (by default only 0 is added). There are many ways to extend this array of successful result numbers, but more about that later. Let's take an example of how to extract and read the last line of a file _(Which the library actually has a separate class for, read the File Util page)_. 

```java
Result result = RootFW.execute("cat '/path/to/file'");

if (result.wasSuccessful()) {
    String line = result.getLine();
}
```

The `Result`, or rather the `Data` class contains a lot of useful tools for sorting and trimming the output and much more. 

### Executing Shell Commands

RootFW has 3 ways of executing shell commands.

1. A normal synchronous execution using the `RootFW.execute` or `Shell.execute` method. 
2. A asynchronous execution using the `RootFW.executeAsync` or `Shell.executeAsync` method. 
3. A shell input streamer using the `ShellStream` class. 

**Synchronous execution**
```java
Result result = RootFW.execute("Some command");
```
This is just like in all of the above examples where a call is made and then it waits for a result. 

**Asynchronous execution**
```java
RootFW.executeAsync("Some command", new OnShellResultListener(){
    @Override
    public void onShellResult(Result result) {

    }
});
```
This one makes an asynchronous execution and uses a callback to catch the result. 

Just note that even though the call is made asynchronous, the shell is still going to be busy until the execution is done. 

**Shell input streamer**
```java
// Create a new stream
ShellStream stream = new ShellStream(true, new OnStreamListener() {
    @Override
    public void onStreamStart() {
        // A new command has started
    }

    @Override
    public void onStreamInput(String outputLine) {
        // A new output line has been retrieved from the shell
    }

    @Override
    public void onStreamStop(Integer resultCode) {
        // The command is done
    }

    @Override
    public void onStreamDied() {
        // The connection has died or been closed
    }
});

// Start a consistent event
stream.execute("cat /dev/intput/event0");
```
This instance will keep monitoring the output from the command _(Since /dev/intput/event0 will never end)_ and parse each new line to the callback. Each ShellStream instance uses their own connection, so this will not affect any other shells from being used. 

The difference between this and the asynchronous execution, is that this one does not wait for the command to end. The asynchronous execution might be executed asynchronous, but it's callback is not called until it receives a result code, which is not parsed until the current command has ended. The streamer on the other hand parses each new line that it receives and then waits for the next.