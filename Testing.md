I'm starting to put together automated testing, and will eventually publish the code and development environment setup steps.

The following things are covered by automated testing:

- Browser update works after a reset of settings (reset admin settings and then reset in GVE)
- All diagram types (Simple, Decorated, Combined) generate output without errors
- Downloads work with Graphviz and without \* 
- Photos are displayed in diagram if enabled
- Translations are working
- Download of PDF, SVG, PNG, JPG working

\* Currently tests run on dev environment which may or may not have GraphViz installed at any point in time.

These tests are not yet covered by automated testing, but should be added:
- Test that items can be added to clippings cart and diagram will display these