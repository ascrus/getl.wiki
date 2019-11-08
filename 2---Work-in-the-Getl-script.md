# Create Groovy class
Getl script is a DSL extension of Groovy language. Create a new Groovy class in your IDE and modify its contents:
```groovy
package <class package>

import groovy.transform.BaseScript
import getl.lang.Getl

@BaseScript Getl main

...your code...
```
# The principles of the Getl script
The BaseScript modifier indicates to Groove that the script should be executed through Getl. When the script is executed, the variable "main" is automatically created, which is a reference to Getl himself, his methods and properties. 

The script code sees all the objects, methods and properties of the Getl language and there is no need to explicitly access its variable:
```groovy
package demo

import groovy.transform.BaseScript
import getl.lang.Getl

@BaseScript Getl main

// Call Getl log command
logInfo 'Hello world!' 
```
But in case of access to Getl from the code of options of objects, an explicit reference to it through the variable "a" will be required:
```groovy
package demo

import groovy.transform.BaseScript
import getl.lang.Getl

@BaseScript Getl main

oracleTable {
  readOpts {
    // Call Getl log command
    main.logInfo 'Hello world!' 
  }
}
```

# Call another Getl script
Use command runGroovyClass to call another Getl script from your project:
```groovy
package demo

import groovy.transform.BaseScript
import getl.lang.Getl

@BaseScript Getl main

runGroovyClass demo.Script2
```

If you want the called script to be called within the application no more than once, add the value "true" as the second parameter:
```groovy
runGroovyClass demo.Script2, true
```
