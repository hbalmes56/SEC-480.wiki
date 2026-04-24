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



***

## Post Provisioning Rocky-1-3 with Ansible

***

## Post Provisioning Ubuntu 1-2 with Ansible

***

### END OF LAB