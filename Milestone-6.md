# Milestone 6 - Blue Network and Intro to Ansible

The intersection between Virtual Machine Automation and Physical Networking is interesting.  How do you provision a system that is meant to be on another network?  We will use a combination of PowerCLI to control the network the virtual machines are on and Ansible to adjust the actual virtual machine OS settings after deployment or ‘post-provisioning’.

***

## BlueX Networking

* Added New-Network function in 480-utils.psm1 to create a virtual switch and portgroup

* Added Get-IP function to get the IP and MAC address from the interface of a named VM

<img width="483" height="106" alt="{DC7093C1-D764-40EE-A50C-03871BF70C43}" src="https://github.com/user-attachments/assets/0249914e-4e9c-442a-bae8-cc83099dd4cd" />

* Installed VMWare tools on boxes so that the functions would work

* `sudo apt install open-vm-tools`

* Imported the modules to sync

* `Import-Module "/home/hadley/SEC-480/modules/480-utils" -Force`

***

## BlueX-fw and more utility functions

* 

***

## Ansible Ping

***

### END OF LAB