# Operator eachRow
To read rows, sources have the "eachRow" operator:
```groovy
def psqlTable = postgresqlTable { 
  tableName = 'test' 
  readOpts {
    where = 'id BETWEEB 10 AND 20'
    order = ['id']
  }

  eachRow { row ->
    assert row.id >= 10 && row.id <= 20
  }
}
```
P.S. For tables in section "readOpts" you can specify the filtering, sorting and hints that will be used when reading rows from the table.

```groovy
def csvFile = csv {
  useConnection csvConnection { path = '/tmp' }
  fileName = 'data'
  extension = 'csv'
  readOpts { 
    isSplit = true 
    filter { proc_row -> (proc_row .id >= 10 && proc_row .id <= 20) }
  }

  eachRow { row ->
    assert row.id >= 10 && row.id <= 20
  }
```
P.S. For files in section "readOpts" you can specify the filtering and that the data is divided into portions of files. In this case, all files will be processed by the mask "data.XXXX.csv", where where "XXXX" is the 4-digit portion number.

# Operator rowsProcess
Another way to read rows from sources is with the "rowsProcess" operator:
```groovy
rowsProcess(csvFile) {
  // Do not interrupt reading of the source in case of errors, fixing not read records in the "errorsDataset" dataset
  saveErrors = true 

  // Do not use the specified filtering when reading a file in section "readOpts"
  sourceParams.onFilter = null 

  // Processing readable rows
  readRow { row ->
    assert row.id >= 10 && row.id <= 20
  }

  // Print all erroneous rows to log
  errorsDataset.eachRow { error_row ->
    logWarning "Detect error row: $error_row!"
  }
}
```
P.S. The dataset "errorsDataset" is a temporary text file (csvTemp), has the same set of fields as the source, as well as an additional field "error" with the text of the detected error for writing.