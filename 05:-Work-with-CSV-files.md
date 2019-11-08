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
