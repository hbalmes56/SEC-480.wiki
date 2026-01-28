# Bare Metal ESXI Setup
You have been assigned your own physical server, located in a tiny data center in Freeman. Your job will be to access and install ESXi 8.x on this server and deploy basic services such as networking, firewall and a management virtual machine.

***

## Resources 

* [Milestone Overview (We will also go over this in class)](https://drive.google.com/file/d/1cAGduRLCrwJd2lRQv8q9i78Phpep7mxN/view?usp=sharing)
* [ESXi Installation](https://drive.google.com/file/d/1OwQUJdpXXfMMdf018irpp79HFbXO29hb/view?usp=sharing)
* [ISOs and Networking](https://drive.google.com/file/d/1bh5nMNTw9JsaQ5B7mDR-tQSGX2HTuvHn/view?usp=sharing)
* [480-fw](https://drive.google.com/file/d/1nZjFkuCRGf1iXQDpnzGLuf8syLOhTx9R/view?usp=sharing)
* [xubuntu and proof](https://drive.google.com/file/d/1ROPsYpkJQ1UdHI7_QthZ179287Xf-UBS/view?usp=sharing)

***

## Network Diagram

<img width="621" height="517" alt="image" src="https://github.com/user-attachments/assets/c83bddca-eea3-4ee0-8824-6db6052c29b2" />

***

## ESXi Setup

* Boot to an ESXi8 Installer USB Stick
* Use RUFUS to create the bootable USB, download from Microsoft store
* Install ESXi
* Configure network information... should look like this:

<img width="597" height="448" alt="image" src="https://github.com/user-attachments/assets/a17c6958-bef8-4ac8-a862-2cc288dd1fd5" />

<img width="488" height="345" alt="image" src="https://github.com/user-attachments/assets/7a35e94b-6529-4f01-aa0c-1329ff31e22c" />

<img width="321" height="148" alt="image" src="https://github.com/user-attachments/assets/b44bd277-c033-4c7e-b006-ca67647bed95" />

* Configure DNS... should look like this:

<img width="607" height="267" alt="image" src="https://github.com/user-attachments/assets/0008aa61-659c-4237-9417-beb2e5660710" />

***

## ESXi Host Client Installation

* The home page should show server information like this:

<img width="516" height="406" alt="image" src="https://github.com/user-attachments/assets/4b071788-5029-420e-9f93-69cfe7853ec6" />

* Make sure to update data storage information:

<img width="623" height="355" alt="image" src="https://github.com/user-attachments/assets/1bc15a88-28d7-495f-b2aa-bd26c79c612a" />

* Add a new switch and port group:

<img width="489" height="352" alt="image" src="https://github.com/user-attachments/assets/50325659-fd38-4e07-bd31-dffca33dcb3c" />

<img width="331" height="326" alt="image" src="https://github.com/user-attachments/assets/0d2add18-15af-4708-a712-7d926b50dcb4" />

***

## ESXi Virtual Machine Installation

* Time to add new virtual machines to your environment! We are adding MGMT and FW 
* First starting with MGMT, here is the information that needs to be configured...

<img width="520" height="251" alt="image" src="https://github.com/user-attachments/assets/71edb48c-e41d-4c0a-bded-9871fde68df4" />

<img width="497" height="213" alt="image" src="https://github.com/user-attachments/assets/0fe8b466-ddb4-4a3b-83a3-b8b813bcec84" />

<img width="416" height="321" alt="image" src="https://github.com/user-attachments/assets/83f32114-eadc-46d4-8548-42c9c37ecbb8" />

* **ensure that thin provisioning is set to ON**
* Now for the FW machine...

<img width="622" height="312" alt="image" src="https://github.com/user-attachments/assets/f3657881-e212-43e1-b1e6-8d2141a7ad0e" />

<img width="621" height="402" alt="image" src="https://github.com/user-attachments/assets/c1c207d3-5dc4-443c-b5cb-c7e56fbdf9a4" />

<img width="615" height="118" alt="image" src="https://github.com/user-attachments/assets/7acea15b-a4be-40ed-beb8-102efbd707f5" />

<img width="622" height="133" alt="image" src="https://github.com/user-attachments/assets/1e635cdf-2e48-4645-9916-08a8ee40e2dc" />

***

## FW Setup

* The FW machine utilizes Vyos, which has a pretty simple setup. 
* There is a great tutorial linked above to run a simple setup for the box.
* My personal IPs for this machine are: eth0 - 192.168.3.12 and eth1 - 10.0.17.2
* The default gateway is: 192.168.3.250
* the Cyber DNS IPs are: 192.168.4.4 and 192.168.4.5

***

## MGMT Setup 

* The MGMT machine runs on xubuntu, another simple setup. 
* I utilized the other tutorial (linked above) on how to set things up as a refresher. 
* My personal IP is: 10.0.17.100

***

### END OF LAB