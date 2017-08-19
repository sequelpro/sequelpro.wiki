moved to: https://github.com/sequelpro/sequelpro/projects/2

# Change Log
* Reduced the number of crashes by 25% (#2163, #2414, #2436, #2445, #2513, #2606, #2699, #2727, #2733, #2754, #2779) 
* Window style has been updated to include connection colors even if the tab bar is hidden (#346)
* Added the ability to add table relations on MySQL < 5 (#530)
* Changed CSV export defaults to be compatible with Excel and Numbers (#979)
* Made it possible to reassign the keyboard shortcut of "Select active query" (^Y) (#1215)
* Updated some icons for Retina displays (#1432)
* Sequel Pro wrongly allowed only a single digit input in fields defined as `INT(1)` (e.g.) (#1468)
* `mysql://` URLs can now be opened with Sequel Pro (#1681)
* "Standard" on the connect screen is now called "TCP/IP" to be more sensical (#1739)
* On OS X 10.8+ when using the UX nightmare that is disappearing scrollbars it was sometimes not possible to access the checkboxed in the SQL export dialog (#1757)
* The User Manager now allows to configure user names with > 16 characters (requires MySQL 5.7+ or MariaDB) (#1886)
* Navigating foreign key relationships was broken for binary fields (#2098)
* There is now a visual indication when picking charset/collation to hint at what is the default for server/db/table/charset (#2237) 
* The way in which Sequel Pro created the SSH command line call was flawed (#2273)
* The input field to edit the table comment could become hidden completely, causing some confusion to users. This is no longer possible (#2285)
* Added support for fractional seconds on `CURRENT_TIMESTAMP` in the default and on update fields of the table structure (#2315)
* Some single line input fields still allowed multi line input, confusing users (#2325)
* The display of the table's auto increment value confused decimal and thousand separators, resulting in wrong values (#2336)
* Go to database: The view did not follow the selection when navigating using the arrow keys (#2343)
* Go to database: Exact matches will be preferred now and searching only for consecutive characters (quote the string) has been added (#2344) 
* When importing CSVs and the first line contained "NULL" as column value and the import was to a new table Sequel Pro would display an Exception (#2375)
* When trying to duplicate a database with corrupt tables an exception would be thrown (#2413)
* User Manager: Setting user passwords on MySQL 5.7.6+ was broken
* Security: When using `LIBMYSQL_ENABLE_CLEARTEXT_PLUGIN` Sequel Pro will no longer fill in saved passwords from Keychain (#2437)
* Some buttons would become misplaced on some versions of OS X (#2453, #2735)
* Sequel Pro used the wrong system default font on 10.11+ for table content view (#2457)
* When using the table filter box selecting a table via the up/down arrow keys is now possible (#2468)
* Fixed a logic error that prevented table rows from doing copy and paste via drag and drop (#2470)
* A bug in URL handling prevented Bundle command "Open with > Microsoft Excel" to work (#2482)
* CSV export did fail to quote a column header, if the column data type was numeric (#2489)
* 🔒 If SSL/TLS is enabled in the connection dialog, but the server does not support SSL/TLS connections the connection attempt will now fail instead of going ahead anyway (was an issue in `libmysql`) (#2499)
* Custom Filters: Checking and then unchecking "Suppress leading <field> placeholder" would result in a broken filter (#2511)
* Changed the way Sequel Pro fetches the server's version number to be more resilient (esp. with some MySQL forks) (#2529)
* User Manager: Sequel Pro limited password input to 41 characters (#2601)
* Some variants of the app icon were broken, resulting in a slight background around the icon on some screens (#2623)
* "Display binary data as hex" did not work for all binary column types (#2629)
* When connecting to Sphinx 2.2.11+ Sequel Pro would crash with a stack overflow because a required internal query failed (#2653)
* SQL Export: When selecting "New INSERT every 1 row" the created SQL would be invalid (#2671)
* OS X 10.11+ did hide the option to show hidden files when picking SSH/SSL keys by default (#2673)
* When moving the text cursor in the field editor sheet, Sequel Pro would assume the actual content changed, later resulting in a "No rows have been written" error message (#2688)
* Sequel Pro would crash when connecting to MySQL 8.0 because some MySQL tables were changed to use `utf8_bin` collation (#2699)
* Sequel Pro erroneously required a column length for `FULLTEXT` indexes (#2705)
* When editing table content values with > 255 characters inline they would be truncated (#2711)
* The "Table Info"/"Activities" pane (bottom left of window) got stuck on "Activities" (#2732)
* Fixed an exception when trying to remove custom content filters via the context menu (#2733) 
* It was possible to change the selected table after confirming to delete a table, causing the wrong table to be removed (#2742)
* Sequel Pro failed to parse `SHOW CREATE TABLE` statements for partitioned tables (#2761)
* When trying to save an invalid column value a second time, Sequel Pro would seemingly accept the input, but never send the UPDATE to the server (#2765)
* Process List: When killing a running query the selected query could change between asking for confirmation and executing the kill, therefore resulting in an exception or even the wrong query being killed (#2779)
* Some MySQL fork(s) returned `NULL` for table comment (whereas MySQL specifies the table comment as `NOT NULL`) causing an exception in Sequel Pro (#2791)
* When deleting an index that was being used by a foreign key, Sequel Pro did not give a proper explanation why both would have to be deleted. Sequel Pro also failed to correctly identified the related index when using compound indexes (#2811)
* When ending a field edit by pressing cmd+R (reload) and the save operation failed with an error the UI would become stuck (#2816)
* It may have not been possible to connect to some servers with SSL/TLS because of a mismatch in supported ciphers (#2854)
* The message showing the custom query execution time has been rewritten to better reflect what it means (part of #264)
* Added default socket locations for MariaDB from Macports (thanks to Sebastian Volland)
* Fixed some issues when using Sequel Pro with MySQL 5.8 (thanks to Martin Kovachev) (#2606)
* User Manager: When changing user permissions Sequel Pro will now only apply the changes instead of recreating the permissions (part of #2229)
* Updated copyright years (thanks to James Brooks)
* Made the detection of `max_allowed_packet` server variable more robust (issue with some MySQL forks)
* SSH connections with passwords will not work when Sequel Pro was launched from Terminal. A warning about that will be shown now
* Added support for JSON column type (MySQL 5.7+) (#2199)
* Fixed a typo in exported process list (thanks to Quentin Mazars-Simon)
* Updated Crash Reporter to use HTTPS (#2524)
* Made the "Duplicate connection tab" feature more prominent (#2708)
* Reduced the number of server roundtrips where it did not make sense to do them (#2306)
* Improved performance for Bundle commands when having selected a database with lots of objects
* When renaming or duplicating a database, Sequel Pro will now warn if it contains objects that are currently not supported by Sequel Pro (#1235)
* Allow copying lines from Query Console by using drag and drop (part of #2749)
* Some columns in Query Console can now be shown/hidden by right-clicking on the table header
* Encrypted session files did not work on 10.6
* Added support for showing import progress with BZ2 compressed files (thanks to Facundo Carreiro) (#2776)
* Added the ability to edit and copy fields displayed as hex strings (thanks to Michael Heins) (#2795,#2807)
* NULL values in columns with "Display Binary as Hex" enabled were highlighted in the wrong color
* Updated `libmysqlclient` from 5.5.42 to 5.5.56
* MariaDB 10.2.1+: When using `CHECK` constrains Sequel Pro would throw an exception (part of #2814)
* Added a little popup explaining the data type's characteristics when choosing a column type

# Error Report stats for 1.1.2
Date: 2017-05-09 \
Total reports (1.1.2): 3485 (3419 valid, see below)

## Fixed in 1.2
| Desc                                                                                                       | Issue | Occ. |
|------------------------------------------------------------------------------------------------------------|-------|-----:|
| `-[SPTableStructure(SPTableStructureDelegate) tableView:objectValueForTableColumn:row:] + 1947`            | #2436 |  262 |
| `unloadedColumns not loaded!`                                                                              | #2163 |  156 |
| `-[_NSInlineData isEqualToString:]: unrecognized selector` … `-[SPDatabaseDocument setDatabases:]`         | #2699 |  110 |
| `headerToolTip` … `toolTipTimerFired`                                                                      | #2414 |   87 |
| `isEqualToString:]: unrecognized selector` … `-[SPTablesList updateTables:]`                               | #2606 |   77 |
| `-[SPTablesList updateTables:] + 544`                                                                      | #2513 |   52 |
| `was mutated while being enumerated.` … `-[SPDataImport importCSVFile:] + 7066`                            |     - |   37 |
| `was mutated while being enumerated.` … `NSPopUpButtonCell` … `NSToolbarView`                              | #2754 |   13 |
| `-[NSNull longLongValue]: unrecognized selector`                                                           | #2727 |   12 |
| `Non-Unicode event without Carbon EventRef` … `keyDown:]`                                                  | #2445 |   12 |
| `-[NSMenuItem window]: unrecognized selector`                                                              | #2733 |    7 |
| `index 18446744073709551615 beyond bounds` … `SPProcessListController sheetDidEnd:returnCode:contextInfo:` | #2779 |    4 |

Total 831 (24,3%)

## Not fixed, known
| Desc                                                                                                                   | Issue | Occ. |
|------------------------------------------------------------------------------------------------------------------------|-------|-----:|
| ` at 0x0000000000000338`                                                                                               | #2258 |  150 |
| `Requested storage ` … ` beyond bounds` … `-[SPMySQLStreamingResultStore `                                             | #2726 |  108 |
| `Invalid parameter not satisfying: aString != nil` … `-[SPCustomQuery queryFavoritesHaveBeenUpdated:]`                 | #2266 |   74 |
| ` closeEditSheet:]: unrecognized selector`                                                                             | #2460 |   67 |
| `_isSearchingAsynchronousDocument]: unrecognized selector`                                                             | #2492 |   52 |
| `NSRangeException` … `-[NSTableView _endMyEditing]` … `-[SPTableContent removeRowSheetDidEnd:returnCode:contextInfo:]` | #2768 |   51 |
| `NSRangeException` … `-[SPTableContent removeRowSheetDidEnd:returnCode:contextInfo:]`                                  | #2768 |   51 |
| `Calling -[SPDatabaseDocument dealloc] from a background thread is not supported!`                                     | #2431 |   31 |
| `at 0x0000000000000350` … `Crashed:: SPConnectionController cancellation background disconnect`                        | #2417 |   26 |
| `-[SPTableContent loadTableValues]` … `-[SPTableContent loadTableValues]`                                              | #2734 |   19 |
| `ICU regular expression error #66321, U_REGEX_STACK_OVERFLOW` … `-[SPCustomQuery tableView:didClickTableColumn:]`      | #2767 |   13 |
| `ICU regular expression error #66321, U_REGEX_STACK_OVERFLOW` … `-[SPCustomQuery queryRangeAtPosition:lookBehind:]`    | #2766 |   12 |
| `Crashed` … `-[SPHistoryController restoreViewStates]`                                                                 | #2718 |   11 |
| `initWithString:]: nil argument` … `-[SPDatabaseDocument setConnection:]`                                              | #2769 |   10 |

Total 675 (19,7%)

## Invalid reports
| Desc                      | Issue | Occ. |
|---------------------------|-------|-----:|
| (empty)                   |       |   33 |
| `/private/var/folders/*/` | #2756 |   33 | 