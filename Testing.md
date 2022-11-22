This page will be updated with things we need to check before a release. We will add things to this list as they come up. I'm starting to put together automated testing, and will eventually publish the code and development environment setup steps.

Before a release, we should check the following things:

- Browser update works after a reset of settings (reset admin settings and then reset in GVE) *
- All diagram types (Simple, Decorated, Combined) generate output without errors \*
- Downloads work with Graphviz and without \# 
- Photos are displayed in diagram if enabled \*
- Translations are working \*
- Version updated in module.php
- Updated changelog.txt
- Check wiki is up to date
- Publish release and then update latest-version.txt 

\* Covered by automated testing

\# Partially covered by automated testing 