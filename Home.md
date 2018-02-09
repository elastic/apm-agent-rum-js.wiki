Welcome to the apm-agent-js-base wiki!


# setInitialPageLoadName
Use `window.elasticApm.setInitialPageLoadName('page name')` to set the current page name. (Call this method before 'load' event fires)


# What are the out of the box metrics tracked via RUM?

Currently we gather initial page load performance timings (latest version is called navigation timing by W3C) which includes different events in a page life cycle, events from navigation start, fetching the document, parsing the document to executing scripts and up until the load event is fired. [MDN docs](https://developer.mozilla.org/en-US/docs/Web/API/PerformanceTiming)

