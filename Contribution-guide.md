This page teaches you shortly how to contribute to BoneJ2, and which guidelines you should follow. They don't have to be observed to the letter, but [pull requests](http://imagej.net/How_to_contribute_to_an_existing_plugin_or_library#Pull_request) that do are less likely to get many comments before merging. 

1. [Fork](http://imagej.net/How_to_contribute_to_an_existing_plugin_or_library#Fork) the repository
2. [Clone](http://imagej.net/How_to_contribute_to_an_existing_plugin_or_library#Clone) the repository with Git and configure the [remotes](http://imagej.net/How_to_contribute_to_an_existing_plugin_or_library#Configure_remotes)
3. Create a [topic branch](http://imagej.net/How_to_contribute_to_an_existing_plugin_or_library#Create_a_topic_branch)
4. Write clear and maintainable code
   - This means avoiding "clever" tricks, having separation of concerns, small methods and classes etc.
5. Write tests for your code
6. Follow the ImageJ [style guide lines](http://imagej.net/Coding_style).
   - The easiest way to do this is the Eclipse code style profile. Instructions for Eclipse [here](http://imagej.net/Coding_style#Eclipse_code_style_profiles), and for IntelliJ [here](http://imagej.net/Eclipse_code_style_profiles_and_IntelliJ)
7. Add Javadoc for at least all the `public` members of your classes
8. BoneJ2 uses Java 8. Feel free to utilise its [features](http://www.oracle.com/technetwork/java/javase/8-whats-new-2157071.html)
9. Ensure that your contribution can be built with Maven, and that all tests pass
10. Install your code on a local copy of ImageJ, and check that it works there too
11. Create a pull request
12. Wait for comments, and after discussion correct issues
13. Pull request closed or merged by a BoneJ2 maintainer