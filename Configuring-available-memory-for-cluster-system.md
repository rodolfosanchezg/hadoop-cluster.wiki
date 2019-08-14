>**Note**: The following configuration is related to a 2GB RAM virtual machine, and one node-master and two node-slaves (workers). All of this modification should be performed in `node-master`. 

1. Edit `yarn-site.xml` file:
```bash
nano /home/hadoop/hadoop/etc/hadoop/yarn-site.xml
```
2. Between the labels <configuration> add the following information:
```bash
<property>
    <name>yarn.nodemanager.resource.memory-mb</name>
    <value>1536</value>
</property>
<property>
    <name>yarn.scheduler.maximum-allocation-mb</name>
    <value>1536</value>
</property>
<property>
    <name>yarn.scheduler.minimum-allocation-mb</name>
    <value>128</value>
</property>
<property>
    <name>yarn.nodemanager.vmem-check-enabled</name>
    <value>false</value>
</property>
```
> Note: This configuration has been fitted for the availables resources of this virtual machine. For more information, check Installation of Ubuntu section. 

3. Save and exit of the editor with `Ctrl + O` and `Ctrl + X`.

4. Edit `mapred-site.xml` file:
```bash
nano /home/hadoop/hadoop/etc/hadoop/mapred-site.xml
```
5. Between the labels <configuration> add the following information:
```bash
<property>
    <name>yarn.app.mapreduce.am.resource.mb</name>
    <value>512</value>
</property>
<property>
    <name>mapreduce.map.memory.mb</name>
    <value>256</value>
</property>
<property>
    <name>mapreduce.reduce.memory.mb</name>
    <value>256</value>
</property>
```
> Note: This configuration has been fitted for the availables resources of this virtual machine. For more information, check Installation of Ubuntu section. 

6. Save and exit of the editor with `Ctrl + O` and `Ctrl + X`.