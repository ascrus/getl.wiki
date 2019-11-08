# Creating a JDBC connection to the DBMS
To work with a DBMS, you need to create a connection of the desired type:
```groovy
def mscon = mssqlConnection {
  connectHost = 'localhost'
  connectDatabase = 'demo'
  login = 'user'
  password = 'password'
}

def oracon = oracleConnection {
  connectURL = 'jdbc:oracle:thin:@localhost:1521:demo'
  login = 'user'
  password = 'password'
}
```

# Calling a command for connections
You can specify an explicit connection or disconnection from the database, execute an SQL query:
```groovy
mscon.connected = true
mssql.with {
  connected = false
}

verticaConnection {
  connectHost = 'localhost'
  connectDatabase = 'demo'
  login = 'user'
  password = 'password'
  executeCommand 'SET SEARCH_PATH TO my_schema, public;'
}
```

If the connection does not explicitly indicate the connection to the database, then it will be executed at the time of explicit access to the database.

# List of JDBC connection
The following JDBC connection types are supported:
* db2Connection (IBM DB2 server)
* embeddedConnection (Inmemory H2 database instance)
* h2Connection (H2 database)
* hiveConnection (Hadoop Hive service)
* impalaConnection (Cloudera Impala server)
* mssqlConnection (Microsoft SQL server)
* mysqlConnection (MySQL server)
* netezzaConnection (IBM Netezza server)
* netsuiteConnection (NetSuite ERP/CRM)
* oracleConnection (Oracle server)
* postgresqlConnection (PostgreSQL server)
* verticaConnection (Microfocus Vertica server)