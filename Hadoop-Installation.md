### Download Apache Hadoop Distribution
1. Download and install Apache Hadoop 3.1.2 distribution in Home directory with:
```bash
cd
wget http://archive.apache.org/dist/hadoop/common/hadoop-3.2.1/hadoop-3.2.1.tar.gz
```
2. Uncompress the `.tar.gz` file with
```bash
tar -xzf hadoop-3.2.1.tar.gz
```
3. Rename folder `hadoop-3.2.1` to `hadoop`
```bash
mv hadoop-3.1.2 hadoop
```

### Set Hadoop path as environment variable
1. Add hadoop binaries to PATH. Edit the file `/home/hadoop/.profile` with `nano` command:
```bash
nano /home/hadoop/.profile
```
2. Add at the end of file the following line:
```bash
PATH=/home/hadoop/hadoop/bin:/home/hadoop/hadoop/sbin:$PATH
```
3. Save changes and exit of the editor with `Ctrl + O` and `Ctrl + X`.
4. Apply changes with:
```bash
source ~/.profile
```
5. Add hadoop to PATH for the shell. Edit the file `/home/hadoop/.bashrc` with `nano` command:
```bash
nano /home/hadoop/.bashrc
```
6. Add at the end of file the following lines:
```bash
export HADOOP_HOME=/home/hadoop/hadoop
export PATH=${PATH}:${HADOOP_HOME}/bin:${HADOOP_HOME}/sbin
```
7. Save changes and exit of the editor with `Ctrl + O` and `Ctrl + X`.
8. Apply changes with:
```bash
source ~/.bashrc
```