If you're having trouble with the module, and your issue isn't covered on this page, then please [create an issue](https://github.com/Neriderc/GVExport/issues) with a description of the problem and what isn't working, and we will try to help.

## Older versions of webtrees

This GVExport repository tries to keep pace with the latest version of webtrees. If you're using the latest version, and are having issues, please check the [issues page](https://github.com/Neriderc/GVExport/issues) for an issue about it (and comment that you are also having the issue), or create a new issue if you can't find anything related to your issue.

If you're using an older version of webtrees 2.1, see the [releases page](https://github.com/Neriderc/GVExport/releases) for previous releases. Earlier versions may work with your version, though the most recent features will not be included.

If you're using webtrees 2.0, see [this repository](https://github.com/tillsc/GVExport) from the previous maintainer, though note that recent features are not included.

## Error about memory when generating browser preview
This error can be caused by attempting to show too many records in the browser output. Typically if you have GraphViz installed on the server, you can download another format (e.g. JPG) and it should work. If you don't have GraphViz installed on the server, you could reduce the number of records being displayed (e.g. by reducing the number of generations included), or you could download the DOT file and use software to do the generation as per [this post](https://www.webtrees.net/index.php/en/forum/4-customising/35801-display-complex-all-in-on-tree-with-gvexport?start=20#93222).

Choosing not to include URLs can also help in some cases.


## Internal Server Error 500

An internal server error could be anything, and it's best to check the logs to see what the issue is.

Past solutions include:
### Increase memory available to PHP
As per [this reply](https://github.com/Neriderc/GVExport/issues/75#issuecomment-1178886519), increase memory by editing the files:

`.etc/php7.4/php.ini`
and
`/etc/php8.1/php.ini`

To set:
`memory_limit = 512M`

You could also try not including photos.