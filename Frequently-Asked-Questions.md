Some issues/questions come up more than once and I'll try to pull together some boilerplate answers and collect issue links here.

### Sorting

PivotTable.js today sorts column and row headers using a rough cut at 'natural sort' so it will sort letters and numbers intuitively. Sorting by cell-values is not currently possible.

### Drilldown

Some pivot table implementations allow you to 'drill down' or 'drill through' a given table cell to get more information about the records that that cell is summarizing. This isn't currently possible but I'm studying the problem to come up with an elegant solution. 

### Export

Exporting the pivot table to some non-HTML format seems to be a popular request. This isn't currently possible, and I think it's probably out of scope for this library.
