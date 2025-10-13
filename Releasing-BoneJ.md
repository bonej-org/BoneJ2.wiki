This is a check list of things to do before releasing a new version of the BoneJ Maven artefacts. It is worth running through steps 1-7 prior to merging pull requests, to keep `master` in a release-ready state.

1. Code that has become obsolete has been `@Deprecated`
2. `@Deprecated` code carried over from previous versions has been removed
3. TODOs minimized.
1. Update all dependencies with explicit version numbers if needed
   + Make necessary changes, or mark for resolving later (e.g. newly deprecated code)
2. Check that code compiles and test pass (`mvn clean package`)
   + Run slow tests for `wrapperPlugins` too (`mvn test -P allTests -fae`). They may fail due to time outs. Check that they don't fail repeatedly.
3. Check that dependencies are correctly marked (`mvn dependency:analyze` shows no warnings)
4. Check Javadoc is OK (`mvn javadoc:javadoc`)
5. Relax the [branch protection rules](https://github.com/bonej-org/BoneJ2/settings/branches) to allow pushing to `master`
6. Authenticate the CLI session with GitHub using `gh login` then following the instructions.
7. Cut a new release using [this shell script](https://github.com/scijava/scijava-scripts/blob/master/release-version.sh)
   + Clone the [`scijava/scijava-scripts`](https://github.com/scijava/scijava-scripts) repo into your git directory, or if you have it, `git rebase origin/main` to bring it up to date
   + From the `pom-bonej/` directory, make sure `master` is up to date with `bonej-org/BoneJ2`, with e.g.  `git checkout master`, `git fetch` and `git rebase origin/master`
   + Still in `pom-bonej/` and assuming that the scripts are in a sibling directory, run `./../scijava-scripts/release-version.sh`, entering the semantic version when prompted.
   + Note that the scripts push to `origin` by default, and create and push a tag, `bonej-x.y.z` that can be used for making a release on GitHub
8. Tighten the [branch protection rules](https://github.com/bonej-org/BoneJ2/settings/branches) to prevent pushing to `master`
9. Update documentation
   + [Draft](https://github.com/bonej-org/BoneJ2/releases) a release, following the style in prior releases.
   + Note changed specifications and behaviour in the [developer documentation](https://github.com/bonej-org/BoneJ2/wiki).

10. Check that [Zenodo](https://doi.org/10.5281/zenodo.1427262) [has archived](https://zenodo.org/account/settings/github/repository/bonej-org/BoneJ2) the release code
11. Check that the build script posted the release version of the artefacts to [the SciJava Maven repository](https://maven.scijava.org/#browse/search/custom/=group.raw%3Dorg.bonej%20AND%20repository_name%3Dreleases).

Additionally if you want to make this a new user release

1. Ensure that the [user docs](https://imagej.net/plugins/bonej) are up to date, including version number in the top box.
2. [Upload](https://imagej.net/How_to_set_up_and_populate_an_update_site) new artefact(s) to the update site.
   + download the official Maven artefacts (jars) built by GitHub Actions from the [SciJava repository](https://maven.scijava.org/#browse/search/custom/=group.raw%3Dorg.bonej%20AND%20repository_name%3Dreleases) with the version number matching what the script just built.
   + copy the just-downloaded artefacts into `jars` or `plugins` directories of the `ImageJ` used to run the updater, overwriting the BoneJ jars that are already there.
   + copy dependencies' jars too, if there has been a version change that is not handled by the core update sites (Eclipse Collections is included in `pom-scijava`, but updates still need to be uploaded manually alongside the BoneJ jars).
4. Update the `bonej.version` property in `pom-scijava`'s [`pom.xml`](https://github.com/bonej-org/pom-scijava/edit/master/pom.xml) to the current BoneJ version and send a PR to the `master` branch of `scijava/pom-scijava`
4. Announce the release on [the forum](https://forum.image.sc/) and [Bluesky](https://bsky.app/profile/bonej.org)