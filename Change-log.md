# Version 1.2.05
* getl.db2: added support IBM DB2 driver.
* getl.oracle: fixed bug where read Date fields.
* getl.utils.GenerationUtils: fixed bug with copy by field of BLOB type.
* getl.db2: added support the field of CLOB and XML types.
* getl.oracle: added support NVARCHAR2 type.
* getl.jdbc.JDBCConnection: added queryTimeout property.
* getl.files.Manager: added parameter "ignoreExistInStory" to buildList
method.
* getl.oracle: added support blob, clob and nclob field type for read and
write data.

# Version 1.2.04
* getl.file.Manager: optimized code for building list of files
* getl.utils.Path: optimized code for generate file name
* getl.file.Manager: fixed bug in changed the directory if path has set as "." 
* getl.vertica.PurgeTables: fixed bug building list of tables for doing defragment.
* getl.h2: update H2 database driver version to 1.4.192.
* getl.utils.MapUtils: fixed bug in method ProcessArguments when more than one equals sign in
the argument led to its incorrect parsing
* getl.xml.XMLDataset: add property "features" which are used for parsing XML.
* getl.utils.StringUtils: fixed bug for write to dump file for EvalGroovyScript
method.
* getl.utils.StringUtils: added method NewLocale for return new Locate object with string by format 'language-country'
* getl.csv: added country locale support for read and write fields of Date/DateTime type, where locale set in Field.extended.locale.
* getl.proc.Flow: added the property "notConverted" to "Copy" method that indicates which fields 
not need to automatically convert.
* gradle: fixed bug in testing the excel for gradle build process.
* getl.proc.Flow: fixed bug in method Copy with enabled auto convert type.
* getl.vertica.VerticaConnection: for method ProcessWorkload in configuration file added property "interval" for setting
interval parameter in analyze_workload Vertica function.
* getl.utils.GenerationUtils: fixed bug by generated value for "Number" type fields with null value in length or precision.
* getl.oracle: fixed bug with reading dataset fields of type Date.
* gradle: fixed bug for use build.gradle (required variables by uploadArchive task).

# Version 1.2.02
* add support read Excel files as dataset.
* getl.data.Dataset: added method for write to the one dataset in multithread code.
* getl.utils.BoolUtils: added method ClassInstanceOf for validation class and super class.
* getl.files.FilesConnection: add connection for work by files other formats.
* getl.proc.Flow: added parameter bulkEscaped for methods copy, write and writeAll.
* getl.utils.NumericUtils: added method isMultiple.
* getl.data.Dataset: added method writeList and writeListSync for write the list buffer rows to dataset.
* getl.jdbc.Sequence: add method newSequence for clone as new instance.
* getl.files.Manager: return type has changed to FileManagerList in method listDir.
* getl.files.SFTPManager: added new version library jsch-0.1.53x.jar (fixed the memory leak).
* fix many bugs.

# Version 1.2.00
* work file manager with a large number of files in the directories has been optimized.
* change H2 database version to 1.4.91

## getl.files.Manager
* added methods "deleteEmptyFolders" and "deleteEmptyDirs" (remove empty folders from specified list of files or dirs).
* added property "threadBuildList" (the number of threads parsing file names for the method "buildList")
* added property "threadFilesCount" (file size pack for parsing the thread for the method "buildList")
* added property "noopTime" (set auto noop time in seconds for buildList method)
* added property "sayNoop" (write message to log for auto noop call)
* removed "type" parameter for the method "buildList".

## getl.files.SFTPManager
* added property aliveInterval (alive messaging reference interval in seconds for the response delay timeout)
* added property aliveCountMax (max count of alive message)

## getl.xml.XMLDataset
* added method readAttrs (reading attributes dataset without read rows)

## getl.json.JSONDataset
* added method readAttrs (reading attributes dataset without read rows)

## getl.jdbc.SQLScripter
* fixed work to external variables name
