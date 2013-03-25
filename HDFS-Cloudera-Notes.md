### Using HDFS in H2O
Versions: 0.20.0, cdh3, cdh4

Default namenode port is: 8020, but version 0.20.0 can use port 54310

### Using HDFS
To check the state of the Cloudera hdfs 

http://192.168.1.151:7180  This is the cdh4 hdfs
http://192.168.1.176:7180  This is the cdh3u5 hdfs

<tt>username: admin</tt>

<tt>password: admin</tt>

click thru on hdfs

    http://192.168.1.151:7180/cmf/services/4/status

or

    http://192.168.1.176:7180/cmf/services/4/status

you should see everything listed as healthy and started
notify kevin@0xdata.com if anything looks odd     

### Datasets
/home/hduser/datasets on 192.168.1.151

in hdfs:
/datasets

### Talking to HDFS from the command line
be hduser for the right permissions.
<tt>username: hduser</tt>
<tt>password: hduser</tt>

Log into a node that's currently in the hdfs cluster. Or install the right hdfs client (cdh3u5 or cdh4) on your machine. I've done this for my ubuntu 12.04 laptop. Note the clients are version checked at the api level, so you have to have the right version for the target hdfs system.


use  a hadoop dfs command like:

<tt> hadoop dfs -ls /datasets</tt>

use CDH4 Free Edition (cloudera) hadoop fs commands. CDH3 is old. make sure you search for version 4 (CDH4)
some subtleties change between Apache Hadoop and Cloudera. Make sure you look at CDH4 documentation.

CDH4 Free Edition User Guide: https://ccp.cloudera.com/download/attachments/19727959/CM-4.0-free-user-guide.pdf?version=1&modificationDate=1339978934000

File system command line commands
http://archive.cloudera.com/cdh/3/hadoop/file_system_shell.html
* cp
* copyFromLocal
* copyToLocal 
* mv
* rm
* rmr

check the link above, but here's a taste:

### Overview

The File System (FS) shell includes various shell-like commands that directly interact with the Hadoop Distributed File System (HDFS) as well as other file systems that Hadoop supports, such as Local FS, HFTP FS, S3 FS, and others. The FS shell is invoked by:

for cdh3u5:
<tt>hadoop dfs <args></tt>

for cdh4:
<tt>hdfs dfs <args></tt>

All FS shell commands take path URIs as arguments. The URI format is scheme://autority/path. For HDFS the scheme is hdfs, and for the Local FS the scheme is file. The scheme and authority are optional. If not specified, the default scheme specified in the configuration is used. An HDFS file or directory such as /parent/child can be specified as hdfs://namenodehost/parent/child or simply as /parent/child (given that your configuration is set to point to hdfs://namenodehost).

Most of the commands in FS shell behave like corresponding Unix commands. Differences are described with each of the commands. Error information is sent to stderr and the output is sent to stdout. 

<tt>copyFromLocal</tt>

<tt>Usage: hadoop dfs -copyFromLocal <localsrc> URI</tt>

Similar to put command, except that the source is restricted to a local file reference.
copyToLocal

Usage: <tt>hadoop dfs -copyToLocal  URI <localdst></tt>

Similar to get command, except that the destination is restricted to a local file reference.
