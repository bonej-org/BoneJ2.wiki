`ResultsInserter` is an intermediary class used by BoneJ plugins to display numerical data. It's purpose is to free the plugins from considering the details of how to results are actually displayed. By default it uses the default `ResultsTable` instance from ImageJ1, but with a custom policy:
  1. Insert a _value_, to column with the given _heading_ onto a row with the given _label_:
  2. If there are no rows with the given _label_, then add a new row.
  3. If there are rows with the given _label_, but there is not a column with the given _heading_, then add a column, and set its _value_ on the first row with the _label_.
  4. If there are rows with the given _label_ and there's a column with the given _heading_, then find the first row which has no _value_ in the column (`== Double.NaN`), and add the new _value_ there. If there are no such rows, then add a new row.

#### ResultsInserter class
* The `ResultsInserter` must be independent of OS and GUI library.
* If `ResultsInserter` is called while ImageJ is running in "headless" (no GUI), then the results must be written into CSV text file. The file must be human readable.

[BoneJ1 source](https://github.com/bonej-org/bonej/blob/9d0f4d0f7efeb965f440a9a270794919eb406d83/src/org/doube/util/ResultInserter.java)

***
#### Future
* Migrate `ResultsInserter` to use whatever replaces `ResultsTable` in ImageJ2