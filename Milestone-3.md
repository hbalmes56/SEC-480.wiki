# Milestone 3 - vCenter Cont.

This is a continuation milestone 3 where we will finish updating vSphere and configuring our SSO provider

***

## SSO Integration

 - In the ESXi Host, go to Host/Manage/System/Time & Date/Edit NTP Settings, and add pool.ntp.org as the server.
 - Join vCenter to your domain
 - In your windows box, run the following commands:

<img width="617" height="142" alt="{158CA4D8-0E28-4D0B-AE4E-15A3CC16BE33}" src="https://github.com/user-attachments/assets/7c2a7f81-6508-47c0-9eb3-69863f88db0a" />

***

 - In vCenter, go to Administration/Single Sign On/Configuration
 - Active Directory Domain and Join AD. Enter user.local (hadley.local) and enter the administrator username

<img width="605" height="357" alt="{17A61233-C29E-4E69-B759-F6E67FE3B4B9}" src="https://github.com/user-attachments/assets/1321e5ad-cddb-4f6b-9680-d08fa6cbf30b" />

***

 - Go back to Administration/Single Sign On/Configuration and add USER.LOCAL (HADLEY.LOCAL) domain
 - Administration/Access Control/Global Permissions/Add, select your domain, and add your user as an administrator.
 - I also added domain admins and selected propagate to children
 - Reboot your vCenter using port 5480 and let it buffer for a few
 - Sign in as your user!

<img width="519" height="656" alt="{1EDA96C6-30F7-42EE-8ED9-BA5031D37312}" src="https://github.com/user-attachments/assets/f6124012-1dcf-498d-858a-31253d872c1e" />

***

### END OF LAB