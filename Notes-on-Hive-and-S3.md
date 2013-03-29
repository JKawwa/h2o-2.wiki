# Hive 

## Starting hive 
There are two posibilities of using Hive:
* local installation
* use map-reduce functionality in AWS
  * AWS console -> map-reduce -> start new interactive hive job
  * connect to master server (master is tagged by MASTER role tag - see EC2 management console)

## Loading Iris data into S3 bucket

* Create local iris table
```sql
create table iris (sepal_len float, sepal_width float, petal_len float, petal_width float, response STRING) row format delimited fields terminated by ',';
```

* Load data from local file `iris.data`
```sql
load data local inpath 'iris.data' into table iris;
```

* Create a table in S3 bucket 
```sql
create external table s3iristable (sepal_len float, sepal_width float, petal_len float, petal_width float, response STRING) ROW format DELIMITED location 's3n://hive-tests/iris';
```

* Insert data from local table
```sql
insert overwrite table s3iristable select * from iris;
```

## Loading airlines data into S3
The objective is to load airline data into S3 bucket and split them according year and month.



## Resources
* https://forums.aws.amazon.com/message.jspa?messageID=391548
* https://cwiki.apache.org/Hive/languagemanual-ddl.html
