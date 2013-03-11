External ip addresses:
DemoURL 50.0.250.3

### Current Centos 6.4 (Final) boxes
linux kernel 2.6.32-358.0.1.el6.x86_64

HP DL380 G4

Two cpus per server, 1 core per cpu. 2 threads per cpu.
90nm?

    processor	: 3
    vendor_id	: GenuineIntel
    cpu family	: 15
    model	: 4
    model name	: Intel(R) Xeon(TM) CPU 3.20GHz
    stepping	: 3
    cpu MHz	: 3200.000
    cache size	: 2048 KB (shared L2? no L3)



    192.168.1.150
    192.168.1.151
    192.168.1.152
    192.168.1.153
    192.168.1.154
    192.168.1.155

Each have 12GB dram.
hdfs/mapreduce CDH4 cluster exists here.

    h2o "hdfs_version='cdh4"
    h2o "-hdfs=hdfs://192.168.1.151"

    default hdfs ports for namenode.

cloudera manager: point browser to 192.168.1.151:7180
(admin/admin)

There is a jenkins installed at http://192.168.1.171:8080

The openjdk 1.6 is cleanly installed with yum
both java and javac

    $ alternatives --config java

    There are 3 programs which provide 'java'.

       Selection    Command
       -----------------------------------------------
       *+ 1           /usr/lib/jvm/jre-1.6.0-openjdk.x86_64/bin/java
          2           /usr/lib/jvm/jre-1.5.0-gcj/bin/java
          3           /usr/java/latest/bin/java


    $ cd /usr/java
    $ ls -ltr
    drwxr-xr-x 7 root root 4096 Mar 11 11:27 jdk1.6.0_43
    lrwxrwxrwx 1 root root   21 Mar 11 11:27 latest -> /usr/java/jdk1.6.0_43
    lrwxrwxrwx 1 root root   16 Mar 11 11:27 default -> /usr/java/latest

    $ rpm -qa | grep jdk
    java-1.6.0-openjdk-devel-1.6.0.0-1.57.1.11.9.el6_4.x86_64
    java-1.6.0-openjdk-1.6.0.0-1.57.1.11.9.el6_4.x86_64
    jdk-1.6.0_43-fcs.x86_64


    $ java -version
    java version "1.6.0_24"
    OpenJDK Runtime Environment (IcedTea6 1.11.9) (rhel-1.57.1.11.9.el6_4-x86_64)
    OpenJDK 64-Bit Server VM (build 20.0-b12, mixed mode)
    [kevin@192.168.1.151 ~]$ javac -version
    javac 1.6.0_24
 

Sun Oracle java 1.6 is installed, but not used. Can be selected. Visible with 

    rpm -qa  | grep jdk

    alternatives --config java
    alternatives --config javac



### cdh3u5 cluster
all have 32GB dram. 3+ghz i7. 4 cores/ 8 threads. 250GB (RE4) system disk. 
1TB disk (RE4for /home and /home2
hdfs dirs are in /home/cdh3
    
    192.168.1.176
    192.168.1.177
    192.168.1.178
    192.168.1.179
    192.168.1.180

    
all have 32GB dram 3+ghz i5. 4 cores/4 threads. /home disk (RE4) is identical to the i7 machines. 250GB RE3
/home/0xdiag/datasets should be used for datasets.
192.168.1.171 only has one 1TB disk, slightly slower.

    192.168.1.171
    192.168.1.172
    192.168.1.173
    192.168.1.174
    192.168.1.175

There is a jenkins installed at http://192.168.1.171:8080


### Snowball is the Windows Server which is being used as DHCP and DNS box.

### Wireless Access Points

192.168.1.99 is the new "Black Knight" 2.5G and 5G access point (admin/admin)
HEXADATA_2G and HEXDATA_5G SSIDs.
