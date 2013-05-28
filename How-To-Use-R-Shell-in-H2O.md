Launch H2O with -rshell command like so:
```
java -Xmx1g -jar h2o.jar -rshell=true
```

Here are the limited R syntax commands that are supported:

Set Working Directory:
```
 setwd( paste(getwd(), "/smalldata", sep="") )
```

List files in a Directory:

```
 files <- list.files(full.names=TRUE,pattern=".*csv")
``` 

Parse (H2O) a CSV file:
```
 data  <- h2o.parse(files[2])
```

Cluster the data KMeans (H2O) on the data:
```
 model <- h2o.kmeans(data, k=3)
```

To Shutdown the H2O instance:
```
 shutdown()
```