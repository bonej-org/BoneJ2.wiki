These are the general guide lines for writing (utility library) code for BoneJ2

1. BoneJ2 uses Java 8
2. Follow the ImageJ [style guide lines](http://imagej.net/Coding_style). At least order code blocks as suggested
3. Add Javadoc for at least all the `public` members of your classes
4. Do not use package or default visibility. Always declare `public`, `protected` or `private` explicitly
5. Make method parameters and local variables `final` whenever possible
6. Write clear and maintainable code. Avoid "clever" code. In addition to the users who enjoy the functionality your code provides, other developers are an important audience for your source code. 

##### Public fields and methods
1. Use `@Nullable` annotation for method parameters that can be left `null`. Use the annotation from [`javax.annotations` ](http://maven.imagej.net/index.html#nexus-search;quick~net.sourceforge.findbugs) package.
2. Do not let your methods return `null`, or leave your fields `null`. Instead use [`Optional<T>`](https://docs.oracle.com/javase/8/docs/api/java/util/Optional.html), and return `Optional.empty()` if no value can be found. Do not leave the `Optional` `null`!
3. Avoid vararg parameters

##### Public methods and exceptions
1. Follow the "fail-fast" principle. For example, throw an exception when a parameter that cannot be `null` is `null`. Use exceptions as a  The `Preconditions` package in the [Guava](http://maven.imagej.net/index.html#nexus-search;quick~guava) library is handy for this.
 