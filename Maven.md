#### Prerequirisites
You must have [Java 8](https://github.com/bonej-org/BoneJ2/wiki/Java-8) or newer installed on your computer.
***
[Maven](https://en.wikipedia.org/wiki/Apache_Maven) is a build automation tool. It makes building your project, and managing its dependencies much easier than doing things by hand.

### Installing Maven
Make sure you install Maven 3.x
#### Linux
Install Maven with your favourite package management tool such as [Synaptic](https://en.wikipedia.org/wiki/Synaptic_(software)) or [apt-get](https://help.ubuntu.com/community/AptGet/Howto). 
 * In the terminal, type ```sudo apt-get install maven```
 * If the command fails, or `apt-get` doesn't get Maven 3.x, refer to this [post](http://stackoverflow.com/questions/15630055/how-to-install-maven-3-on-ubuntu-15-10-15-04-14-10-14-04-lts-13-10-13-04-12-10-1) for further help
 * Verify your installation by typing ```mvn -version```

#### Windows
If you have [Chocolatey](https://github.com/bonej-org/BoneJ2/wiki/Chocolatey-&-Windows), installed:
* Open command line in [administrator mode](https://www.howtogeek.com/194041/how-to-open-the-command-prompt-as-administrator-in-windows-8.1/)
* Type ```choco install maven```

If you don't want to go the Chocolatey route, follow this [guide](https://www.mkyong.com/maven/how-to-install-maven-in-windows/). Note that the guide is a bit dated, so use JDK 1.8 or newer instead.

#### Mac
Please refer to this [guide](https://www.mkyong.com/maven/install-maven-on-mac-osx/)