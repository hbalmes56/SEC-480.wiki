# Milestone 7 - Deploying & Post Provisioning of BlueX Linux Servers

In this module, we will be deploying 5 linux servers directly to a DHCP enabled BlueX LAN:
(3 Rocky Linux and 2 Ubuntu).  Network configuration on FW-Blue1 will be adjusted similarly to the way we provision vyos.  We will then adjust the networking configuration on 5 linux hosts.

***

## Create a Rocky 9.1 Base VM

* Install Rocky ISO

<img width="1367" height="700" alt="image" src="https://github.com/user-attachments/assets/c0b74d4f-2d0a-47dc-bae9-45d1f83c9123" />

* Upload to datastore ISOs folder

<img width="702" height="468" alt="image" src="https://github.com/user-attachments/assets/830d26c3-d7a9-4442-a074-d10728e0c628" />

* Create a new VM with the ISO 

<img width="810" height="465" alt="image" src="https://github.com/user-attachments/assets/cbb56ff5-cf19-4ee0-9c34-2e2b925f5b14" />

* Boot the VM into the ISO and download the OS

<img width="999" height="559" alt="image" src="https://github.com/user-attachments/assets/e984a607-fb1e-42c3-9e05-4fd42bdd47ca" />

<img width="1254" height="564" alt="image" src="https://github.com/user-attachments/assets/b589eca1-0fcb-4bd3-807c-fbab1d268e56" />

* Log in and install wget

<img width="1281" height="62" alt="image" src="https://github.com/user-attachments/assets/a27c004a-84ee-4da7-84e6-c48ef998b172" />

* Wget the sysprep script

<img width="1262" height="186" alt="image" src="https://github.com/user-attachments/assets/91d321fb-cded-4a15-aec6-7d8a0518645d" />

* Chmod and execute it

<img width="754" height="65" alt="image" src="https://github.com/user-attachments/assets/6ff35841-6e62-47b9-ae5b-d000ae78371a" />

* Take a base snapshot

<img width="470" height="350" alt="image" src="https://github.com/user-attachments/assets/e437c4cf-a55a-4df2-961b-497ea065e075" />

***

## DHCP on fw-blue1 and a static (or dynamic) route on 480-fw

* Add a rule on 480-fw for Bluenet

<img width="713" height="180" alt="image" src="https://github.com/user-attachments/assets/8a8a1da8-e08d-459f-bdc1-155d8a455b77" />

* Create an inventory file for fw-blue1

<img width="491" height="331" alt="image" src="https://github.com/user-attachments/assets/ac220045-d093-4988-af34-04541d576da4" />

* Create a playbook to write commands to fw-blue1 to set up DHCP 

<img width="747" height="329" alt="image" src="https://github.com/user-attachments/assets/9c1205f5-22cd-4975-bd90-cc157bcbe28e" />

* Run the playbook

<img width="844" height="127" alt="image" src="https://github.com/user-attachments/assets/181fe393-c570-4fa5-848a-b725e5c4870e" />

<img width="939" height="162" alt="image" src="https://github.com/user-attachments/assets/55af2ed0-d4dd-4388-a905-f781d530cc5f" />

*  Create 3 linked Rocky clones on the Blue network

<img width="601" height="177" alt="image" src="https://github.com/user-attachments/assets/6cbbfd0d-15ce-497a-aca3-41f8520f6f73" />

<img width="196" height="109" alt="image" src="https://github.com/user-attachments/assets/b0f6e8ac-d0ae-4de8-80b6-9b074ffd8aed" />

* Ensure they get DHCP IPs from the BLUENET range

<img width="401" height="241" alt="image" src="https://github.com/user-attachments/assets/9ea23eeb-a612-463f-a2cd-109a43e865de" />

***

## Post Provisioning Rocky-1-3 with Ansible

* Create a keypair on mgmt

<img width="628" height="146" alt="image" src="https://github.com/user-attachments/assets/c6cba2e3-2470-4193-84fb-d31896773048" />

* Create a new inventory file for the rocky boxes

* Create a playbook to add a public key for a deployer user, change the hostname, change the DHCP address to static, and create a sudoers drop-in file


***

## Post Provisioning Ubuntu 1-2 with Ansible

***

### END OF LAB