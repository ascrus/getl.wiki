# Defining a CSV connection and dataset
To work with CSV files, you must also create a connection and dataset:
```groovy
def csvfile = csv {
  // Create and set connection for work
  useConnection csvConnection {
    // File storage path
    path = '/tmp'
    // Create path if missing
    createPath = true
  }

  // File name
  fileName = 'file1'

  // Add the extension "csv" to the file name
  extension = 'csv'

  // Separator of field values in a record
  fieldDelimiter = ','

  // Row record separator
  rowDelimiter = '\r\n'

  // Sets the quote character within which to enclose data
  quoteStr = '"'

  // Quote text fields that have quotation marks or line feeds
  quoteMode = quoteNormal

  // Character set (use standard Java charset names)
  encodePage = 'utf-8'

  // Compressing the file to GZ is not required
  isGzFile = false

  // The first line of the file contains the header of the field list.
  header = true

  // Adding data to the end of an existing file is not required
  append = false

  // Delete a file if it appears without rows after writing data to it
  deleteOnEmpty = true

  // Check constraints (PK/NOT NULL) during reading and writing file
  constraintsCheck = true

  // Write a file in RFC 4180 format (otherwise the file will be written in "escaping" format)
  escaped = false

  // Interpret the specified value as NULL
  nullAsValue = '!NULL!'

  // Use the specified locale to work with date and number fields
  locale = 'en-EN'

  // Use a dot delimiter to read and write numeric fields
  decimalSeparator = '.'

  // Use the specified mask for reading and writing date fields
  formatDate = 'yyyy-MM-dd'

  // Use the specified mask for reading and writing timestamp fields
  formatDateTime = 'yyyy-MM-dd HH:mm:ss.SSS'

  // Use the specified mask for reading and writing time fields
  formatTime = 'HH:mm:ss.SSS'

  // File fields
  field('id') { type = integerFieldType }
  field('name')
  field('dt') { type = dateFieldType }
}
```
If you want to work with many files of the same configuration, then their properties can be set in the connection, and not in the file itself.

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

  readOpts {
    // Read all files by given mask as "file1.{num}.csv"
    isSplit = true
  }
  writeOpts {
    // When recording, split into separate files of 1 mb in size, assigning names to files by mask "file1.{num}.csv"
    splitSize = 1000000
  }
}
```
When writing large data to files, you can specify to split when writing to portions of files of the required size. When recording portions, a 4-digit portion number will be added to the file name. You can also manage portions yourself when recording by specifying the code for "splitFile":
```groovy
csv {
  fileName = 'file1'
  extension = 'csv'

  field('id') { type = integerFieldType }
  field('name')
  field('dt') { type = dateFieldType }

  writeOpts {
    // Write a file in portions for each thousand id field values
    splitFile { row ->  (row.id as Integer).mod(1000) == 0 } 

    // A portion of the file is immediately readable after the start of writing another portion
    avaibleAfterWrite = true
  }
}
```
