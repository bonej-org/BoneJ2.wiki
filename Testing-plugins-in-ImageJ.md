Installing your plugin on a local copy of ImageJ is the ultimate test for your software before creating a pull request. It accomplishes several goals:
  1. Checking that the plugin works as expected in a real environment
  2. Ensuring that your code can be built reproducibly
  3. Checking that your code can be built quickly and automatically
  4. Figuring out which exact dependencies you need

Before completing this guide, you need to know how to install [ImageJ](http://imagej.net/Downloads#Installation), and how to use [Maven](https://github.com/bonej-org/BoneJ2/wiki/Maven).

It's recommended to have a separate copy of [plain ImageJ](http://downloads.imagej.net/ImageJ2-20160205.zip) (not Fiji) for testing purposes. Firstly because having less plugins makes it easier to solve potential issues, and secondly because your plugin might have overriding dependencies that corrupt the installation.

To start with run [```mvn dependency:analyze```](https://maven.apache.org/plugins/maven-dependency-plugin/analyze-mojo.html) to see if the POM of your project declares any redundant dependencies, or conversely is missing declarations for dependencies it actually uses. Then run 
>```mvn -Dimagej.app.directory=/path/to/my/ImageJ.app/ -Ddelete.other.versions=true clean install``` 

The first option specifies the location of ImageJ. Note that it works only if you have the [```imagej-maven-plugin```](https://github.com/imagej/imagej-maven-plugin/) configured in your project. If you use ```pom-scijava```, or other such artefact as your project's parent, the plugin is included automatically.

The second option of the above command deletes all conflicting versions of dependencies - even if they are newer than your project uses. The third one cleans files from the last build. The last one downloads, compiles, tests and finally deploys all necessary components. After Maven has finished, you should be able to use your plugin when you run ImageJ. If your build is unsuccessful, resolve failing tests, and other issues, and repeat the command. Instead of typing the above command to the command line every time, you can use [the script](https://github.com/bonej-org/BoneJ2/blob/master/IJinstall.sh) provided in the BoneJ2 repository. 

Sometimes you might want to add the option ```-Dmaven.test.skip=true``` to skip the testing phase, and speed up the installation, but please confirm that all unit tests pass before creating a [pull request](https://help.github.com/articles/about-pull-requests/). You can use the [```IJinstall_naughty.sh```](https://github.com/bonej-org/BoneJ2/blob/master/IJinstall_naughty.sh) script to run the installation command without tests.

Note that if you're developing ImageJ1 plugins, you still need to manually copy the JAR-files to the ```/plugins``` folder. Also, each ```.jar``` should contain the ```plugins.config``` file. See Wayne Rasband's [JAR demo](https://imagej.nih.gov/ij/plugins/jar-demo.html).