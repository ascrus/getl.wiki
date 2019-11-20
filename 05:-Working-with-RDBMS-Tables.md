# Table description
To work with the database table, you need to indicate to it the connection to the DBMS and set the parameters:
```groovy
def oracon = oracleConnection {
  connectURL = 'jdbc:oracle:thin:@localhost:1521:demo'
  login = 'user'
  password = 'password'
}

oracleTable {
  useConnection oracon // set connection to "oracon"
  schemaName = 'demo'
  tableName = 'table1'
}
```

# Getting a list of fields
If the table exists in the database, then when working with it a list of its fields will be automatically received. If you need to explicitly get a list of fields, then use the "retrieveFields" method:
```groovy
def oratab = oracleTable {
  useConnection oracon
  schemaName = 'demo'
  tableName = 'table1'
  assert field.size() == 0
  retrieveFields()
  assert field.size() > 0
}
```

# Checking the availability of a table in the database
Method "exists" allows you to check whether the specified table exists in the database
```groovy
oratab.with {
  if (!exists) logWarning("Table ${fullNameDataset()} not define in database!")
}
```

# Creating a table in the database
If the table is not in the database and you need to create it, you can explicitly describe the fields and call the creation of the table:
```groovy
oratab.with {
  field('id') { type = integerFieldType; isKey = true }
  field('name') { type = stringFieldType; length = 50; isNull = false }
  assert !exists
  create()
  assert exists
}
```

# Removing a table from the database
Method "drop" allows you to remove a table in the database:
```groovy
oratab.with {
  assert exists
  drop()
  assert !exists
}
```

# Full table cleanup
Method "truncate" deletes all records in the table. By default, operator "DELETE FROM table" is called, parameter "truncate: true" can be passed so that cleaning is performed by operator "TRUNCATE TABLE table":
```groovy
oratab.with {
  truncate(truncate: true)
  assert countRow() == 0
}
```

# Table options
When describing table parameters, you can specify options for creating, reading, writing, and bulk loading:
```groovy
def vertable = verticaTable {
  useConnection verticaConnection {
    connectHost = 'localhost'
    connectDatabase = 'demo'
    login = 'user'
    password = 'password'
  }

  schemaName = 'demo'
  tableName = 'table1'

  field('id') { type = integerFieldType; isKey = true }
  field('name') { type = stringFieldType; lenth = 100; isNull = false }
  field('dt') { type = dateFieldType; isNull = false }

  createOpts {
    orderBy = ['dt', 'id']
    segmentedBy = 'hash(id) all nodes'
    partitionBy = 'dt'
    ifNotExists = true
  }

  dropOpts {
    ifExists = true
  }

  readOpts {
    label = 'my query hint'
  }

  writeOpts {
    direct = 'AUTO'
  }

  bulkLoadOpts {
    compressed = 'GZIP'
    loadMethod = 'DIRECT'
    enforceLenth = true
  }
}
```

# Bulk load files to a table
For DBMS H2 database, Hadoop Hive and Microfocus Vertica, batch loading from CSV files to the table is supported. To do this, you need to call the "bulkLoadCsv" command, passing it the object "csv" parameter, which sets the file name, its parsing parameters and indicates the file storage path in the connection. If instead of a single file you want to load by mask or list of files, then you should use the "files" option:
```groovy
def csv = csv {
  useConnection csvConnection { path = '/tmp/csv' }
  fileName = 'data1.csv'
}

vertable.with {
  // Load single file
  bulkLoadCsv(csv)

  // Load list of files
  bulkLoadCsv(csv) {
    files = ['data1.csv', 'data2.csv']
  }

  // Load files by simple mask where all the files are loaded in one command and not one file (only for Hive and Vertica tables)
  bulkLoadCsv(csv) {
    files = 'data*.csv'
    loadAsPackage = true
  }

  // Load files by advanced mask where the loading order is determined by sorting by the macro field "num"
  bulkLoadCsv(csv) {
    files = main.filePath { 
      mask = 'data{num}.csv'
      variable('num') { type = integerFieldType }
    }
    orderProcess = ['num']

    // Custom code before file load 
    beforeBulkLoadFile { println 'before: ' + it }

    // Custom code after file load 
    afterBulkLoadFile { println 'after: ' + it }
  }
}
```
