# Defining a CSV connection and dataset
To work with CSV files, you must also create a connection and dataset:
```groovy
def csvfile = csv {
  useConnection csvConnection {
    path = '/tmp'
    createPath = true
    extension = 'csv'
  }
  fileName = 'file1'
  fieldDelimiter = ','
  encodePage = 'utf-8'

  field('id') { type = integerFieldType }
  field('name')
  field('dt') { type = dateFieldType }
}
```
# Using temporary CSV files
Temporary files allow you to work with intermediate results and will be automatically deleted at the end of the application. Such files do not need to set a connection and file name, they will be placed along the path of storing temporary files in the OS:
```groovy
def tempfile = csvTemp {
  fileName = 'file1'

  field('id') { type = integerFieldType }
  field('name')
  field('dt') { type = dateFieldType }
}
```
# Creating files with a similar structure to another source
You can simply copy the list of fields between different data sets:
```groovy
def mstable = mssql {
  tableName = 'table1'
  field('id') { type = bigintFieldType; isKey = true }
}

def csvfile = csv {
  fileName = 'file1.csv'
  field = mstable.field
}
```
You can create a description of the new CSV file based on the source:
```groovy
def mstable = mssql {
  tableName = 'table1'
  field('id') { type = bigintFieldType; isKey = true }
}
csvfile = csvWithDataset(mstable) {
  fileName = 'file1.csv'
}
tempfile = csvTempWithDataset(mstable) {
  fileName = 'file1.csv'
}
```

# CSV file options
For files, you can set read and write options:
```groovy
csv {
  fileName = 'file1'
  extension = 'csv'
  isGzFile = true

  readOpts {
    isSplit = true
  }
  writeOpts {
    splitSize = 1000000
  }
}
```