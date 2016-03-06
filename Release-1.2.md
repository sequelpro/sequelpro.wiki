# Overview

 * Minor features
 * Minor fixes
 * 1.2.x is likely the last release to support 10.6 and 10.7

## ToDo

* #2163 - remove debug code (we may need to leave the debug code on `master` but move from 1.2.x branch)
* Check all open pull requests (some of them look like they should be merged in)
* check if importing with gzip compression is working on 10.6 after it was broken attempting to fix https://github.com/sequelpro/sequelpro/issues/1972
* all issues flagged for the 1.2 milestone

## Done

 * Can now type `UUID()` when editing a value to generate one
 * Add support for the `mysql://` URL protocol (https://github.com/sequelpro/sequelpro/issues/1681)
 * When changing the type of a column, now show a description of the type
 * Export settings can now be saved/restored.
 * "Standard" connection type has been renamed to "TCP/IP"
 * User Management is now compatible with MySQL 5.7.6
 * Other enhancements and fixes