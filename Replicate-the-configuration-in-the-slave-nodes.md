### Install Apache Hadoop in `node1` and `node2`
1. Copy from `node0` the Apache Hadoop `tar.gz` file to `node1` and `node2`
```bash
cd /home/hadoop/
scp hadoop-*.tar.gz node1:/home/hadoop
scp hadoop-*.tar.gz node2:/home/hadoop
```
2. Connect to `node1` using SSH
```bash
ssh hadoop@node1
```
3. Uncompress `tar.gz` file in `node1` virtual machine.
```bash
tar -xzf hadoop-2.8.1.tar.gz
```
4. Rename `hadoop-2.8.1` folder to `hadoop`
```bash
mv hadoop-2.8.1 hadoop
```
5. Return to `node0` with `exit` command.
6. Repeat steps 2 to 5 for `node2`.

### Copy Hadoop configuration files from `node0` to `node1` and `node2`
1. From `node0` write:
```bash
for node in node1 node2; do
    scp ~/hadoop/etc/hadoop/* $node:/home/hadoop/hadoop/etc/hadoop/;
done
```

### Restart all nodes (master and slaves)
1. Restart each Ubuntu virtual machine from *Shut Down...* and *Restart* option menu. 