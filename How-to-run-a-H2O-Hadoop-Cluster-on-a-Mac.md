The following instructions should get H2O running in Hadoop mode (using the MapReduce execution framework).

Precondition: H2O is installed, see https://github.com/0xdata/h2o/wiki/How-to-build-H2O-from-scratch-on-a-Mac

1. get brew by issuing the following command in a terminal
`ruby -e "$(curl -fsSL https://raw.github.com/mxcl/homebrew/go/install)"`

2. Install Hadoop with `brew install hadoop`

3. Optional - Give yourself permission to write to /usr/local/{include,lib,etc}, which will make things easier going forward:
`sudo chmod -R a+w /usr/local/{include,lib,etc}`

4. Configure Hadoop (modify the file paths or version number if applicable):
Modify /usr/local/Cellar/hadoop/1.2.1/libexec/conf/core-site.xml to contain the following:
```xml
<configuration>
  <property>
    <name>fs.default.name</name>
    <value>hdfs://localhost:8020</value>
  </property>
</configuration>
```
Modify /usr/local/Cellar/hadoop/1.2.1/libexec/conf/mapred-site.xml to contain the following:
```xml
<configuration>
  <property>
    <name>mapred.job.tracker</name>
    <value>localhost:9001</value>
  </property>
</configuration>
```
Modify /usr/local/Cellar/hadoop/1.2.1/libexec/conf/hdfs-site.xml to contain the following:
```xml
<configuration>
  <property>
    <name>dfs.replication</name>
    <value>1</value>
  </property>
</configuration>
```

5. Optional: Enable password-less SSH for convenience
```
ssh-keygen
ssh-copy-id -i ~/.ssh/id_rsa.pub localhost
```

6. Launch Hadoop
`/usr/local/Cellar/hadoop/1.2.1/bin/start-all.sh`

7. Verify that Hadoop is up and running by checking the output of `jps` (look for NameNode, DataNode, JobTracker, TaskTracker)

8. Format HDFS
`hadoop namenode -format`

9. To launch a 2-node H2O Hadoop cluster (e.g., from the h2o directory), issue the following command:
`hadoop jar target/hadoop/h2odriver_cdh4.jar water.hadoop.h2odriver -libjars target/h2o.jar -mapperXmx 1g -nodes 2 -output output`

10. Open up the H2O UI by pointing your browser to http://localhost:54321