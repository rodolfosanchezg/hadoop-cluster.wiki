## Installing Ubuntu 16.04 distribution
You will need:
- Processor i7 with at least 16 GB RAM and 100 GB free as minimum. 
- VM Workstation 15 player.
- Image of ubuntu-16.04.6-desktop-amd64 distribution.

### Creating New Virtual Machine
1. Click on **Create New Virtual Machine**.
2. The "*New Virtual Machine Wizard*" dialog box is open. Select **Installer disc image file (iso):** radio button and click on **Browse** button. 
3. Find and select in your computer folders the *ubuntu-16.04.6-desktop-amd64.iso* file and click on **Open** button. 
4. Click on **Next** button.
5. Fill basic information for the new Linux virtual machine as follows:
	- Full name: hadoop
	- User name: hadoop
	- Password: hadoop
	- Confirm: hadoop
> **Note:** Since this is a controlled scenario, there has been set up dummies username and password. Feel free to use the information you consider important according to your own security policies. 
6. Click on **Next** button.
7. On *Virtual Machine Name* set *node-master*. The *Location information* is being filled automatically. Click on **Next** button.
8. On *Minimum disk size (GB)* set up 20 GB as value. 
9. Select **Split virtual disk into multiple files**, then click on **Next** button.
10. You will receive a resume for your configuration. Be sure all information is correct. 
>**Note**: You can modify any hardware specification by clicking on **Customize Hardware...** button. This will depend on how many resources you can have in your machine. 
11. Be sure that **Power on this virtual machine after creation** check is enabled, and finally click on **Finish** button. 
After clicking on **Next** button, the installation process will start.
>**Note**: For this full scenario, we will build a three cluster nodes environment. So, repeat for two more virtual machines, changing on step 7 the names of *node-slave1* and *node-slave2*.

