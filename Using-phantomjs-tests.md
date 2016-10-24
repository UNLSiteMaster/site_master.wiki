[phantomjs](http://phantomjs.org/) is a headless browser and allows SiteMaster to run tests against a fully rendered webpage (js+css) instead of just the raw DOM tree that PHP can parse. Phantomjs tests are written in javascript. Please review the [phantomjs documentation](http://phantomjs.org/documentation/) before creating tests.

Sitemaster will run one phantomjs request for every webpage that is scanned. Each metric can add its own tests to the phantomjs request, thus reducing the number of times SiteMaster might have to hit a scanned webpage.

A typical phantomjs metric would look like this
```
metric_foler/
 - src/
  -- Metric.php
  -- Plugin.php 
 - tests/
  -- MetricDBTest.php
 - phantomjs.js.php
```

## define phantomjs tests

The `phantomjs.js.php` file is where you define the javascript that will be executed by phantomjs. It has several variable already defined which can be used while testing. Those variables include:

* `page` the phantomjs webpage object
* `metric_results` an object of results. Your tests should place results in object.
* `async_metrics` an array of metric machine names which use async tests.

The file will look something like this:

```
//Set properties in the metric_results object.

//1: Example of how to run a synchronous test
metric_results.page_title = page.evaluate(function() {
    return document.title;
});

//2. Async example
async_metrics.push('example'); //Tell sitemaster that it needs to wait for an async test (push the machine name of the metric)
page.evaluateAsync(function() {
    var phantomResults = {}; //Create a phantom results object
    phantomResults.metric = 'example'; //Set the metric name to the metric's machine name (must be the same as what was pushed to the async_metrics array)
    phantomResults.results = {}; //Create a results object
    phantomResults.results.async_page_title = document.title; //Set the data
    window.callPhantom(phantomResults); //pass back to sitemaster
});

```

Each metric can define their own tests. These tests are wrapped in a `try...catch` block to reduce the chance that one metric might prevent another metric from executing. If an exception is thrown, the results object will contain an `exception` property which is then passed back to the metric in the PHP layer.

## Access phantomjs tests
The `Metric::scan` method for your plugin is where the logic for logging marks goes. Inside this method you can access `$this->phantomjs_results` to get access to the results returned by your phantomjs tests. The results from phantomjs are converted to json, passed back to php, and decoded as an array to `$this->phantomjs_results`.

## Testing
As with everything, it is important to test your code. You can test your phantomjs code by extending the `SiteMaster\Core\DBTests\AbstractMetricDBTest` class and returning your `Plugin` class in the test's `getPlugin()` method. This will change the testing environment of SiteMaster to include just your plugin during the test's execution.

TODO: link to the metric_axe test as an example once it is complete.

## Example
TODO: Link to an example, probably the `example` plugin in the core project. This will have to wait until it is merged.

## Configuration
You can set several options via `SiteMaster\Core\Config::set()` to customize phantomjs execution

* `PATH_PHANTOMJS` - the system path to the phantomjs executable. Defaults to `phantomjs` to use the current system include path.
* `PHANTOMJS_WIDTH` - width in pixels of the phantomjs renderer, defaults to 480 (mobile)
* `PHANTOMJS_HEIGHT` - height in pixels of the phantomjs renderer, defaults to 800
* `PHANTOMJS_WAIT` - time in milliseconds to wait before executing tests, defaults to 100. Useful if you want to wait for the page to load and JS to execute before running tests. Ideally we would wait on a browser event, but phantomjs doesn't allow that.

