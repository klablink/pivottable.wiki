In addition to the built-in table, heatmap and table-barchart [[renderers]], PivotTable.js ships with optional support for Google Charts and D3 renderers. There are examples of [the Google Chart renderers](http://nicolaskruchten.github.io/pivottable/examples/gchart.html) and [the D3 renderers](http://nicolaskruchten.github.io/pivottable/examples/d3.html) in action (view source to see how to wire things up).

##Google Charts

In order to use these, in addition to including the `gcharts_renderers.js` file, you must first include the Google JS API in your `<head>`:
    
        <script type="text/javascript" src="https://www.google.com/jsapi"></script>

And include this call somewhere early on in your Javascript code:

        google.load("visualization", "1", {packages:["corechart", "charteditor"]});

Finally, you must pass into `pivotUI()` some of the renderers that `gcharts_renderers.js` makes available at `$.pivotUtilities.gchart_renderers`.

##D3


In order to use these, in addition to including the `d3_renderers.js` file, you must first include D3 in your `<head>`:
    
        <script type="text/javascript" src="http://d3js.org/d3.v3.min.js"></script>

Finally, you must pass into `pivotUI()` some of the renderers that `d3_renderers.js` makes available at `$.pivotUtilities.d3_renderers`.