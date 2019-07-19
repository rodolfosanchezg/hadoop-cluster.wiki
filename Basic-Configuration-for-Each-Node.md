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
### SSH Client and Server Installation
1. Install the SSH Client and Server which will allow establishing a secure connection between nodes. 
```bash
sudo apt-get install openssh-server openssh-client
```
### Java JDK Installation
1. Install Java JDK which will allow to develop the applications and run them in the cluster. 
```bash
sudo apt-get install openjdk-8-jdk
```
2. Test if JAVA installation was successful. 
```bash
java -version
```
   Something like this will be displayed in the **terminal** window.
```bash
openjdk version "1.8.0_212"  
OpenJDK Runtime Environment (build 1.8.0_212-8u212-b03-0ubuntu1.16.04.1-b03)  
OpenJDK 64-Bit Server VM (build 25.212-b03, mixed mode)
```
### Create JAVA_HOME as an environment variable
1. In order to execute JAVA in Ubuntu, add $JAVA_HOME as environment variable with:
```bash
echo "JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64" | sudo tee -a /etc/environment
```
2. Update environment file
 ```bash
source /etc/environment
```
3. Test the $JAVA_HOME variable
```bash
echo $JAVA_HOME
```
### Create the hadoop user
1. For authentication between nodes, a `hadoop` user should be created with:
```bash
sudo adduser hadoop
```
2. Provide as password `hadoop` for all three nodes. It should be entered twice.  
 ```bash
Enter new UNIX password: hadoop
Retype new UNIX password: hadoop
```
3. Provide more information about the `hadoop` user. 
4. Finally, confirm if the information provided is correct. 
```bash
Is the information correct? [Y/n] Y
```