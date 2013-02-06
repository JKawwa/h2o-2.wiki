### Using HDFS
To check the state of the Cloudera hdfs 

http://192.168.1.151:7180

<tt>username: admin</tt>

<tt>password: admin</tt>

click thru on hdfs
 http://192.168.1.151:7180/cmf/services/4/status
you should see everything listed as healthy and started
notify kevin@0xdata.com if anything looks odd     


                                              
### Building
<tt>hexbase/build.sh</sh>

is the approved build right now

also does junit and python test.py. 

<tt>ant clean; ant</tt> seems to work?

We are supposed to only require Java JRE. not JDK.

Anything we do has to work in windows 7, ubuntu (on virtualbox), mac environments.
Cygwin not supported.

Any python installs should ideally be thru easy_install, with no local compiler needed.

Apparently either java 1.7 or 1.6 is okay so far?

### Datasets
/home/hduser/datasets on 192.168.1.151

in hdfs:
/datasets

### Talking to HDFS from the command line
be hduser for the right permissions.
<tt>username: hduser</tt>
<tt>password: hduser</tt>

Log into a node that's currently in the hdfs cluster


use  a hadoop fs command like:

<tt> hadoop fs -ls /datasets</tt>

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

<tt>hadoop fs <args></tt>

All FS shell commands take path URIs as arguments. The URI format is scheme://autority/path. For HDFS the scheme is hdfs, and for the Local FS the scheme is file. The scheme and authority are optional. If not specified, the default scheme specified in the configuration is used. An HDFS file or directory such as /parent/child can be specified as hdfs://namenodehost/parent/child or simply as /parent/child (given that your configuration is set to point to hdfs://namenodehost).

Most of the commands in FS shell behave like corresponding Unix commands. Differences are described with each of the commands. Error information is sent to stderr and the output is sent to stdout. 

<tt>copyFromLocal</tt>

<tt>Usage: hadoop fs -copyFromLocal <localsrc> URI</tt>

Similar to put command, except that the source is restricted to a local file reference.
copyToLocal

Usage: <tt>hadoop fs -copyToLocal  URI <localdst></tt>

Similar to get command, except that the destination is restricted to a local file reference.
