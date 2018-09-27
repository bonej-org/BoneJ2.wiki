This page lists some tips on how to use Maven effectively, and solve common build problems.

## Build errors
* The first thing to try is to add the `clean` to the Maven goal you're trying to run, e.g. `mvn clean install`. It removes any artefacts left from the last run. Especially when switching branches there may be some incompatible versions left in the local Maven repository.

* If `clean` doesn't help, try purging the local repository with `mvn dependency:purge-local-repository`. Purging solves problems with conflicting dependency versions. As a last resort you can manually delete all the files in the hidden `.m2` folder. On Linux it's located by default at `/home/user/.m2/`. This doesn't do anything irreversible, Maven just has to download the dependencies again the next time it runs. 

* If `mvn package` succeeds, but your IDE shows errors, make sure it's been configured to [automatically add Maven dependencies to the classpath](https://stackoverflow.com/questions/11454822/import-maven-dependencies-in-intellij-idea).

## Javadoc
* You can check that the Javadoc in your files is valid by running `mvn javadoc:javadoc`. 

## Wrapper tests

## Dependencies

## Depending on a SNAPSHOT
* If you're trying to update to the newest `SNAPSHOT` version of a dependency, but Maven doesn't seem to find it, try the `-U` flag to update the references in the local repository.

## Miscellaneous 