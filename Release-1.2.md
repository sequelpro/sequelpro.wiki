moved to: https://github.com/sequelpro/sequelpro/projects/2

# Error Report stats for 1.1.2
Date: 2017-05-09 \
Total reports (1.1.2): 3485 (3419 valid, see below)

## Fixed in 1.2
| Desc                                                                                                       | Issue | Occ. |
|------------------------------------------------------------------------------------------------------------|-------|-----:|
| `isNSString__` … `-[SPTableStructure(SPTableStructureDelegate) tableView:objectValueForTableColumn:row:]`  | #2436 |  236 |
| `unloadedColumns not loaded!`                                                                              | #2163 |  156 |
| `-[_NSInlineData isEqualToString:]: unrecognized selector` … `-[SPDatabaseDocument setDatabases:]`         | #2699 |  110 |
| `headerToolTip` … `toolTipTimerFired`                                                                      | #2414 |   87 |
| `isEqualToString:]: unrecognized selector` … `-[SPTablesList updateTables:]`                               | #2606 |   77 |
| `-[SPTablesList updateTables:] + 544`                                                                      | #2513 |   52 |
| `was mutated while being enumerated.` … `NSPopUpButtonCell` … `NSToolbarView`                              | #2754 |   13 |
| `-[NSNull longLongValue]: unrecognized selector`                                                           | #2727 |   12 |
| `Non-Unicode event without Carbon EventRef` … `keyDown:]`                                                  | #2445 |   12 |
| `-[NSMenuItem window]: unrecognized selector`                                                              | #2733 |    7 |
| `index 18446744073709551615 beyond bounds` … `SPProcessListController sheetDidEnd:returnCode:contextInfo:` | #2779 |    4 |

Total 768 (22,5%)

## Not fixed, known
| Desc                                                                                                                   | Issue | Occ. |
|------------------------------------------------------------------------------------------------------------------------|-------|-----:|
| `-[SPTableStructure(SPTableStructureDelegate) tableView:objectValueForTableColumn:row:] + 1947`                        | #2436 |  262 |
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

Total 937 (27,4%)

## Invalid reports
| Desc                      | Issue | Occ. |
|---------------------------|-------|-----:|
| (empty)                   |       |   33 |
| `/private/var/folders/*/` | #2756 |   33 | 