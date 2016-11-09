This page describes the development cycle for the plugins in BoneJ2. The project follows an iterative model: the plugins won't be written one by one from start to finish. Rather features are added little by little over several development cycles. For example, I'm first going to write the core algorithms in the `Volume fraction` plugin, and then later on add the option to limit the calculations to ROIs (after that's been implemented in ImageJ2). I acknowledge that this page presents an idealised version of the development. In real life it often won't go so cleanly. For example, some details that need to be in the technical specification are only discovered during programming.

NB Cutting a new version of BoneJ2 for the update site is a separate topic

Repeat for each plugin:

1. Write down specifications for the functionality that is going to be implemented in this cycle
2. Plan a list of tasks from the specs
3. Design the integration tests (DINT) using the specs as a basis
  - For example, decide to verify functionality against BoneJ1.
4. Create a new branch in the repository for the plugin
5. Implement code and write unit and regression tests
  - In principle as much testing should be automated as possible. Regression tests are larger automated unit tests that may be too heavy to be run every time. They can be used to check that a (whole) plugin functions correctly, and produces correct results.
6. Perform integration tests (PINT)
  - The tests shall be performed in an actual ImageJ environment. That is, plugins are added as packaged _jar_-files in the local ImageJ installation. 
7. Hide the corresponding BoneJ1 plugin if the new plugin is ready to supersede
  - ImageJ1 plugins can be hid by 
8. Delete code marked `@Deprecated` in the previous cycle
  - Note that if you delete public methods or classes, this changes the API. Version numbers of the Maven artefacts should change [accordingly](http://semver.org/)
9. Add `@Deprecated` annotations to code that has now become obsolete*
10. Update Maven artefacts' and POMs' version numbers
11. Merge with master after tests pass
12. Check that Jenkins build succeeds
13. Write and publish a release notice for the new POM version

\*_Code may become obsolete either because it's reimplemented from BoneJ1 (Legacy module) to BoneJ2, or because it's migrated from BoneJ2 to core libraries like `imagej-ops`, `scifio` or `scijava-common`_

Migrating BoneJ functionality core libraries is a separate process

