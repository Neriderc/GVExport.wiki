This page is intended to be a resource of information for developers of GVExport. It is new and not fleshed out yet.

# Panzoom

GVExport uses Panzoom for the in-browser display of the diagram. Panzoom allows this display to be scrolled and zoomed.

GVExport sets some initial settings for this. These settings are set in the javascript in the page.html file. Further settings and details can be found on the [Panzoom website here](https://anvaka.github.io/panzoom/).

# Tom-select

webtrees uses the tom-select library to display the dropdown menus. We can tap into the API to influence the dropdown used in GVExport. At the time of writing we just use this for clearing the box, [details of which can be found here](https://tom-select.js.org/docs/api/#clearoptions).

# jsPDF

GVExport uses [jsPDF](https://github.com/parallax/jsPDF) for the client-side PDF output. [Documentation is available here](https://raw.githack.com/MrRio/jsPDF/master/docs/index.html).
# Adding an option

GVExport has a few places where options sit. This section is a reminder of the places that need to be updated when adding an option to the UI.

## The UI itself
Update page.html with your new option.

## config.php
Add a default value in the $GVE_CONFIG array.

## module.php
In the createGraphVizDump function, retrieve the submitted value of your variable and set a value in the dot class for this.

## functionsAdmin.php
In the getAdminSettings function, set a default starting value.

## functions_dot.php
Add a default value in the dot class (__construct)

## settings.phtml
Add the new option to the admin page to allow admin to set a default value
