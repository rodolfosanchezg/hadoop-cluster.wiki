### Download Apache Hadoop Distribution
1. Download and install Apache Hadoop 2.8.1 distribution in Home directory with:
```bash
wget https://archive.apache.org/dist/hadoop/core/hadoop-2.8.1/hadoop-2.8.1.tar.gz
```
2. Uncompress the `.tar.gz` file with
```bash
tar -xzf hadoop-2.8.1.tar.gz
```
3. Rename folder `hadoop-2.8.1` to `hadoop`
```bash
mv hadoop-2.8.1 hadoop
```

### Set Hadoop path as environment variable
1. Edit the file `/home/hadoop/.profile` with `nano` command:
```bash
nano /home/hadoop/.profile
```
2. Add at the end of file the following line:
```bash
PATH="/home/hadoop/hadoop/bin:/home/hadoop/hadoop/sbin:$PATH"
```
3. Save changes and exit of the editor with `Ctrl + O` and `Ctrl + X`.