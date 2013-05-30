I have a script for restarting the cluster, but it's probably best for me to restart it if ever needed. (until I get a better feel for it's stability). (my random notes/scripts are in /root/mapr_install_stuff on 171-175. Should all be identical, although I typically execute just from 171)


login to 192.168.1.171-175 as user=mapr pass=mapr if you want to push or create files in the mapr filesystem


admin gui (note it's https) is at 

    https://192.168.1.172:8443
    user: mapr
    password: mapr


Cluster roles:

    192.168.1.171-175 all run tasktracker and fileserver
    192.168.1.173 runs jobtracker
    192.168.1.172 runs the webserver (gui)
    192.168.1.171 runs the CLDB (i believe this is equivalent to namenode on hadoop. I only have one CLDB though, so there's no redundancy (mapr feature of providing this redundancy)

all run mapr metrics to a mysql database on 192.168.1.172


There are 3 partitions per machine for mapr, each 50GB
I guess default replication is setup for mapr. I've not put any files in the filesystem
Remember that if you do, you should use user = mapr on any of 171-175

Mapr wants all the gid and uid #'s to match for username .. user=mapr on those machines has that all fixed.

192.168.1.171 has a 3TB disk, so it's /dev/sda5 /dev/sda6 /dev/sda7 (shouldn't care unless you look at low level mapr stuff

192.168.1.172-175 all have a 1TB disk as /dev/sdb. The partitions for mapr are /dev/sdb5 /dev/sdb6 /dev/sdb7


no hbase installed


If you look at the node names, mr-0x2 has the short hostname in the web gui. I think because it's the local host running the webserver.
the other nodes have the long hostname ...i.e. mr-0x1.0xdata.loc

I had ran the mapr configure.sh with the long hostnames. Not sure if I can affect this or whether it's just an OS hostname oddity. Shouldn't matter. (just in case you're wondering).
