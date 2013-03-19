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

## S3N via Hadoop
From netflix comunication:
```none
Antonio,
As it turns out - core-site.xml is pointing to hdfs://<namenode>:port & that's taking precedence.

1. We have made some changes to bypass default fs in that configuration -

Here's the latest drop:
 https://www.dropbox.com/s/9w8tqeqvi1o31h9/h2o-13.17.38-021113.jar
Use same commandline as before

Alternatively:

2. Using hdfs as the default filesystem (which seems to be what core-site.xml is pointing to)
    In which case we can pass:
         -hdfs=hdfs://10.78.14.235:9000
         -hdfs_version=0.20.2

3. If security keys are in the core-site.xml use credentials to create the aws.properties with the keys.
```