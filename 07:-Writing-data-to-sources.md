# Operator rowsTo
To write data to the specified source (table or file), use the "rowTo" operator:
```groovy
// Define inmemory H2 table
def tab = embeddedTable {
  tableName = 'test'
  field('id') { type = integerFieldType; isKey = true }
  field('name') { length = 50; isNull = false }
  field('dt') { type = datetimeFieldType; isNull = false }
  field('value') { type = numericFieldType; length = 12; precision = 2 }

  create()
}

// Write rows to table
rowsTo(tab) {
  // Perform all operations within a single transaction
  autoTrun = true

  // Write to table for specified code that will generate the rows
  writeRow { writer -> // Data writer
    (1..99).each { num -> // Cycle from 1 to 99
      // Set row data
      def row = [:] 
      row.id = num
      row.name = "Name $num"
      row.dt = new Date()
      row.value = num + num / 100

      // Add row to table
      writer row 
    }
  }
}
```
P.S. Field names in the processing code must be lowercase.<br>

If the data receiver supports bulk file loading, you can specify to use it:
```groovy
// Write rows to table
rowsTo(tab) {
  // Perform all operations within a single transaction
  autoTrun = true

  // Perform a full table cleanup before writing
  clear = true

  // Enable bulk file load mode
  bulkLoad = true

  // Write to table for specified code that will generate the rows
  writeRow { writer -> // Data writer
    (1..99).each { num -> // Cycle from 1 to 99
      // Set row data
      def row = [:] 
      row.id = num
      row.name = "Name $num"
      row.dt = new Date()
      row.value = num + num / 100

      // Add row to table
      writer row 
    }
  }
}
```
In bulk loading mode, all data will first be written to a temporary CSV file, which will then be loaded using the DBMS.