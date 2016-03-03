#Release 1.1.2

Bugfix release for 1.1.x

## ToDo

* merge in #2418 (cannot fix, postponed to 1.2)
* fix #2427 (cannot fix, postponed to 1.2)

## Done

* Fix an issue where Sequel Pro could randomly crash when checking connection health (#2186)
* Fix an exception that could occur when trying to view a damaged table (no id)
* Fix an issue (affecting mostly Russian & Asian users) where Sequel Pro would error if the mysql server truncated a column name (#2150, #2173)