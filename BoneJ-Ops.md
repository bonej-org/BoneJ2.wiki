One of the most important goals of the project is to make the algorithms in BoneJ reusable. Rewriting them as [ImageJ ops](http://imagej.net/ImageJ_Ops) is the best way to achieve this - the mantra of the framework is _"write once, run anywhere"_. 

## Op Design
* _Generic and useful enough_
* _Can be overridden_
* _Contingency_

## BoneJ Ops
The first step in implementing a new op is adding it to the `bonej-ops` artefact. It's a good idea to keep the code in the same repository at first to give time for its design to mature. It's more difficult, and certainly slower to change an implementation that's already in an external repository. That's why you should take some time to check if an op fits the needs of the wrapper plug-ins.

_Fractal dimension example_

## Op matching and special ops
The Ops framework is centred around the concept of _matching_. You can ask the system to find you a specific implementation of a certain type of op that matches your inputs. For example, you can write
```
imageJ.op().math().add(1, 5);
imageJ.op().math().add(1.0, 2.0);
```
where the first call finds you an op that implements `add` for two integers, and the second for two doubles. 
This matching mechanism allows you to write even more abstract code than interfaces, since you don't even have to know the specific signature of the implementation you need.

The example above is possible because there are _op methods_ for the _Add_-type ops in the _Math_ namespace. In `imagej-ops` each op, must be of a certain type, be in a namespace, and have an op method. This allows you to call them with the `opService.nameSpace().opType()` syntax as well as the more generic `opService.run(MyOp.class)` call. 

## Contributing to imagej-ops

