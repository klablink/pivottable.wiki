Some issues/questions come up more than once and I'll try to pull together some boilerplate answers and collect issue links here.

### Internationalization in the UI and Renderers

PivotTable.js currently hardcodes some english strings in the UI and Renderers. I will try to extract these and make them overridable for internationalization purposes.

The Renderer and Aggregator names that show up in the UI come from the object keys passed into the options, so these are already overridable.

### Multiple Aggregators in the UI and Renderers

PivotTable.js currently supports only one Aggregator in the drag'n'drop UI and in the built-in Renderers and I'm not sure how to support multiple Aggregators gracefully in the UI at the moment, nor am I clear on how Renderers like the Google Chart Renderers would support multiple Aggregators.

**Current answer**: if you need this feature you could implement your own custom Renderer using the built-in Table Renderer as a starting point but if you need UI support you may need to modify the UI code. I would love a pull request for this.

### Sorting in built-in Table Renderer

PivotTable.js today sorts column and row headers using a rough cut at 'natural sort' so it will sort letters and numbers intuitively. Sorting by cell-values is not currently possible with the built-in Table Renderer.

**Current answer**: if you need this feature you should implement your own custom Renderer using the built-in Table Renderer as a starting point.

### Drilldown in built-in Table Renderer

Some pivot table implementations allow you to 'drill down' or 'drill through' a given table cell to get more information about the records that that cell is summarizing. This isn't currently possible with the built-in Table Renderer but I'm studying the problem to come up with an elegant solution. 

**Current answer**: if you need this feature you should implement your own custom Renderer using the built-in Table Renderer as a starting point.

### (Optionally Collapsable) Subtotals in built-in Table Renderer

The built-in Table Renderer doesn't support subtotals.

**Current answer**: if you need this feature you should implement your own custom Renderer using the built-in Table Renderer as a starting point.

### Exporting Renderer output

Exporting the Renderer output to some non-HTML format seems to be a popular request. There aren't any features in this library specifically aimed at doing this, and while I would be happy to make exporting easier, I think that this feature is a bit out of scope for this library, given the variety of possible Renderers.

**Current answer**: you should add extra code to your page to extract the information you want from the DOM and export to whatever target you are wanting.