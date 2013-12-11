Some issues/questions come up more than once and I'll try to pull together some boilerplate answers here.

### Nothing showing up with `sum` or `average` in the demo

Issues: [#54](https://github.com/nicolaskruchten/pivottable/issues/54), [#42](https://github.com/nicolaskruchten/pivottable/issues/42)

The default Aggregator is `count`, which doesn't take any parameters, it just counts records. `sum` and `average`, on the other hand, take a parameter (what to sum? what to average?) so you need to drag one of the attributes into the aggregator area to specify this parameter. A screenshot of this is available in the [UI Tutorial](UI-Tutorial#a-little-more).

### Internationalization/Localization (i18n/l10n)

Issues: [#91](https://github.com/nicolaskruchten/pivottable/issues/91), [#61](https://github.com/nicolaskruchten/pivottable/issues/61)

You can pass in `localeStrings` parameters to `pivotUI()`, `pivot()` and the default Table and Google Chart renderers to override all user-visible text. Renderer and Aggregator names, where they show up, come from the keys of the `renderers` and `aggregators` objects passed into `pivotUI()` and so are overridable also. Aggregator number formatting and labelling can be overridden using the provided (slightly clunky, sorry!) `l10nWrapper`.

### Multiple Aggregators in the UI and Renderers

Issues: [#30](https://github.com/nicolaskruchten/pivottable/issues/30), [#73](https://github.com/nicolaskruchten/pivottable/issues/73)

PivotTable.js currently supports only one Aggregator in the drag'n'drop UI and in the built-in Renderers and I'm not sure how to support multiple Aggregators gracefully in the UI at the moment, nor am I clear on how Renderers like the Google Chart Renderers would support multiple Aggregators.

**Current answer**: if you need this feature you could implement your own custom Renderer using the built-in Table Renderer as a starting point (like the person who shared their work in [issue #30](https://github.com/nicolaskruchten/pivottable/issues/30)) but if you need UI support you may need to modify the UI code. I would love a pull request for this.

### Sorting in built-in Table Renderer

Issues: [#48](https://github.com/nicolaskruchten/pivottable/issues/48), [#44](https://github.com/nicolaskruchten/pivottable/issues/44)

PivotTable.js today sorts column and row headers using a rough cut at 'natural sort' so it will sort letters and numbers intuitively. Sorting by cell-values is not currently possible with the built-in Table Renderer.

**Current answer**: if you need this feature you should implement your own custom Renderer using the built-in Table Renderer as a starting point.

### Drilldown in built-in Table Renderer

Issues: [#33](https://github.com/nicolaskruchten/pivottable/issues/33), [#45](https://github.com/nicolaskruchten/pivottable/issues/45), [#55](https://github.com/nicolaskruchten/pivottable/issues/55)

Some pivot table implementations allow you to 'drill down' or 'drill through' a given table cell to get more information about the records that that cell is summarizing. This isn't currently possible with the built-in Table Renderer but I'm studying the problem to come up with an elegant solution. 

**Current answer**: if you need this feature you should implement your own custom Renderer using the built-in Table Renderer as a starting point.

### (Optionally Collapsable) Subtotals in built-in Table Renderer

Issues: [#25](https://github.com/nicolaskruchten/pivottable/issues/25), [#26](https://github.com/nicolaskruchten/pivottable/issues/26)

The built-in Table Renderer doesn't support subtotals.

**Current answer**: if you need this feature you should implement your own custom Renderer using the built-in Table Renderer as a starting point.

### Exporting Renderer output

Issues: [#58](https://github.com/nicolaskruchten/pivottable/issues/58)

Exporting the Renderer output to some non-HTML format seems to be a popular request. There aren't any features in this library specifically aimed at doing this, and while I would be happy to make exporting easier, I think that this feature is a bit out of scope for this library, given the variety of possible Renderers.

**Current answer**: you should add extra code to your page to extract the information you want from the DOM and export to whatever target you are wanting.