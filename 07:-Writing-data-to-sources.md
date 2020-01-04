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

# Operator rowsToMany
To write data to several specified sources (tables or files), use the "rowToMany" operator:
```groovy
// Define inmemory H2 master table
def tabMaster = embeddedTable {
  tableName = 'test_master'
  field('id') { type = integerFieldType; isKey = true }
  field('name') { length = 50; isNull = false }
  create()
}

// Define inmemory H2 detail table
def tabDetail = embeddedTable {
  tableName = 'test_detail'
  field('master_id') { type = integerFieldType; isKey = true }
  field('dt') { type = datetimeFieldType; isKey = true }
  field('value') { type = numericFieldType; length = 12; precision = 2 }
  create()
}

// Write rows to tables
rowsToMany(master: tabMaster, detail: tabDetail) {
  // Write to tables for specified code that will generate the rows
  writeRow { writer -> // Data writer
    (1..99).each { num -> // Cycle from 1 to 99
      // Set row data
      def master_row = [:] 
      master_row .id = num
      master_row .name = "Name $num"

      // Add row to master
      writer 'master', master_row 

      (1..10).each { // Cycle from 1 to 10
        def detail_row = [:]
        detail_row.master_id = num
        detail_row.dt = new Date()
        detail_row.value = num + num / 100

        // Add row to detail
        writer 'detail', detail_row 
      }
    }
  }
}
```
P.S. Field names in the processing code must be lowercase.<br>
