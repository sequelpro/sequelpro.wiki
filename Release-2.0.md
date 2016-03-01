Sequel Pro 2.0

### Schedule

Planning now. Work to begin as soon as 1.2 has shipped.

### Definite Changes

 * UI refresh to bring inline with current standards
 * MySQL connection overhaul - redesign threading architecture to reduce crashes and edge cases, update the UI to gracefully handle slow connections and lost connections (should behave similar to phpMyAdmin when a connection is dropped – UI still fully available even though connection is lost)

### Possible Changes

 * PostgreSQL support
 * Replace NSTableView with a custom view that behaves more like a spreadsheet - allow selecting individual cells/columns instead of rows
 * Refreshed Icon (perhaps replace butter with strawberries?)