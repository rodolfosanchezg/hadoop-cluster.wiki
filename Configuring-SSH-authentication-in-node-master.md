### Create SSH authentication key-pair

1. Login into `node-master` virtual machine as `hadoop` user. 
2. Open a **terminal** window. You should have the prompt as: 
```bash
hadoop@node-master:~$ 
```
3. Create the SSH key-pair with: 
```bash
ssh-keygen -b 4096
```
4. Ubuntu will ask what file do you want to save the key. By default, you will receive `/home/hadoop/.ssh/id_rsa`. To accept this default configuration, hit `Enter` key. 
5. Also, Ubuntu will ask if you want to add a passphrase for the key. Press `Enter` key to leave it in blank, twice. 
6. You will receive that public key has been saved in `/home/hadoop/.ssh/id_rsa.pub` file.

### Copy key-pair in the three virtual machines of the cluster (`node-master`, `node-slave1` and `node-slave2`).

1. First, copy the public keys for `node-master` virtual machine:
```bash
ssh-copy-id -i $HOME/.ssh/id_rsa.pub hadoop@node-master
```
2. The system will ask about the authenticity of node-master, so please respond `yes`.
```bash
The authenticity of host 'node-master (192.168.192.130)' can't be established.
Are you sure you want to continue connecting (yes/no)? yes
```
3. Provide `hadoop` password for `node-master`:
```bash
hadoop@node-master's password: hadoop
```
4. The system shows that one key has been added. 
```bash
Number of key(s) added: 1
```
5. Test the successful action with login as SSH secure connection with:
```bash
ssh hadoop@node-master
```
6. You will receive the following information if a secure connection is successful.
```bash
hadoop@node-master:~$ ssh hadoop@node-master
Welcome to Ubuntu 16.04.6 LTS (GNU/Linux 4.15.0-54-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

0 packages can be updated.
0 updates are security updates.

New release '18.04.2 LTS' available.
Run 'do-release-upgrade' to upgrade to it.

hadoop@node-master:~$
```
7. Write `exit` to close SSH session. 
8. Copy the public key into the authorized key folder for the system.
```bash
cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
```
9. Assign the respective permissions to the file
```bash
chmod 0600 ~/.ssh/authorized_keys
```
10. Repeat steps 1 to 7 for `node-slave1` and `node-slave2`.