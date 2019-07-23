# Welcome to the GETL wiki!

**GETL** - based package in Groovy, which automates the work of loading and transforming data. His name is an acronym for "Groovy ETL".

GETL is a set of libraries of pre-built classes and objects that can be used to solve problems unpacking, transform and load data into programs written in Groovy, or Java, as well as from any software that supports the work with Java classes.

GETL taken into account when developing ideas and following requirements:
* The simpler the class hierarchy, the easier solution;
* The data structures tend to change over time, or not be known in advance, working with them must be maintained;
* All routine work ETL should be automated wherever possible;
* Compiling the code on the fly bail speed and reserve for the optimization;
* Sophisticated class hierarchy guarantee easy connection of other open source solutions.

# GETL DSL
<p>The implemented language extension makes it easier to work with data sources, file systems and simplifies the development of data processing processes.</p>
<p>Object-oriented coding is not required to work with data objects or file systems. All work is supported at the level of a simple scripting language. The language has built-in support for all types of data sources and file systems of the GETL classes.</p>
<p>To simplify the development of complex logic, support has been added for the local repository of the described data sources and file systems.</p>
<p>The language has added support for nested script calls for developing patterns of logic for working with data sources.</p>
<p>To extend the functionality of intermediate calculations, there is support for tables in the in-memory database and temporary text files.</p>
<p>To create parallelization of data processing, support for multi-threaded user code has been implemented. Connections and data sources that are registered in the repository are automatically cloned to work in threads.</p>

## The following data sources are supported
* csv files
* excel files
* H2 database
* Hadoop Hive
* json files
* MS SQLServer
* MySql
* Oracle
* PostgreSql
* Vertica
* xml files

## The following file systems are supported
* local and sharing files
* ftp
* ssh file (sftp)
* hadoop hdfs

## How use DSL in code classes
<pre><code>getl.lang.Getl.Dsl {
 ... user code ...
}</code></pre>
Example: "src/test/groovy/getl/lang/GetlTest.groovy"

## How use DSL in groovy script
<pre><code>import groovy.transform.BaseScript
@BaseScript getl.lang.Getl getl
 ... user code ...
}</code></pre>
Examples: "src/main/groovy/getl/examples/*"

## Example of copying records from excel to a temporary text file
<pre><code>@BaseScript getl.lang.Getl getl
import groovy.transform.BaseScript
import getl.data.Field
import getl.utils.FileUtils

excel { dataset -> // define excel dataset
    connection = excelConnection { // define excel connection
        path = '/excel'
        fileName = 'demo.xlsx'
        listName = 'workbook1'
        header = true
    }

    // copy rows from excel to csv file
    copyRows(dataset, csvTempWithDataset('demo', dataset))
}

// Read csv file rows and print to log
rowProcess(csvTemp('demo')) {
    process { logInfo(it) }
}</code></pre>

## Documentation
Full Russian language documentation will be posted later on www.easydata.ru site. In the future, the basic part of the documentation will be translated into English and posted on Githab site.
