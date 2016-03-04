# Overview

 * Minor features
 * Minor fixes
 * 1.2.x is likely the last release to support 10.6 and 10.7

## ToDo

* #2163 - remove debug code
* Check all open pull requests (some of them look like they should be merged in)
* check if importing with gzip compression is broken on 10.6 https://github.com/sequelpro/sequelpro/commit/faafa14b29d618a5342891214101da1bf2fbff80
* all issues flagged for the 1.2 milestone

## Done

 * Add support for the `mysql://` URL protocol (https://github.com/sequelpro/sequelpro/issues/1681)
 * When changing the type of a column, now show a description of the type
 * Export settings can now be saved/restored.
 * "Standard" connection type has been renamed to "TCP/IP"
 * User Management is now compatible with MySQL 5.7.6
 * Other enhancements and fixes