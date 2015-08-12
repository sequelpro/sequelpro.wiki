## Naming
1.1 seems appropriate.

We can still support 10.6 at no cost with this release and probably should drop it right afterwards.
* I think we should drop 10.7 too along with 10.6. 10.8 introduced some features worth it. -- @dmoagx

## Schedule
**TODO**

| Date          | What?                                                                 |
|---------------|-----------------------------------------------------------------------|
| Done          | ~~Feature lockdown~~                                                  |
| Done          | beta release, request translators to update stuff                     |
| ASAP          | manually apply patch from MAMP developer (ref email to Abhi 2015-05-14|
| Done 06.06.15 | release candidate with translations and any bug fixes                 |
| max. 26.06.15 | Wait for DE, JP, RU, SE, ES, PT, FR translations to be complete       |
|               | RC2 with bugfixes                                                     |
| +2 weeks      | Release (if RC goes well)                                             |
|               | Notify Andreas at MAMP that we've released the update                 |

## Who does what?
| What?                                                       | Who?              |
|-------------------------------------------------------------|-------------------|
| Official build                                              |                   |
| Pinging translators                                         | Max               |
| Beta/RC/Release PR (Twitter, Website, Version Update sites) | Abhi (And Matt?)  |

## Main "Selling Points"
* 10.10 Compatibility
* Last release to support 10.6, 10.7
* Improved Stability (?)
* Tab Colors (rather basic though)
* Hi DPI/Retina screen support

## Open Issues
* ~~\#1857: The conflicting keyboard combination needs to be changed before release~~ _Fixed_
* ~~\#1876: Editing a field in HEX mode will cause data loss!~~ _Issue moved back by disabling editing in Hex mode._
* Bugs labeled with [OSXVersion-10.10](https://github.com/sequelpro/sequelpro/labels/OSXVersion-10.10)
  * \#1970: Code signature
  * ~~Half-broken localization~~ _Fixed._
* Bugs marked with [milestone 1.1](https://github.com/sequelpro/sequelpro/milestones/1.1)
  * I'd say we can move those to the next release /dmoagx
* ~~Gather changelog~~ _Complete_

## Changelog

Based on 0d0f362d2e906b6b4cdf7e23ba2155a2afcce440

### New Features

* Favorites can now have a color (eg, RED for production databases)
* Updated **mysql client libraries** to **5.5.42**
  * Can now use **SHA-256** client certificates with TLS connections (#2071)
  * **SSL2.0/3.0** connections are no longer supported, upgrade to TLS.
  * Preferred cipher suites can now be configured in Preferences. 
* `utf8mb4` can now be selected as connection encoding
  * `utf8mb4` is now also put at the top of charset lists (along with `utf8`)
* Emoji are now correctly supported in the query editor 🎉 (#2044)
* The table list context menu now allows opening tables in new Windows when holding down the Option key (#2015)
* There is now a fast, keyboard based way to switch between databases (Menu: Database > Go to Database…) (#1857)
* Added an option to disable backticks when doing code completion (#764)
* The selected database can now be shown in the Query Console (#1938)
* The name of the connection favorite can now be used as an export filename token
* Added basic support for MySQLs reworked DATETIME time in 5.6.5+ (#1867)
* Added support for TLS/SSL over SSH forwarding.
* Added support for sorting columns in custom query results (Thanks to @miroslav)
* Binary columns can now optionally be displayed in HEX encoding
* Added support for fractional seconds (MySQL 5.6.3+) (#1515)

### Improvements

* Favorite groups can now be exported and imported again
* Improved support for HiDPI (Retina) screens
* Updated look for OS X Yosemite 10.10
  * Fixed the cog menus positioning being off
* Columns to show/hide in Structure view can now be picked by ctrl-clicking on the table header
* Preferences will now display a little help text regarding Growl and Notification Center
* Updated **Growl** framework to **2.0.1**
* Background Threads will now show their purpose in Xcode, spindump and crash reports
* The pagination popover will now use the native OS feature on OS X 10.7+
* Disabled OS X' (not so) "smart quotes" in the Bundle Editor (Thanks to @uxp)
* ctrl+H (Help for MySQL keyword) can now be reassigned like any other command (#1974)
* Performance and memory improvements (especially for data loading)
* Disabled some unsupported UI functions when the CSV storage engine is being used. (#1546)
* Added yet another option to disable the field editor mode for those accidentally triggering it (#1579)
* SQL files opened with Sequel Pro can now be saved back to disk again (#1805, #1011)
* The arrow button to follow a foreign key relation is now disabled on NULL values (#1790)

### Fixes

* Disable "smart" substitutions for field editor sheet (fixes #2154)
* Fix an issue where Sequel Pro added a NUL byte to the end of every query (fixes #2184)
* Fix an issue where LIKE filters were changed to BINARY if reloading a table via cmd+R (fixes #2179)
* Fix an exception when trying to remove a query favorite via its context menu (fixes #2161)
* Fix a rare exception when opening a session via "Open Recent"
* Fix an exception when trying to sort favorites by "host" or "type" while groups are present (fixes #2151)
* Fix a crash when the database popup was removed from the toolbar (fixes #2147)
* Fix an exception when no database was selected and the user tried to export a query result with the "database" file name token (fixes #2145)
* Fix a crash when displaying the server process list (fixes #2114)
* Fix a popular exception when a user tried to edit a field with a lost connection and then chose "disconnect" when Sequel Pro asks to reconnect (fixes #2137)
* Fixed a rare crash when SSH connections failed (caused by a race condition) (fixes #2132)
* Fixed an issue with resetting auto_increment to a value > 1000 (#2130)
* Fixed a data corruption issue when editing custom query results and certain conditions were met (#2113)
* Fixed helpful messages for FK creation errors no longer being shown for MySQL 5.5+
* Fixed an issue where copying text from the query console could result in an exception in some scenarios (#2111)
* Fixed tooltips being placed on the wrong screen in some multi-monitor setups
* Fixed a case where Sequel Pro was not able to handle invalid characters for the selected charset (#1207) (Thanks to @liuteng)
* Partly fixed an issue where the SSH inputs might be cut off on the connect screen
* Fixed some runtime console warnings which were caused by changing the interface files 
* SSH Forwarding did not work with **OpenSSH 6.7** and newer (#2050) (Thanks to @chn42)
* Fixed a crash when selecting an SSH key (#2042)
* Fixed a crash related to "Display binary data as hex" and closed tabs
* Fixed an issue with escaped mirrored snippets in Query Favorites (#2049)
* Fixed a minor UI issue when cancelling an SSH connection attempt
* Fixed Import not working for new users on OS X 10.6
* Fixed some cases where the UI was updated from a background thread
* Fixed the CSV field mapping dialog being horribly slow on 10.10 for some users (#2025)
* Fixed a crash that could happen when selecting "Overwrite existing files" (#2010)
* Fixed an issue where changing the query favorties/history would cause an UI inconsitency when the list was filtered before (#2040)
* Updated some outdated URLs to our website
* Fixed the pagination popover on older versions of OS X.
* Changed some width calculations in split views that caused a `...left the subview frames in an inconsistent state:` console warning
* Fixed a crash when closing the User Manager (#1961)
* Fixed an issue where duplicating a database would cause fields with value `0` and `auto_increment` set to be assigned a new id (#1978)
* Fixed import of bzip2 compressed files (issue introduced after 1.0.2 release) (#1983)
* Fixed an issue for SSH users who have configured the `ControlMaster` feature (Thanks to @schmurfy) 
* Fixed an exception on export if certain conditions where met (#1968)
* Quickly switching between tables would cause a "Query execution was interrupted" for some users (#1902)
* Importing new Bundles by opening them in Finder or dragging them onto the Sequel Pro icon was broken (issue introduced after 1.0.2 release) (#1909)
* Fixed an issue where CSV imports could not be started if a zero-length field was set to not be imported
* Fixed a multithreading issue that could cause crashes when loading table data (#1884)
* Fixed an issue where the Relations view would display outdated data (#1591)
* Relations across database boundaries were displayed wrong (#1369)
* Fixed an issue where SQL exports might cause invalid SQL if database contents changed during export (#1726)
* Fixed a possible exception related to the display of line numbers in the query editor
* Fixed an exception related to tabbing through fields in Structure view
* Fixed some possible exceptions when adding new fields to a table
* Fixed an exception on 10.6 when clicking on a certain point in the table list
* Fixed an issue with row counts when reloading tables (#1789,#1788,#1787)
* Fixed a hang when there was a query error (#1783)
* Fixed an issue with graphic artifacts on certain graphic cards and reduced CPU usage along the way (#1678)
* Fixed hangs when adding columns to large tables after the table has been viewed already (#1710)

### More

* Field Editor now uses the newer "find bar" instead of the "find panel" on supported OS X versions (#2148)
* Allow to select a custom SSH binary (which we totally do **not** support, but hey, a feature is a feature) (#2083)
* General code refactoring
  * Unified some duplicate code
  * Replaced some "magic numbers" in code with constants
  * Replaced NSArray/NSDictionary initialization and access with the ObjC literal syntax where safely possible
  * Replaced boxed integers, bools with ObjC literals
  * Updated some code to use `NS_ENUM`
  * Fixed lots of clang compiler warnings
* Updated copyrights to 2015
* Removed use of an Apple private API method, blocking App Store compatibility (Thanks to @origsun)
* Updated the Xcode project to use the 10.8 SDK
* Fixed runtime and compiletime warnings due to deprecated functions
* Fixed some memory management issues
* Internal changes due to the migration to git and GitHub
* Updated handling of several "Save" dialogs to newer OS X SDK


Last release was 1.0.2 based on commit [989c0912635c811cc77298f415366237a7c7311d](https://github.com/sequelpro/sequelpro/tree/release-1.0.2)