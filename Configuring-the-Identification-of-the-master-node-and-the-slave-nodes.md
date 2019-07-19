### Hostname configuration and IP address information

*For Master Node*
1. Edit and replace hostname information with `node0`. This will be the principal node of the cluster system. 
```bash
sudo nano /etc/hostname
```
2. Save and exit of editor with `Ctrl + O` and `Ctrl + X`.
3. Take note of `inet addr:` information provided in the first  paragraph of the current ethernet interface.
```bash
ifconfig
```

*For Slave Nodes*
1. Edit and replace hostname information with `node1` or `node2`. These will be the slave nodes of the cluster system. 
```bash
sudo nano /etc/hostname
```
2. Save and exit of editor with `Ctrl + O` and `Ctrl + X`.
3. Take note of `inet addr:` information provided in the first paragraph of the current ethernet interface.
```bash
ifconfig
```