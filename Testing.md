I'm starting to put together automated testing, and will eventually publish the code and development environment setup steps.

The following things are covered by automated testing:

- Browser update works after a reset of settings (reset admin settings and then reset in GVE)
- All diagram types (Simple, Decorated, Combined) generate output without errors
- Downloads work
- Photos are displayed in diagram if enabled
- Translations are working
- Download of PDF, SVG, PNG, JPG working
- Saving control panel settings works
- Person select works
- Saving user settings works (logged in and logged out)
- Reset user settings works
- Uploading settings file works
- Saving a named version of settings and loading this
- Help modals all display a message

These tests are not yet covered by automated testing, but should be added:
- Test that items can be added to clippings cart and diagram will display these