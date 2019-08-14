### Install Apache Hadoop in `node-slave1` and `node-slave2`
1. Copy from `node-master` the Apache Hadoop `tar.gz` file to `node-slave1` and `node-slave2`
```bash
cd /home/hadoop/
scp hadoop-*.tar.gz node-slave1:/home/hadoop
scp hadoop-*.tar.gz node-slave2:/home/hadoop
```
2. Connect to `node-slave1` using SSH
```bash
ssh hadoop@node-slave1
```
3. Uncompress `tar.gz` file in `node-slave1` virtual machine.
```bash
tar -xzf hadoop-3.1.2.tar.gz
```
4. Rename `hadoop-3.1.2` folder to `hadoop`
```bash
mv hadoop-3.1.2 hadoop
```
5. Return to `node-master` with `exit` command.
6. Repeat steps 2 to 5 for `node-slave2`.

### Copy Hadoop configuration files from `node-master` to `node-slave1` and `node-slave2`
1. From `node-master` write:
```bash
for node in node-slave1 node-slave2; do
    scp ~/hadoop/etc/hadoop/* $node:/home/hadoop/hadoop/etc/hadoop/;
done
```

### Restart all nodes (master and slaves)
1. Restart each Ubuntu virtual machine from *Shut Down...* and *Restart* option menu. 