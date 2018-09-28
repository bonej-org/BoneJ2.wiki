This page explains the _"anatomy"_ of a BoneJ wrapper plug-in with the help of a simple example. Wrapper plug-ins are Scijava `Command`s, more specifically they extend [`ContextCommand`](https://javadoc.scijava.org/SciJava/org/scijava/command/ContextCommand.html), because they need the different services available in the ImageJ `Context`. At least they need an `OpService` to call ops from `imagej-ops`. The plug-ins are called _"wrappers"_, because the idea is that they just call various ops, and add a little user interaction and skeletal biology on top. 

Here's a minimal example of a typical BoneJ wrapper:
```java
@Plugin(type = Command.class, menuPath = "Plugins>BoneJ>Example")
public class ForegroundCountWrapper<T extends RealType<T> & NativeType<T>> extends ContextCommand
{
    @Parameter(validater = "validateImage")
    private ImgPlus<T> image;

    @Parameter(type = ItemIO.OUTPUT, label = "BoneJ results")
    private Table<DefaultColumn<Double>, Double> resultsTable;

    @Parameter
    private OpService ops;

    @Override
    public void run() {
	final ImgPlus<BitType> bitImage = Common.toBitTypeImgPlus(ops, image);
        final IntType voxels = ops.stats().sum(bitImage);
        SharedTable.add(bitImage.name(), "#Foreground voxels", voxels);
        resultsTable = SharedTable.getTable();
    }

    private void validateImage() 
    {

    }
}
```
This plug-in takes in a binary image, sums the number of foreground voxels in it. Now let's look at the example line by line:
```java
@Plugin(type = Command.class, menuPath = "Plugins>BoneJ>Example")
```
Without the `@Plugin` annotation the class won't be recognized as a plug-in, and won't be available when you launch ImageJ. All BoneJ plug-ins are _Commands_ instead of _Services_ etc. As the name implies, the `menuPath` 
tells in which menu path the user will find the plug-in.

```java
public class ForegroundCountWrapper<T extends RealType<T> & NativeType<T>> extends ContextCommand
```
As mentioned earlier, all BoneJ commands all extend the `ContextCommand` class. There other classes like `DynamicCommand` and `InteractiveCommand`, but I haven't been able to implement them successfully (see the [backlog](https://github.com/bonej-org/BoneJ2/wiki/Backlog) for more details). Then there's the type parameter `<T extends RealType<T> & NativeType<T>>` for the input image - why the command doesn't simply take in a `ImgPlus<BitType>` or <B extends BooleanType<B>> will be explained later. These [types](https://javadoc.scijava.org/ImgLib2/net/imglib2/type/Type.html) come from _ImgLib2_, and are recursive, i.e. `<T extends Type<T>>` so that they can be asked to create copies of themselves with the same type. That is, they have the `T createVariable()` method. 

```java
@Parameter(validater = "validateImage")
private ImgPlus<T> image;
```
