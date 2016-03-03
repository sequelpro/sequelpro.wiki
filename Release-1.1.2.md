#Release 1.1.2

Bugfix release for 1.1.x, probably the last release compatible with 10.6 and 10.7.

## ToDo

* merge in https://github.com/sequelpro/sequelpro/commit/2b52f76ed2103bc6d458767906753814ee8ba9e1
* merge in https://github.com/sequelpro/sequelpro/commit/d8a2b9b9e2b998e9bcf8b6ede19b4442cecf5ef8
* merge in #2418
* fix #2427

## Done

* Fix an issue where Sequel Pro could randomly crash when checking connection health (#2186)
* Fix an exception that could occur when trying to view a damaged table (no id)