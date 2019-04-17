This is a check list of things to do before releasing a new version(s) of the BoneJ Maven artefacts.

1. Code that has become obsolete has been `@Deprecated`
2. `@Deprecated` code carried over from previous versions has been removed
3. TODOs minimized.
1. Update all dependencies with explicit version numbers if needed
   + Make necessary changes, or mark for resolving later (e.g. newly deprecated code)
2. Check that code compiles and test pass (`mvn clean package`)
   + Run slow tests for `wrapperPlugins` too (`mvn test -P allTests`). They may fail due to time outs. Check that they don't fail repeatedly.
3. Check that dependencies are correctly marked (`mvn dependency:analyze` shows no warnings)
4. Check Javadoc is OK (`mvn javadoc:javadoc`)
5. Carefully initiate the ["double push"](https://github.com/bonej-org/BoneJ2/commit/2655c5b29adfe945a1c19a6025fe42cb355c495f)
   + Update artefact versions to stable according to [semantic versioning](http://semver.org/)
   + Comment out modules that don't get released
   + Also update the parent artefacts
   + Double check that parents list correct module numbers, and affected modules the correct parents
   + `git push` to  master
6. Check that Travis build passes
7. Complete the "double push"
   + Update affected artefacts to next `SNAPSHOT` versions
   + Activate modules previously commented out
   + Also update pom parents to next `SNAPSHOT`
   + Double check artefact numbers
8. Update documentation
   + Release notes on the [developer Wiki](https://github.com/bonej-org/BoneJ2/wiki/Release-notes)

Additionally if you want to make this a new user release

1. [Tag](https://help.github.com/articles/working-with-tags/) the commit where artefact(s) were released
2. [Draft](https://github.com/bonej-org/BoneJ2/releases) a release, following the style in prior releases
3. Check that [Zenodo](https://doi.org/10.5281/zenodo.1427262) has archived the release code
4. Ensure that the [user docs](https://imagej.net/BoneJ2) are up to date
5. Update the imagej.net Wiki with a [redirect](https://github.com/bonej-org/BoneJ2/issues/145) for new plugins
6. Upload new artefact(s) to the update site.
7. Announce the release on [the forum](https://forum.image.sc/) and [Twitter](https://twitter.com/bonej_)



