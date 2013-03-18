#H2O and S3

## S3 command line parameters
* `--aws_credentials` - define a location of file with AWS access credentials (access key and secret key)
     
        java -Xms60G -Xmx60G -XX:MaxDirectMemorySize=1g -ea -jar h2o.jar --aws_credentials=~./ec2/AwsCredentials.properties 

### Expected format of AwsCredentials
The `AwsCredentials.properties` should have following format:

    accessKey=<put here your access key>
    secretKey=<put here your secret key>

## S3N via Hadoop
???