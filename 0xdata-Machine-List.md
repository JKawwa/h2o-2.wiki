External ip addresses:
DemoURL 50.0.250.3

### Current Centos 6.3 boxes
each have 12GB dram
hdfs/mapreduce CDH4 cluster exists here. namenode is 192.168.1.151
cloudera manager: point browser to 192.168.1.151:7180

    192.168.1.150
    192.168.1.151
    192.168.1.152
    192.168.1.153
    192.168.1.154
    192.168.1.155

cdh3u5 cluster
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

  
> Snowball is the Windows Server which is being used as DHCP and DNS box.
