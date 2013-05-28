Launch H2O with -rshell command like so:
```
java -Xmx1g -jar h2o.jar -rshell=true
```

The following output is expected:

```
06:41:41.607 main      INFO WATER: Internal communication uses port: 54322
+                                  Listening for HTTP and REST traffic on  http://192.168.1.50:54321/
06:41:41.611 main      INFO WATER: (v0.3) 'sris' on /192.168.1.50:54321, discovery address /225.53.255.201:57653
06:41:41.613 main      INFO WATER: Cloud of size 1 formed [/192.168.1.50:54321]
06:41:41.626 main      INFO HDFS_: Using HDFS version cdh4
> 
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