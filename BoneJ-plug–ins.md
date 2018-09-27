This page explains the _"anatomy"_ of a BoneJ wrapper plug-in with the help of a simple example. Wrapper plug-ins are Scijava `Command`s, more specifically they extend [`ContextCommand`](https://javadoc.scijava.org/SciJava/org/scijava/command/ContextCommand.html), because they need the different services available in the ImageJ `Context`. At least they need an `OpService` to call ops from `imagej-ops`. The plug-ins are called _"wrappers"_, because the idea is that they just call various ops, and add a little user interaction and skeletal biology on top. 

Here's a minimal example of a typical BoneJ wrapper:
```java
@Plugin(type = Command.class, menuPath = "Plugins>BoneJ>Example")
public class ExampleWrapper<T extends RealType<T> & NativeType<T>> extends ContextCommand
{
    @Parameter(validater = "validateImage")
    private ImgPlus<T> inputImage;

    @Parameter(type = ItemIO.OUTPUT, label = "BoneJ results")
    private Table<DefaultColumn<Double>, Double> resultsTable;

    @Parameter
    private OpService opService;

    @Override
    public void run() {
	final ImgPlus<BitType> bitImage = Common.toBitTypeImgPlus(opService, inputImage);
        final IntType sum = opService.stats().sum(bitImage);
    }
}
```