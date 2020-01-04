# Object "query"
To work with query data received using an SQL query, the query object is used:
```groovy
def qryFact = query {
  // Use Netezza connection
  useConnection netezzaConnection { useConfig 'netezza' }

  // SQL query
  query = '''
SELECT fact.*, dim.name AS dim_name
FROM fact
  INNER JOIN dim ON fact.dim_id = dim.id
WHERE 
  fact.dt >= CAST('{fact_date}' AS date) AND
  dim.price BETWEEN {min_value} AND {max_value}
'''

  // Setting value to parameters
  queryParams.min_value = 100
  queryParams.max_value = 200
  queryParams.fact_date = '2019-12-31'
}

// Create csv temporary file
def csvFact = csvTemp()

// Copy from a query to a csv temporary file with an identical structure
copyRows(qryFact, csvFact) { inheritFields = true }
```
P.S. In query scripts, you can use variables in curly quotes, the values of which are specified in "queryParams".

Instead of describing the text of the queries in the code, they can be taken out as files or resource files, causing their contents to be loaded:
```groovy
query {
  // Use Netezza connection
  useConnection netezzaConnection { useConfig 'netezza' }

  // Load from resource file
  loadFile 'resource:/sql/fact_query.sql'

  // Setting value to parameters
  queryParams.min_value = 100
  queryParams.max_value = 200
  queryParams.fact_date = '2019-12-31'

  // Printing query rows
  eachRow { println it }
}
```

# Operator "sqlQuery"
Similar to using "query", you can work with query rows using the "sqlQuery" operator, for which the connection, the query text and its parameters are specified:
```groovy
// Setting default Netezza connection
useNetezzaConnection netezzaConnection { useConfig 'netezza' }

// Create csv temporary file
def csvFact = csvTemp()

copyRows(
  sqlQuery(textFromFile('resource:/sql/fact_query.sql'), [min_value: 100, max_value: 200, fact_date: '2019-12-31']),
  csvFact) { 
    inheritFields = true 
}
```
P.S. Function "textFromFile" returns the text of the specified file or resource file.

# Operator "sqlQueryRow"
To quickly get the values of the first query record, use the "sqlQueryRow" operator:
```groovy
println "first row: " + 
  sqlQueryRow(netezzaConnection { useConfig 'netezza' }, 
    textFromFile('resource:/sql/fact_query.sql'), 
    [min_value: 100, max_value: 200, fact_date: '2019-12-31']
  )
```

# Operator "sql"
To execute a package of SQL commands, the "a" operator is used:
```groovy
sql {
  // Use Netezza connection
  useConnection netezzaConnection { useConfig 'netezza' }

  // Run the script by transferring it completely to the server
  exec false, '''
CREATE TABLE test (
  id int NOT NULL,
  name varchar(50) NOT NULL
);

INSERT INTO test (id, name) VALUES (1, 'test 1');
COMMIT;
'''

  // Setting script variables
  vars.id = 1

  // Run the script using the Getl stored procedure language parser
  exec '''
-- Check condition
IF (EXISTS(SELECT * FROM test WHERE id = {id}));
  -- Get the value of row fields in variables
  SET SELECT name FROM test WHERE id = {id};
  ECHO The name field contains an "{name}" for identifier {id}.
END IF;
'''

  // Run a script from the specified file or resource file
  runFile 'resource:/sql/script.sql'
}
```

## Working with variables in the Getl procedure language
Work in a script with variables: 
```sql
SELECT * FROM table WHERE field1 = {var1} AND field2 = '{var2}';
SELECT * FROM {var_table};
SELECT {var_field1}, {var_field2} FROM table;
```

Save to a variable the number of records processed in the following script: 
```sql
/*:var_count*/
INSERT INTO table1 AS SELECT * FROM table2;
ECHO {var_count} rows inserted
IF ({var_count} = 0);
  EXIT;
END IF;
```

## Getl sql procedure language commands
Send a message to the log:
```sql
ECHO <message> 
```

Execute code if condition is true:
```sql
IF (condition); 
  <sql code>
END IF; 
```

Get the values of the fields of the first record into variables:
```sql
SET
  SELECT field AS var_name, ... FROM ...;
```

Run code for each row of the specified sql query:
```sql
FOR
  SELECT field AS var_name, ... FROM ...;
  <sql code>
END FOR;
```

Execute block code without parsing:
```sql
BEGIN BLOCK;
  <sql code>
END BLOCK;
```

Save the value of a number or date to the increment history table:
```sql
SAVE_POINT [<db name>.][<schema name>.]<table name> FROM <variable name> WITH <MERGE|INSERT>;
```

Get the last stored incremental value of a number or date from the history table into a variable:
```sql
LOAD_POINT [<db name>.][<schema name>.]<table name> TO <variable name> WITH <MERGE|INSERT>;
```

End the script:
```sql
EXIT;
```

End the script with an error by writing a message to the log:
```sql
EXIT <Error message>;
```