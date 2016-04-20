This page documents the release strategy for BoneJ2. It informs how we're planning to communicate the changes to the program for the public, which channels we'll use and so on. Because we'll be releasing the BoneJ2 code in the ImageJ Maven repository, we also need to consider how to manage changes to the API.

Moving from BoneJ1 to BoneJ2 is in itself a chance to introduce major changes, because it's not just a version change but a generational change. It's more intuitive for the user expect changes, because for example the way they download the program becomes completely different (update site vs. manually downloading). In this sense it would make sense to introduce as many of the major changes to the plugins as possible in the first version of BoneJ2. 

#### Release strategy for users
* Inform about users about new BoneJ2 versions on ImageJ forum, ImageJ mailing list, bonej.org
* Add detailed release notices to bonej.org, which document new features, bug fixes etc. Eventually these fill form a backlog which documents the changes incrementally
* Use semantic versioning. Major versions should have names instead of numbers, because BoneJ2 2.0.1 is confusing. I suggest bones starting from _Phalange, Calcaneus, Talus..._ A new major version may introduce significant changes, which may not be backwards compatible
* Start releasing rc-versions of the first major version (BoneJ2-phalange-rc1) as soon as possible. This way we can start getting the code out into the real world and receiving feedback even before the plugins duplicate all the essential functionality from BoneJ1.
* When releasing rc-versions, take every effort inform the users that the software is experimental. _TODO how to make this info available ImageJ2 updater?_

#### Release strategy for developers
* Inform about new Maven releases on Gitter (imagej & fiji channels), bonej.org, this wiki
* Add detailed release notices like above, but add further technical details like methods/classes removed from the API
* Remove features from the API in two stages: first annotate them `@Deprecated` then remove them
* Use semantic versioning for the POM(s)

##### Further reading
* [Semantic versioning](http://semver.org/)