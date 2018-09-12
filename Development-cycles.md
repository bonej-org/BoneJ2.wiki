This page outlines the development processes for both when working directly on this repository and on a fork of it. It also instructs how to work on an external repository, e.g. `imagej-ops`.

## Developing the repository
1. Create a topic branch for the fix/new feature
2. Write code and unit tests
  * Keep commits small - one commit does one thing
  * Each commit in the history should build
  * Changing formatting should happen in different commits than actual coding
3. If necessary, write complementary wrapper and manual tests
4. Check that code builds on your computer by running `mvn clean package`
  - If you've added wrapper tests, run `mvn clean package -PallTests` instead
5. Add Javadoc (at least) for `public` methods, fields and classes
  - Check that Javadoc is valid with `mvn javadoc:javadoc`
6. Create a pull request and wait for it to be reviewed
7. Merge the PR when
  - Review is complete
  - Travis build passes
  - There are no merge conflicts  

For very small changes such as fixing a typo, or updating README.md the above process is too heavy-handed. Those kinds of commits can be pushed directly to the `master`.

## Developing on a fork
Developing on a fork is very similar to developing the repository itself. It just has a few additional pre-requirements:



## Developing an external repository

