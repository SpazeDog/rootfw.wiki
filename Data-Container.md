[Back to Home](https://github.com/SpazeDog/rootfw/wiki)

______________________________

The `Data` container is used in RootFW to extend different containers like `Result` and `FileData`. It keeps an array of data _(Line based data from files and shell output)_ and contains a lot of tools used to work with this data. 

### Sorting

The `Data` container has two different sorting methods.

1. `Data.sort` defines which lines to keep.
2. `Data.assort` defines which lines not to keep.

Both of these methods has 3 different ways of which they can be used. 

1. Use a substring match by defining a start and end index to keep or not to keep. 
2. Use a word or sentence match to define what to keep or not to keep.
3. Use a `DataSorting` callback to define what to keep or not to keep.

```java
// Data data;

// Remove the first and last line of the data
data.sort(1, -1);

// Only keep the first and last line of the data
data.assort(1, -1);

// Only keep the lines that contains the word "hello"
data.sort(" hello ");

// Remove any line that is larger than 20 characters
data.assort(new DataSorting(){
    @Override
    public Boolean test(String input)
        return input.length() > 20;
    }
});
```

The `DataReplace` callback can be used to replace lines or parts of them, by using the `Data.replace` method.

```java
// Data data;

data.replace(new DataReplace(){
    @Override
    public String replace(String input) {
        return input.contains("something") ? input.replace("something", "other") : input;
    }
});
```
Each line will be replaced by whatever is returned by the callback.

### Getting the content

There are different ways to get the actual content from the `Data` container.

1. `Data.getArray` which will return the whole array of lines.
2. `Data.getString` which will return a string containing everything in the array.
3. `Data.getLine` which will return one single line from the array.

The `Data.getLine` takes 2 arguments. The first is the line number to return, which also support negative numbers. The second is a `Boolean` that when true, will skip any empty lines. However you can also use `Data.trim` to remove all empty lines from the array. 

```java
// Data data;

// Remove empty lines and get everything as an array
String[] lines = data.trim().getArray();

// Get the last non-empty line
String line = data.getLine(-1, true);

// Get the last line, empty or not
String line = data.getLine(-1);

// Get everything as a `String` and separate each line with `\n`
String content = data.getString("\n");
```

Looping all the content is also easy enough.

```java
// Data data;

for (int i=0; i < data.trim().size(); i++) {
    String line = data.getLine(i);
}
```

Or you can use the array within the `Data` container.

```java
// Data data;

for (String line : data.trim().getArray()) {

}
```