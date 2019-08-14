### Update repositories list and install updated packages
1. Update the list of repositories with:
```bash
sudo apt-get update
```
> **Note**: The execution of this command will need the password of the current user. 
2. Then, for installing the updated packages to Ubuntu, write:
```bash
sudo apt-get upgrade
```
### Hostname configuration and IP address information
*For Master Node*
1. Edit and replace hostname information with `node-master`. This will be the principal node of the cluster system. 
```bash
sudo nano /etc/hostname
```
2. Save and exit of the editor with `Ctrl + O` and `Ctrl + X`.
3. Take note of `inet addr:` information provided in the first paragraph of the current ethernet interface.
```bash
ifconfig
```
> Note: For this guided example, the `node-master` virtual machine has IP address `192.168.192.130`

*For Slave Nodes*
1. Edit and replace hostname information with `node-slave1` or `node-slave2`. These will be the slave nodes of the cluster system. 
```bash
sudo nano /etc/hostname
```
2. Save and exit of the editor with `Ctrl + O` and `Ctrl + X`.
3. Take note of `inet addr:` information provided in the first paragraph of the current ethernet interface.
```bash
ifconfig
```
> Note: For this guided example, the `node-slave1` and `node-slave2` virtual machines have IP address `192.168.192.138` and `192.168.192.139`, respectively.
### Java JDK Installation
1. Install Java JDK which will allow to develop the applications and run them in the cluster. 
```bash
sudo apt-get install default-jdk
```
### Create JAVA_HOME as an environment variable
1. Find the JAVA installation path. Copy the value from *current link*, excluding `/bin/java` part.  
```bash
update-alternatives --display java
```
2. Edit `~/hadoop/etc/hadoop/hadoop-env.sh` and replace this line:
 ```bash
export JAVA_HOME=${JAVA_HOME}
```
with copied information. You will get something like this `export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64/jre`

### Create the hostname file on each node (master and slaves)
1. Edit `/etc/hosts` file with `nano`:
```bash
sudo nano /etc/hosts
```
2. Keep the first line with `127.0.0.1` and `localhost` name. The other ones should be deleted. 
3. Then, add the three nodes information as follows:
```bash
192.168.192.130  node-master
192.168.192.138  node-slave1
192.168.192.139  node-slave2
```
4. Save and exit of the editor with `Ctrl + O` and `Ctrl + X`.
### SSH Client and Server Installation
1. Install the SSH Client and Server which will allow establishing a secure connection between nodes. 
```bash
sudo apt-get install openssh-server 
```