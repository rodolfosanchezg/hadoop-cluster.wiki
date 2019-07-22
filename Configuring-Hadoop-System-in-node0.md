### Set JAVA_HOME as a Hadoop environment variable
1. Find the directory for Java with:
```bash
update-alternatives --display java
```
2. Copy the path information in the line which contains `link currently` without `/bin/java` part. 
```bash
hadoop@node0:~$ update-alternatives --display java
java - auto mode
  link best version is /usr/lib/jvm/java-8-openjdk-amd64/jre/bin/java
  link currently points to /usr/lib/jvm/java-8-openjdk-amd64/jre/bin/java
  link java is /usr/bin/java
  slave java.1.gz is /usr/share/man/man1/java.1.gz
/usr/lib/jvm/java-8-openjdk-amd64/jre/bin/java - priority 1081
  slave java.1.gz: /usr/lib/jvm/java-8-openjdk-amd64/jre/man/man1/java.1.gz
hadoop@node0:~$ 
```
3. Edit `~/hadoop/etc/hadoop/hadoop-env.sh` with `nano` command...
```bash
nano ~/hadoop/etc/hadoop/hadoop-env.sh
```
4. Find the portion of the file which contains 
```bash
# The java implementation to use.
export JAVA_HOME=${JAVA_HOME}
```
and replace `${JAVA_HOME}` with `/usr/lib/jvm/java-8-openjdk-amd64/jre`

5. Save and exit of the file with `Ctrl + O` and `Ctrl + X`.

### Set NodeName location
1. Edit `core-site.xml` file: 
```bash
nano ~/hadoop/etc/hadoop/core-site.xml
```
2. Between the labels `<configuration>` add the following information:
```xml
<property>
    <name>fs.default.name</name>
    <value>hdfs://node0:9000</value>
</property>
```
> Note: For this portion of code, check the indentation in the xml file. 
3. Save and exit of the file with `Ctrl + O` and `Ctrl + X`.

### Set HDFS path
1. Edit `hdfs-site.xml` file: 
```bash
nano ~/hadoop/etc/hadoop/hdfs-site.xml
```
2. Between the labels `<configuration>` add the following information:
```xml
<property>
    <name>dfs.namenode.name.dir</name>
    <value>/home/hadoop/data/nameNode</value>
</property>
<property>
    <name>dfs.datanode.data.dir</name>
    <value>/home/hadoop/data/dataNode</value>
</property>
<property>
    <name>dfs.replication</name>
    <value>1</value>
</property>
```
> Note: For this portion of code, check the indentation in the xml file. 
3. Save and exit of the file with `Ctrl + O` and `Ctrl + X`.

### Set YARN as Job Scheduler
1. Rename the file `mapred-site.xml.template ` to `mapred-site.xml`, located in `~/hadoop/etc/hadoop`:
```bash
cd ~/hadoop/etc/hadoop
mv mapred-site.xml.template mapred-site.xml
```
2. Edit `mapred-site.xml` file: 
```bash
nano mapred-site.xml
```
3. Between the labels `<configuration>` add the following information:
```xml
<property>
    <name>mapreduce.framework.name</name>
    <value>yarn</value>
</property>
```
> Note: For this portion of code, check the indentation in the xml file. 
4. Save and exit of the file with `Ctrl + O` and `Ctrl + X`.

### Set up YARN features
1. Edit `yarn-site.xml` file: 
```bash
nano ~/hadoop/etc/hadoop/yarn-site.xml
```
2. Between the labels `<configuration>` add the following information:
```xml
<property>
    <name>yarn.acl.enable</name>
    <value>0</value>
</property>
<property>
    <name>yarn.resourcemanager.hostname</name>
    <value>node0</value>
</property>
<property>
    <name>yarn.nodemanager.aux-services</name>
    <value>mapreduce_shuffle</value>
</property>
<property>
    <name>yarn.nodemanager.aux-services.mapreduce_shuffle.class</name> 
    <value>org.apache.hadoop.mapred.ShuffleHandler</value>
</property>
```
> Note: For this portion of code, check the indentation in the xml file. 
3. Save and exit of the file with `Ctrl + O` and `Ctrl + X`.

### Configure slave nodes
1. Edit `nano ~/hadoop/etc/hadoop/slaves` file: 
```bash
nano ~/hadoop/etc/hadoop/slaves
```
2. Add information about hostnames of slave nodes:
```bash
node1
node2
```
3. Save and exit of the file with `Ctrl + O` and `Ctrl + X`.