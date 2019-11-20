# Operator copyRows
To copy data between data sources (tables or files) use the "copyRows" operator:
```groovy
// Define existing Oracle table
def oratab = embeddedTable {
  tableName = 'test_ora'
}

// Define new inmemory H2 table
def embtab = embeddedTable {
  tableName = 'test_h2'
  field('id') { type = integerType; isKey = true }
  field('name') { length = 50; isNull = false }
  field('value') { type = doubleFieldType }

  create()
}


// Copy rows from oracle table to embedded table 
copyRows(oratab, embtab)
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
In bulk loading mode, all data will first be written to a temporary CSV file, which will then be loaded using the DBMS to receiver table.<br>

If the names or types of the fields at the source and receiver do not match, you can specify their mapping and your code for copying the field values::
```groovy
// Define new inmemory H2 table
def embtab2 = embeddedTable { table ->
  tableName = 'test_h2'
  field('table_id') { type = integerType; isKey = true }
  field('table_name') { length = 50; isNull = false }
  field('value') { type = doubleFieldType }
  field('numvalue') { type = numericFieldType; length = 12; precision = 2 }

  drop(ifExists: true)
  create()
}

copyRows(embtab , embtab2) {
  // Associate receiver field names with source
  map.table_id = 'id'
  map.table_name = 'name'

  // Fill in a field in the receiver that is not in the source
  copyRow { sourceRow, destRow ->
    assert destRow.id != null
    destRow.numvalue = BigDecimal.valueOf(sourceRow.value)
  }
}
```
P.S. Field names in the processing code must be lowercase.