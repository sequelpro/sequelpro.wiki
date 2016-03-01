Sequel Pro 2.0

### Schedule

Planning now. Work to begin after 1.2 has shipped.

### Definite Changes

 * UI refresh to bring inline with current standards
 * MySQL connection overhaul - redesign threading architecture to reduce crashes and edge cases, update the UI to gracefully handle slow connections and lost connections (should behave similar to phpMyAdmin when a connection is dropped – UI still fully available even though connection is lost)

### Possible Changes

 * PostgreSQL support
 * Replace NSTableView with a custom view that behaves more like a spreadsheet - allow selecting individual cells/columns instead of rows
 * Ability to compare table structure/data between two databases (perhaps a specially designed export format that can be opened in FileMerge?)
 * Ability to sync two databases.
 * Refreshed Icon (perhaps replace butter with berries?)