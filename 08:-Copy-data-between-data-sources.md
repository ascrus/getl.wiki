# Operator copyRows
To copy data between data sources (tables or files) use the "copyRows" operator:
```groovy
// Define existing inmemory H2 table
def embtab = embeddedTable {
  tableName = 'test_h2'
}

// Define existing Oracle table
def oratab = embeddedTable {
  tableName = 'test_ora'
}

// Copy rows from embedded table to oracle table
copyRows(embtab, oratab)
```
When copying data to a file, you can specify that it inherits the source structure:
```groovy
// Define temporary csv file
def csvfile = csvTemp {
  fileName = 'test_csv'
}

// Copy rows from oracle table to temporary csv file
copyRows(oratab, csvfile) {
  inheritFields = true
}
```
If the data receiver supports bulk file loading, you can specify to use it:
```groovy
// Copy rows from oracle table to h2 table
copyRows(oratab, embtab) {
  // // Perform all operations for receiver within a single transaction
  autoTran = true

  // Clean the receiver h2 table before starting copying
  clear = true

  // Enable bulk file load mode
  bulkLoad = true
}
```
In bulk loading mode, all data will first be written to a temporary CSV file, which will then be loaded using the DBMS to receiver table.