The `SharedTable` is a singleton class that holds an instance of [`Table<DefaultColumn<String>, String>`](http://javadoc.scijava.org/ImageJ/net/imagej/table/Table.html). BoneJ plug-ins can share this table by calling the classes public API. They can add data, and display their results by making the table their output. This is handy when you're interested in multiple measures for the same image.

The data in the `Table` is sorted according to the following rules:
 * Each row starts with _Label_ column. The labels list the names of the images inserted to the table, e.g. _bat-cochlea-volume.tif_
 * Each additional column has a header, which tells you the type of the measurement, e.g. _Volume_
 * When data is added with label _image.tif_ and header _Volume_
   - If there are no rows with label _image.tif_, add a new row
   - If there are rows with label _image.tif_, but not a column with header _Volume_, then add a column, and set the value of the cell on the last row that has the label (other rows in the column are left empty)
   - If there are rows with label _image.tif_, and a column with header _Volume_, then set the value of the cell on the last row that has the label if it's empty. Otherwise create a new row, and set the cell on that row.
* Rows are sorted in ascending alphabetical order by the _Label_ column
* Columns are kept in the order they've been inserted (this may measures created by the same plug-in stay together)
* Cells with no values are left empty (placeholder values such as `0` or `NaN` could be confused with actual results that are `0` or `NaN`)
 
The table can be cleared by calling the `SharedTableCleaner` plug-in at `Plugins>BoneJ>Table>Clear BoneJ results`.