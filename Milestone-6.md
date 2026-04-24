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

* Create a linked clone of vyos

<img width="485" height="203" alt="image" src="https://github.com/user-attachments/assets/0909964a-f4b2-4bf5-a437-28a5849d5880" />

* Write two new functions in 480-utils.psm1, Start-VM and Stop-VM.

<img width="481" height="104" alt="image" src="https://github.com/user-attachments/assets/15d395b5-fac6-4e78-a691-81d74be68f8f" />

<img width="750" height="215" alt="image" src="https://github.com/user-attachments/assets/83686515-eabc-46a2-902d-57e42562fc5c" />

* Write a Set-Network function to set networks on a VM

<img width="616" height="59" alt="image" src="https://github.com/user-attachments/assets/ed474322-6e31-429e-bf70-4033311bd44b" />

***

## Ansible Ping

* Install ansible

<img width="726" height="222" alt="image" src="https://github.com/user-attachments/assets/73bc5a57-e459-4786-b2ce-b661cffa5d4c" />

* Create an ansible directory

<img width="344" height="79" alt="image" src="https://github.com/user-attachments/assets/83b575b0-a845-4eb0-b683-4050c501d2b3" />

* Create an inventory file

<img width="569" height="114" alt="image" src="https://github.com/user-attachments/assets/924ede5a-072c-487f-a460-9807ffc6dad1" />

* Create an ansible config file

<img width="528" height="145" alt="image" src="https://github.com/user-attachments/assets/4ea74bb6-556f-4588-b370-9ebe51510273" />

* Test ansible ping

<img width="723" height="224" alt="image" src="https://github.com/user-attachments/assets/4c7b80c5-f482-4b10-b66c-3d09415b9d2a" />

***

### END OF LAB