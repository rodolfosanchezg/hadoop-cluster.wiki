## Up to date the Ubuntu installation
You will need:
- Virtual machine with Ubuntu 16.04 installed.
- Internet connection.

### Update repositories list and install updated packages
1. Open a **terminal** window in Ubuntu. 
2. Update the list of repositories with:
```bash
sudo apt-get update
```
> **Note**: The execution of this command will need the password of the current user. 
3. Then, for installing the updated packages to Ubuntu, write:
```bash
sudo apt-get upgrade
```