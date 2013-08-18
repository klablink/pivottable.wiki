In addition to the built-in table, heatmap and table-barchart [[renderers]], PivotTable.js ships with optional support for Google Chart renderers. [This demo](http://nicolaskruchten.github.io/pivottable/examples/gchart.html) shows the additional renderers in action (view source to see how to wire things up).

In order to use these, in addition to including the `gcharts_renderers.js` file, you must first include the Google JS API in your `<head>`:
    
        <script type="text/javascript" src="https://www.google.com/jsapi"></script>

And include this call somewhere early on in your Javascript code:

        google.load("visualization", "1", {packages:["corechart", "charteditor"]});

Finally, you must pass into `pivotUI()` some of the renderers that `gcharts_renderers.js` makes available at `$.pivotUtilities.gchart_renderers`.