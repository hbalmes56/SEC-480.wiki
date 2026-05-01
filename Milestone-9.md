# 480 Milestone 9 - Blue1.local

In this milestone you will deploy active directory domain services to our BLUE1-LAN using a combination of PowerCLI and Ansible.

***

## Server Linked Clone & Static IP

* Use cloning script to create a linked clone of 2019 Server Base

<img width="573" height="144" alt="image" src="https://github.com/user-attachments/assets/429c9a9a-9add-4109-93a4-8bf36aaa6d56" />

* Use Start-VM function to power on dc-blue2

<img width="430" height="63" alt="image" src="https://github.com/user-attachments/assets/be4ca1f6-9f69-4c82-8c24-db720fc5157b" />

* Add a Set-Windows-Ip function in 480-utils

<img width="641" height="392" alt="image" src="https://github.com/user-attachments/assets/fb4a8f43-12ea-40fd-97ad-e942fc16d9c0" />

* Run from 480driver

<img width="533" height="194" alt="image" src="https://github.com/user-attachments/assets/21912449-fa14-4342-97e9-6e42d0b705e8" />

* Verify

<img width="516" height="105" alt="image" src="https://github.com/user-attachments/assets/eb4bc259-aaf2-49c4-b6a9-a08b70cdcef5" />

***

## ADDS Deployment over Ansible

* Create an inventory file for dc-blue

<img width="514" height="246" alt="image" src="https://github.com/user-attachments/assets/adf82cf0-1f61-4450-b194-40ab2053dc94" />

* And a playbook

<img width="746" height="416" alt="image" src="https://github.com/user-attachments/assets/95dc4fb0-2c28-474e-8734-fcc8855f497f" />

* Run


***

### END OF LAB