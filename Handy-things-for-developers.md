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
Update the appropriate view with the new option. Remember the views are also loaded from the admin panel, so ensure it works in this context.

## config.php
Add a default value - if it shouldn't be set by the admin, then add it in the Settings class constructor instead.

## FormSubmission.php
In the 'load' function, retrieve the submitted value of your variable and set a value in the settings array for this.

## The place you want to use it
Don't forget to add the actual functionality based on the value of the new setting

# Laravel

## Collections

Information on handling collections is available [here](https://laravel.com/docs/10.x/collections#method-toarray).