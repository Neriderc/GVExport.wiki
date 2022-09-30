This page is intended to be a resource of information for developers of GVExport. It is new and not fleshed out yet.

# Panzoom

GVExport uses Panzoom for the in-browser display of the diagram. Panzoom allows this display to be scrolled and zoomed.

GVExport sets some initial settings for this. These settings are set in the javascript in the page.html file. Further settings and details can be found on the [Panzoom website here](https://anvaka.github.io/panzoom/).

# Tom-select

webtrees uses the tom-select library to display the dropdown menus. We can tap into the API to influence the dropdown used in GVExport. At the time of writing we just use this for clearing the box, [details of which can be found here](https://tom-select.js.org/docs/api/#clearoptions).
