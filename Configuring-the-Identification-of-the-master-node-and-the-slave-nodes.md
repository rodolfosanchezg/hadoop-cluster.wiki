### Hostname configuration and IP address information

*For Master Node*
1. Edit and replace hostname information with `node0`. This will be the principal node of the cluster system. 
```bash
sudo nano /etc/hostname
```
2. Save and exit of the editor with `Ctrl + O` and `Ctrl + X`.
3. Take note of `inet addr:` information provided in the first paragraph of the current ethernet interface.
```bash
ifconfig
```
> Note: For this guided example, the `node0` virtual machine has IP address `192.168.192.134`

*For Slave Nodes*
1. Edit and replace hostname information with `node1` or `node2`. These will be the slave nodes of the cluster system. 
```bash
sudo nano /etc/hostname
```
2. Save and exit of the editor with `Ctrl + O` and `Ctrl + X`.
3. Take note of `inet addr:` information provided in the first paragraph of the current ethernet interface.
```bash
ifconfig
```
> Note: For this guided example, the `node1` and `node2` virtual machines have IP address `192.168.192.135` and `192.168.192.136`, respectively.

### Create the hostname file on each node (master and slaves)
1. Edit `/etc/hosts` file with `nano`:
```bash
sudo nano /etc/hosts
```
2. You will find two first lines with `127.0.0.1` and `127.0.1.1`. The first one should have as hostname `localhost`. The other one should have the hostname of the node (`node0`, `node1` or `node2`). If not, change it properly. 
3. Then, add the three nodes information as follows:
```bash
192.168.192.134  node0
192.168.192.135  node1
192.168.192.136  node2
```
4. Save and exit of the editor with `Ctrl + O` and `Ctrl + X`.