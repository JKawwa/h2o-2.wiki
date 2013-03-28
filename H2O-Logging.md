# Log systems

## Apache commons logging

### Trace mode system property
```-Dorg.apache.commons.logging.diagnostics.dest=STDERR```

### Setup of Apache commons logging

All the following files has to be on the classpath (available for context class loader):
* `commons-logging.properties` - defines Log type or LogFactory
```
# For now use Simple logger and print only warn messages - see simplelog.properties
org.apache.commons.logging.Log=org.apache.commons.logging.impl.SimpleLog
# org.apache.commons.logging.Log=org.apache.commons.logging.impl.NoOpLog # to disable logging at all
```

& `simplelog.properties` - configure `SimpleLog` class referenced above. The file has to be on classpath. See `org.apache.commons.logging.impl.SimpleLog` for more options.
```
org.apache.commons.logging.simplelog.defaultlog=warn
```
### Links


