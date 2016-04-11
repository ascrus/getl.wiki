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
