#H2O and S3

## S3 general information
* S3 bucket name should not contain underscore 

## S3 command line parameters
* `--aws_credentials` - define a location of file with AWS access credentials (access key and secret key)
     
        java -Xms60G -Xmx60G -XX:MaxDirectMemorySize=1g -ea -jar h2o.jar --aws_credentials=~./ec2/AwsCredentials.properties 

### Expected format of AwsCredentials
The `AwsCredentials.properties` should have following format:

    accessKey=<put here your access key>
    secretKey=<put here your secret key>

## Access S3N via Hadoop HDFS

1. setup core-site.xml according Hadoop help http://wiki.apache.org/hadoop/AmazonS3
```
<property>
  <name>fs.default.name</name>
  <value>s3://BUCKET</value>
</property>

<property>
  <name>fs.s3.awsAccessKeyId</name>
  <value>ID</value>
</property>

<property>
  <name>fs.s3.awsSecretAccessKey</name>
  <value>SECRET</value>
</property>
```
For S3N please replace s3 by s3n.

2. Append the following options to H2O command line: `-hdfs=hdfs://10.78.14.235:9000 -hdfs_version=0.20.2`:
