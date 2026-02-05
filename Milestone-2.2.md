# Milestone 2.2 - vCenter

The rough steps you will take, document and test include:
 - Download the vCenter to your datastore
 - Run the installer on xubuntu-wan
 - Create a datacenter called 480-yourname
 - Add your superX esxi system to your datacenter as a host

***

## Resources
[vcenter build demo video](https://drive.google.com/file/d/10-ZEVxxzkSnT_oes68sXKnrpwc8jPEZT/view?usp=share_link)

***

## Network Manager

<img width="619" height="241" alt="image" src="https://github.com/user-attachments/assets/0fc31652-8cc7-4c33-8293-43aa2b627d63" />

***

## Install vCenter

 - Ensure proper connection to & configuration of your domain
 - change your IPv4 settings use your domain controller as DNS server with a search domain of yourname.local
 - Ensure connectivity and nslookup
 - Create DNS records	
 - Ensure your ESXI host is synched to ntp.org
 - Mount your VCSA ISO
 - Make sure that your CDROM is connected
 - Navigate to /media/user/VMWare VCSA/vcsa-ui-installer/lin64 (make sure to use --no-sandbox)

<img width="614" height="55" alt="image" src="https://github.com/user-attachments/assets/ad404e1d-2ab6-4e25-810c-775a4a88864b" />

 - Then you can run ./installer
 - Thin provision
 - Create your default vcenter domain & admin

<img width="439" height="264" alt="image" src="https://github.com/user-attachments/assets/fad2ddb5-4bdc-4c98-811d-abda70985c5f" />

***

### END OF LAB