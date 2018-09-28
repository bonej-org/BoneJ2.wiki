This page briefly discusses code style in BoneJ.

## Formatting
Formatting should be consistent across files. This is somewhat difficult to achieve if developers use different IDEs, because of their differing auto formatting settings. One can export and import these settings between the different installations of the same application, but across IDEs it's challenging. In my experience even when you have the _Eclipse code formatter_ plug-in installed on IntelliJ, the resulting formatting doesn't quite match the original on Eclipse. For more information, see this [wiki page](http://imagej.net/Eclipse_code_style_profiles_and_IntelliJ).

Despite these difficulties it's worth configuring your IDE to use a suitable auto formatting profile, and apply it consistently to all your source code files. 

## Brevity
Code should aim for brevity instead of verbosity, but not to the point of using obscure single character variable names etc. You should avoid duplicating code, and extra qualifiers such as `this` when unnecessary. You should also omit initiliazations such as `private boolean invert = false` because in Java `boolean` fields are `false` by default.  

## Comments

## Javadoc

## Ordering

## Readability