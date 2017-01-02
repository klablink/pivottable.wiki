There are two main functions defined in `pivot.coffee`: `pivot()` and `pivotUI()` (see below), both implemented as jQuery plugins, as well as a bunch of helpers and templates accessible via `$.pivotUtilities`.

**Please note that `pivot()` and `pivotUI()` do not accept the same parameters**, and although certain sets of parameters will be parsed similarly by both, this is not generally true. See the [FAQ](https://github.com/nicolaskruchten/pivottable/wiki/Frequently-Asked-Questions#params).

Despite the fact that this is described as a Javascript library, it's actually written in [CoffeeScript](http://coffeescript.org). You can compile `pivot.coffee` into `pivot.js` with `coffee -c pivot.coffee` or you can use the precompiled JS file from the `examples` directory.

Once you've loaded jQuery and pivot.js, this code ([demo](http://nicolaskruchten.github.io/pivottable/examples/simple.html)):

```javascript
$("#output").pivot(
    [
        {color: "blue", shape: "circle"},
        {color: "red", shape: "triangle"}
    ],
    {
        rows: ["color"],
        cols: ["shape"]
    }
);
```

appends this table to `$("#output")` (the default, *overridable* behaviour is to populate the table cells with counts):

![image](http://nicolaskruchten.github.io/pivottable/images/simple.png)

A slight change to this code (calling `pivotUI()` instead of `pivot()`) yields the same table with a drag'n'drop UI around it, so long as you've imported jQueryUI ([demo](http://nicolaskruchten.github.io/pivottable/examples/simple_ui.html)). **Note** that `pivot()` and `pivotUI()` take different parameters in general, even though in this case we can pass the same parameters to both. See the [FAQ](https://github.com/nicolaskruchten/pivottable/wiki/Frequently-Asked-Questions#params).

```javascript
$("#output").pivotUI(
    [
        {color: "blue", shape: "circle"},
        {color: "red", shape: "triangle"}
    ],
    {
        rows: ["color"],
        cols: ["shape"]
    }
);
```

![image](http://nicolaskruchten.github.io/pivottable/images/simple_ui.png)



##`pivot(input [,options [,locale]])`

`pivot()` will inject an HTML table into the object onto which it is called, which will summarize `input` according to `options`.

* `input` is an array of objects, an array of arrays, a function or a jQuery object referencing a table (see [documentation](https://github.com/nicolaskruchten/pivottable/wiki/Input-Formats) and examples: [array](http://nicolas.kruchten.com/pivottable/examples/simple.html), [function](http://nicolas.kruchten.com/pivottable/examples/simple_function.html), [table](http://nicolas.kruchten.com/pivottable/examples/simple_ui_from_table.html)).
* `options` is an object as described below.
* `locale` is a string defaulting to `en` which controls the *default* locale for things like number formatting and error messages. Regardless of this setting, you can still override the default aggregators (which control number formatting) and error message strings. If this is set to something other than `en` you will have to load a locale-specific 'language pack' which creates this locale object before calling `pivotUI()`. See [[Localization]] for more info.

### `options` object for `pivot()`

Key  | Type | Default value | Description
---- | ---- | ------------- | -----------
`rows`  | array of strings | [] | array of attribute names to use as rows
`cols` | array of strings | [] | array of attribute names for use as columns
`aggregator` | function | `count()`  | constructor for an object which will aggregate results per cell (see [documentation](https://github.com/nicolaskruchten/pivottable/wiki/Aggregators))
`aggregatorName` | string | `"Count"`  | Name of the aggregator, used for display purposes in some renderers
`renderer` | function | `table()` | generates output from pivot data structure (see [documentation](https://github.com/nicolaskruchten/pivottable/wiki/Renderers))
`derivedAttributes` | object of functions | {} | object to define derived attributes (see [documentation](https://github.com/nicolaskruchten/pivottable/wiki/Derived-Attributes))
`dataClass` | function | `$.pivotUtilities.PivotData` | Constructor for the data class to be built and passed to the Renderer (should be a subclass of the default)
`filter` | function | `function(){return true;}` | called on each record, returns `false` if the record is to be excluded from the input before rendering or `true` otherwise
`sorters` | object or function | `{}` |  accessed or called with an attribute name and can return a [function which can be used as an argument to `array.sort`](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Array/sort) for output purposes. If no function is returned, the default sorting mechanism is a built-in "natural sort" implementation. Useful for sorting attributes like month names, see [example 1](http://nicolas.kruchten.com/pivottable/examples/mps_agg.html) and [example 2](http://nicolas.kruchten.com/pivottable/examples/montreal_2014.html).
`rendererOptions` | object | {} | object passed through to renderer as options
`localeStrings` | object | `en` strings | locale-specific strings for error messages (see `locale` parameter below)



##`pivotUI(input [,options [,overwrite [,locale]]])`

`pivotUI()` will draw a UI and then call `pivot()`. It will call `pivot()` every time the UI is changed via a drag'n'drop or an aggregator selection. The `options` object lets you set up the UI itself in terms of what visualization aggregators and effects are offered, and it lets you prepopulate the various options as well.

* `input` is an array of objects, an array of arrays, a function or a jQuery object referencing a table (see [documentation](https://github.com/nicolaskruchten/pivottable/wiki/Input-Formats) and examples: [array](http://nicolas.kruchten.com/pivottable/examples/simple.html), [function](http://nicolas.kruchten.com/pivottable/examples/simple_function.html), [table](http://nicolas.kruchten.com/pivottable/examples/simple_ui_from_table.html)).
* `options` is an object as described below.
* `overwrite` is a boolean defaulting to `false` which controls what happens if this function is called repeatedly on the same element. If set to true, the options object overwrites the current state of the UI. If set to false, only the input data set changes, and the state of the UI remains the same, unless this is the first call, at which point the UI will be set to the options.
* `locale` is a string defaulting to `en` which controls the *default* locale for things like number formatting and error messages. Regardless of this setting, you can still override the default aggregators (which control number formatting) and error message strings. If this is set to something other than `en` you will have to load a locale-specific 'language pack' which creates this locale object before calling `pivotUI()`. See [[Localization]] for more info.


### `options` object for `pivotUI()`

Key  | Type | Default value | Description
---- | ---- | ------------- | -----------
`rows` | array of strings | [] | attribute names to prepopulate in row area
`cols` | array of strings | [] | attribute names to prepopulate in cols area
`vals` | array of strings | [] | attribute names to prepopulate in vals area (gets passed to aggregator generating function)
`aggregators` | object of functions | (common aggregators) | dictionary of generators for aggregation functions in dropdown (see [documentation](https://github.com/nicolaskruchten/pivottable/wiki/Aggregators))
`aggregatorName` | string | first key in `aggregators` | aggregator to prepopulate in dropdown i.e. key to `aggregators` object 
`renderers` | object of functions | (various renderers) | dictionary of rendering functions (see [documentation](https://github.com/nicolaskruchten/pivottable/wiki/Renderers))
`rendererName` | string | first key in `renderers` | renderer to prepopulate in dropdown, i.e key to `renderers` object
`derivedAttributes` | object of functions | {} | defines derived attributes (see [documentation](https://github.com/nicolaskruchten/pivottable/wiki/Derived-Attributes))
`dataClass` | function | `$.pivotUtilities.PivotData` | Constructor for the data class to be built and passed to the Renderer (should be a subclass of the default)
`filter` | function | `function(){return true;}` | called on each record, returns `false` if the record is to be excluded from the input before rendering or `true` otherwise 
`inclusions` | object of arrays of strings | {} | object whose keys are attribute names and values are arrays of attribute values which denote records to include in rendering; used to prepopulate the filter menus that appear on double-click (overrides `exclusions` below)
`exclusions` | object of arrays of strings | {} | object whose keys are attribute names and values are arrays of attribute values which denote records to exclude from rendering; used to prepopulate the filter menus that appear on double-click
`hiddenAttributes` | array of strings | [] |  contains attribute names to omit from the UI
`sorters` |  object or function | `{}` |  accessed or called with an attribute name and can return a [function which can be used as an argument to `array.sort`](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Array/sort) for output purposes. If no function is returned, the default sorting mechanism is a built-in "natural sort" implementation. Useful for sorting attributes like month names, see [example 1](http://nicolas.kruchten.com/pivottable/examples/mps_agg.html) and [example 2](http://nicolas.kruchten.com/pivottable/examples/montreal_2014.html).
`onRefresh` | function | `function(){}` | called upon renderer refresh with an object representing the current UI settings (see [example](http://nicolas.kruchten.com/pivottable/examples/onrefresh.html))
`menuLimit` | integer | 50 | maximum number of values to list in the double-click menu 
`autoSortUnusedAttrs` | boolean | false | controls whether or not unused attributes are kept sorted in the UI
`unusedAttrsVertical` | boolean or integer | 85 | controls whether or not unused attributes are shown vertically instead of the default which is horizontally. true means always vertical, false means always horizontal. If set to a number (as is the default) then if the attributes' names' combined length in characters exceeds the number then the attributes will be shown vertically
`rendererOptions` | object | {} | passed through to renderer as options
`localeStrings` | object | `en` strings | locale-specific strings for UI display (see `locale` parameter below)
