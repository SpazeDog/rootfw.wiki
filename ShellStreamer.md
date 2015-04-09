[Back to Home](https://github.com/SpazeDog/rootfw/wiki)

______________________________

> This class replaces the old `ShellStream` class

`ShellStreamer` is somewhat an extension to java's `Process` class in that it will provide a direct connection to a shell. The difference between `ShellStreamer` and `Shell` is that `ShellStreamer` allows you to work with the shell asynchronized, both input and output. It does not wait for commands to finish but instead uses a listener to provide any output. This class is useful for concurrent input or output. 

```java
class StreamTest {
    public void start() {
        // Create a new streamer
        ShellStreamer streamer = new ShellStreamer();

        // Add a connection listener
        streamer.addStreamListener(new ConnectionListener(){
            @Override
            public void onShellConnected(ShellStreamer shell) {
                StreamTest.this.stream(shell);
            }

            @Override
            public void onShellDisconnected(ShellStreamer shell) {
                
            }
        });

        // Start the connection as root
        streamer.connect(true);
    }

    public void stream(ShellStreamer shell) {
        /*
         * Start a new stream
         */
        shell.startStream(new StreamListener(){
            @Override
            public void onStreamStart(ShellStreamer shell) {
                // The new stream has been started, execute something
                shell.writeLine("some command");

                // Send a stop signal once the above command is finished
                shell.stopStream();
            }

            @Override
            public void onStreamInput(ShellStreamer shell, String outputLine) {
                // New line has been received from the shell
            }

            @Override
            public void onStreamStop(ShellStreamer shell, int resultCode) {
                shell.disconnect();
            }
        });
    }
}
```

Each new stream that is started will be added to a queue and handled one by one. This also means that there is no way to tell when the stream will be handled or if at all. If one stream decides to kill the connection, the queue will be emptied. It could also be that a current stream never plans on ending at all. However the each instance of `ShellStreamer` will get it's own queue. 

It is also important to note that `ShellStreamer#stopStream()` does not do anything other than printing a specific pattern to the shell. Once `ShellStreamer` sees this pattern in it's input stream, it will stop the current stream and start the next in the queue. However if the current stream has started some sort of daemon or similar, this pattern will never be printed as that daemon continues to use the shell. Let's take an example of this.

```java
@Override
public void onStreamStart(ShellStreamer shell) {
    // Here we add two lines to a file
    shell.writeLine("cat > /path/to/file");
    shell.writeLine("Add line 1 to the file");
    shell.writeLine("Add line 2 to the file");

    // This will not have any affect since 'cat' above will never end
    shell.stopStream();
}
```

The above stream will not be able to end. The only way is to destroy the connection by calling `ShellStreamer#disconnect()`.

```java
@Override
public void onStreamStart(ShellStreamer shell) {
    // Here we add two lines to a file
    shell.writeLine("cat << 'EOF' > /path/to/file");
    shell.writeLine("Add line 1 to the file");
    shell.writeLine("Add line 2 to the file");

    // Stop cat
    shell.writeLine("EOF");

    // This will now work as we just stopped 'cat' above
    shell.stopStream();
}
```

By making a little change to the code, using `cat << EOF`, we are now able to stop the stream and reuse the connection for other purposes. 