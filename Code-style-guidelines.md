These are the general guidelines for writing code for BoneJ2. As these are guidelines, they don't have to be followed to the letter, but pull requests that do are less likely to get many comments before merging. 

**NB Much of the code in this repository may not yet follow these guidelines**

_TODO: write sections for utility / op / wrapper styles_

#### General
1. BoneJ2 uses Java 8
2. Follow the ImageJ [style guide lines](http://imagej.net/Coding_style). At least order code blocks as suggested
3. Add Javadoc for at least all the `public` members of your classes
4. Do not use package or default visibility. Always declare `public`, `protected` or `private` explicitly
5. Make method parameters and local variables `final` whenever applicable. This is not done to optimise code, rather to communicate the intent and guarantee thread safety.
5. Note that `final` does not guarantee the immutability of the elements in a collection or array. For this purpose use the [`ImmutableList`](https://github.com/google/guava/wiki/ImmutableCollectionsExplained) type from the Guava library.
6. Write clear and maintainable code. Avoid "clever" code. The code in BoneJ2 is meant for a community of developers, an as such it needs to be human readable and easy to understand.
7. Write unit tests and/or regression tests for your code. Your unit tests should run in a couple of hundred milliseconds, and be quite granular (method level rather than class level). If your tests are larger or take longer to run, consider making them regression tests. _TODO: Tutorial on how to make regressions tests with Maven Surefire plugin_ 

#### Public fields and methods
1. Use `@Nullable` annotation for method parameters that can be left `null`. Use the annotation from [`javax.annotations` ](http://maven.imagej.net/index.html#nexus-search;quick~net.sourceforge.findbugs) package.
2. Do not let your methods return `null`, or leave your fields `null`. Instead use [`Optional<T>`](https://docs.oracle.com/javase/8/docs/api/java/util/Optional.html), and return `Optional.empty()` if no value can be found. Do not leave the `Optional` `null`!
3. Avoid vararg parameters

#### Public methods and exceptions
1. Follow the "fail-fast" principle. For example, throw an exception when a parameter that cannot be `null` is `null`. Use exceptions as a sort of [preconditions](https://www.cs.umd.edu/class/fall2002/cmsc214/Projects/P1/proj1.contract.html) for your methods. The `Preconditions` package in the [Guava](http://maven.imagej.net/index.html#nexus-search;quick~guava) library is handy for this. The idea here that is easier to debug if your program crashes right when it encounters an error, instead of continuing on with nonsensical values deep into the stack.
2. Don't go overboard with the exceptions. Throw exceptions only from programmer errors, i.e. where the programmer has broken the contract specified in your API.  
3. Don't let exceptions bubble up to the user. Catch them and display error/warning messages if needed
4. Document your exceptions in the Javadoc. Explain in which conditions they're thrown 
5. Declare `throws` and the exception types after your method signature

#### Maven
  1. Ensure that your POMs guarantee reproducible builds 
    + Explicitly declare the version numbers for your dependencies (unless inherited from a parent POM) 
    + Do not use `LATEST` or `RELEASE` tags 
    + Do not use version ranges
    + Do not use `SNAPSHOT` versions

***
##### Further reading
* [A pragmatic approach to Optionals](http://blog.joda.org/2015/08/java-se-8-optional-pragmatic-approach.html)
* [Java and 'final' variables](http://www.javapractices.com/topic/TopicAction.do?Id=23)