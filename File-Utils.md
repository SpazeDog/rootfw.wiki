[Back to Home](https://github.com/SpazeDog/rootfw/wiki)

______________________________
**This page is not yet finished and the related class has not yet been committed**
______________________________

The `File` utility class works much the same way as the `java.io.File` class, only this one not only contains a lot more tools, but it is also able to work with `root` privileges. 

You can get an instance of the `File` class by using `Shell.getFile` or `RootFW.getFile`.

```java
if (RootFW.connect()) {
    File file = RootFW.getFile("/path/to/file");
}
```

### Reading

There are a few different read options in the `File` class.

1. `File.read` which will pull all of the content from the file into a `FileData` object _(Extended from `Data`)_. 
2. `File.readOneLine` which will pull the first line from the file and return it as a `String`.
3. `File.readMatch` which will pull all lines from the file that matches a word or sentence. Like `File.read` this will also return a `FileData` object. 
4. `File.getFileReader` which will create an `InputStream` using the [FileReader](https://github.com/SpazeDog/rootfw/wiki/FileReader) class.

```java
if (RootFW.connect()) {
    File file = RootFW.getFile("/path/to/file");

    if (file.isFile()) {
        FileData data = file.read();

        for (String line : data.getArray()) {

        }
    }
}
```

### Writing

There are two options for writing to a file.

1. `File.write` which will write each index from a `String Array` as one line to the file, with automatic line ending. 
2. `File.getFileWriter` which will create an `OutputStream` using the [FileWriter](https://github.com/SpazeDog/rootfw/wiki/FileWriter) class.

```java
if (RootFW.connect()) {
    File file = RootFW.getFile("/path/to/file");

    if (!file.isDirectory()) {
        // Write one line to the file
        file.write("Some content");

        // Write multiple lines to the file, and append it to the current content
        file.write(new String[]{"Some content", "Some content"}, true);
    }
}
```

### Create Links and Directories

1. `File.createDirectory` creates the directory if it does not already exist. 
2. `File.createDirectories` creates the directory if it does not already exist. This however will recursively create any missing parent folders, whereas the one above will fail if these does not already exist. 
3. `File.createLink` creates a link to the current file or directory.
4. `File.CreateAsLink` makes this a link to a specified location.

```java
File file = RootFW.getFile("/path/for/the/folder");

if (file.createDirectories()) {
    // Create a link to this directory
    file.createLink("/path/to/the/link");
}
```

### Removing File, Links and Directories

This can be done using `File.remove` which will remove any type of file, whether this being a link or folder, or a regular file. 

```java
File file = RootFW.getFile("/path/for/the/folder");

if (file.exists()) {
    file.remove();
}
```

### Listing and Details

1. `File.getDetails` returns a `FileStat` object containing a lot of information about a file or directory.
2. `File.getDetailedList` return an array of `FileStat` object for each file and folder within a directory.
3. `File.getList` return a `String Array` of all file and folder names within a directory.

```java
File file = RootFW.getFile("/path/to/a/file");

if (file.exists()) {
    FileStat stat = file.getDetails();

    stat.name(); // The name of this file
    stat.link(); // The original path, if this file is a link
    stat.type(); // Type of file, for an example 'd' for directory, 'b' for block device and so on
    stat.user(); // The owners user id
    stat.group(); // The owners group id
    stat.access(); // The access like 'drwxrwxr-x'
    stat.permission(); // Numbered access like '0754'
    stat.mm() // The file Major:Minor number, If this is a Block or Character device file
    stat.size() // File size in bytes. Only works on files, otherwise '0'
}
```

### Copying and Moving

1. `File.move` move a file or directory from one location to another. 
2. `File.rename` move a file or directory within the same location, but using a different name _(renaming)_. 
3. `File.copy` copy a file or directory into another location. 

```java
File file = RootFW.getFile("/path/to/old/location/file");

if (file.exists()) {
    // Move the file and overwrite any existing 
    file.move("/path/to/new/location/file", true);
}
```

When moving or renaming, the file pointer will be changed in order to keep pointing at that specific file or directory. Any other `File` instances in any `Shell` instances, pointing to that same file or directory, will be automatically updated as well. 

### Permissions and Ownership

These things can be changed using the method `File.changeAccess`. 

```java
File file = RootFW.getFile("/path/to/file");

if (file.exists()) {
    // Change access using user and group names
    file.changeAccess("system", "system", 775);

    // Change access using uid and gid
    file.changeAccess(1000, 1000, 775);

    // Only change the permissions and do it recursively
    file.changeAccess(-1, -1, 775, true);
}
```

### Executing files

There are 2 different versions of `File.runInShell` that can be used to execute the current file. 

**Synchronized**  
Execute the file normally and return it's output
```java
File file = RootFW.getFile("/path/to/file");
Result result = file.runInShell();
```

**Asynchronized**  
Execute the file asynchronized by parsing a `OnShellResultListener` callback.
```java
File file = RootFW.getFile("/path/to/file");
Result result = file.runInShell(new OnShellResultListener() {
    @Override
    public void onShellResult(Result result) {

    }
});
```

Both methods will make sure that the file is executable before running it. Just make sure that the filesystem where it is located is allowed to execute files. 

**Recovery**  
You can also use `runInRecovery` to reboot the device and have it automatically run a package. 

```java
File file = RootFW.getFile("/path/to/file.zip");
file.runInRecovery();
```

This will copy the zip file into the cache partition of the device, write a recovery command file and reboot the device into the recovery. The method is also A2SD aware in that it will notice if the cache location has been replaced to point to another location. In this case, it will mount the original cache partition to a second location and copy the file to that location instead. 

### Extracting Resources

The `File` class makes it easy to extract resources from Android applications. You can use `extractResource` for both `res/` and `assets/` content. 

```java
File file = RootFW.getFile("/path/where/to/extract/file");

// Write the content from assets/filename in the package to this file
file.extractResource(context, "filename");

// Write the content from res/raw/file in the package to this file
file.extractResource(context, R.raw.file);
```