[Back to Home](https://github.com/SpazeDog/rootfw/wiki)

______________________________

This class acts as a normal `java.io.Writer` only this one is able to access a file as root whenever this is needed. If root is not required to access the file, then a regular `OutputStream` is used instead. 

```java
FileReader reader = new FileWriter("/path/to/file");

reader.write("Line number 1\n");
reader.write("Line number 1\n");
```

This can also be accessed from `RootFW` or from `Shell`

```java
FileReader reader = RootFW.getFileReader("/path/to/file");
```

This is the best solution, as the `FileReader` will have access to the shell connection, which is used to get the best option for getting the file content using root. 

The `InputStream` is using a different shell connection and will not stop any regular shell from being accessed to do being busy. 