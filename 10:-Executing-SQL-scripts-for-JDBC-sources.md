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

  // Run the script using the getl stored procedure language parser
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