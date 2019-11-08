# Table description
To work with the database table, you need to indicate to it the connection to the DBMS and set the parameters:
```groovy
def oracon = oracleConnection {
  connectURL = 'jdbc:oracle:thin:@localhost:1521:demo'
  login = 'user'
  password = 'password'
}

oracleTable {
  useConnection oracon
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
# Table options and commands
When describing table parameters, you can specify options for creating, deleting, reading, writing, and batch loading:
```groovy
verticaTable {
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

  create()
  def csv = csv {
    useConnection csvConnection { path = '/tmp' }
    fileName = 'file1.csv'
  }
  bulkLoadCsv(csv)
  logInfo "Table1 have rows: ${countRow()}"
  truncate()

  drop()
}
```
