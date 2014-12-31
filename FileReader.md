[Back to Home](https://github.com/SpazeDog/rootfw/wiki)

______________________________

This class acts as a normal `java.io.Reader` only this one is able to access a file as root whenever this is needed. If root is not required to access the file, then a regular `InputStream` is used instead. 

```java
FileReader reader = new FileReader("/path/to/file");
BufferedReader buffer = new BufferedReader(reader);
String line;

while ((line = buffer.readLine()) != null) {

}
```

This can also be accessed from `RootFW` or from `Shell`

```java
FileReader reader = RootFW.getFileReader("/path/to/file");
```

This is the best solution, as the `FileReader` will have access to the shell connection, which is used to get the best option for getting the file content using root. 

The `InputStream` is using a different shell connection and will not stop any regular shell from being accessed to do being busy. 