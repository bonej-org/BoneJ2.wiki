This page documents the release strategy for BoneJ2. It informs how we're planning to communicate the changes to the program for the public, which channels we'll use and so on. Because we'll be releasing the BoneJ2 code in the ImageJ Maven repository, we also need to consider how to inform developers about changes to the API. This strategy becomes actual when BoneJ2 matures, and `pom-bonej2` approaches version `1.0.0`.

#### Release strategy for users
* Inform about users about new BoneJ2 versions on ImageJ forum, ImageJ mailing list, bonej.org
* Add detailed release notices to bonej.org, which document new features, bug fixes etc. Eventually these fill form a backlog which documents the changes incrementally
* Use semantic versioning. Major versions should have names instead of numbers, because `BoneJ2 2.0.1` would be confusing.

#### Release strategy for developers
* Inform about new Maven artefact versions on Gitter (imagej & fiji channels), bonej.org, this wiki
* Add detailed release notices like above, but add further technical details like methods/classes removed from the API
* Remove features from the API in two stages: first annotate them `@Deprecated` then remove them
* Use semantic versioning for the POM(s)

##### Further reading
* [Semantic versioning](http://semver.org/)