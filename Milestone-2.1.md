# Milestone 2.1 - AD

In this lab you will create a sysprepped windows server 19 baseline.

***

## Resources

https://tinyurl.com/480sysprep

***

## Installing Win Server 2019:

 - Pull ISO to your datastore on ESXI
 - ISOs: X:\ISOs\S25\SYS480
 - Create new VM - 2cpu 4gb RAM, 90gb HDD, Network adapter on VMNet for now
 - SELECT THIN PROVISION
 - Don’t enable Windows based virtualization security
 - Standard - Desktop Experience
 - Don’t set the admin password yet
 - Open Powershell, enter ‘sconfig’

<img width="609" height="390" alt="image" src="https://github.com/user-attachments/assets/138fc3c5-4ce8-4666-a0fe-91b788a618cd" />

 - Select 5: Change to manual windows updates
 - Select 9: Change timezone to Eastern
 - Select 6: Install updates - ALL

***

## Install VMware tools

 - In the host console, click the cog in the top right -> guest OS -> install vmware tools, this mounts to VM, then run in OS

***

## Sysprep

 - Using the link above, run the commands in order and ensure that all of them run correctly
 - remove the CD/ISO from the VM in VM settings in ESXI
 - Server19 VM has no MAC address in ESXI
 - change CDROM to Host Device
 - take a snapshot

***

## AD Setup

 - Commands Used:

`ssh administrator@10.0.17.4`

### Set Hostname and Network Configuration

`powershell# Rename computer to dc1`

`Rename-Computer -NewName "dc1" -Force`

### Verify network adapter name

`Get-NetAdapter`

### Set static IP configuration (adjust adapter name if needed)

`New-NetIPAddress -InterfaceAlias "Ethernet0" -IPAddress 10.0.17.4 -PrefixLength 24 -DefaultGateway 10.0.17.2`

### Set DNS to vyos initially

`Set-DnsClientServerAddress -InterfaceAlias "Ethernet0" -ServerAddresses 10.0.17.2`

### Restart to apply hostname change

`Restart-Computer -Force`

### Install Active Directory Domain Services

`Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools`

### Import AD DS Deployment module

`Import-Module ADDSDeployment`

### Install new forest

`Install-ADDSForest ``

    `-DomainName "yourname.local" ``

    `-DomainNetbiosName "YOURNAME" ``

    `-ForestMode "WinThreshold" ``

    `-DomainMode "WinThreshold" ``

    `-InstallDns ``

    `-SafeModeAdministratorPassword (ConvertTo-SecureString "YourSafeModePassword123!" -AsPlainText -Force) ``

    `-Force`

### Update DNS to Point to Self

`Set-DnsClientServerAddress -InterfaceAlias "Ethernet0" -ServerAddresses 10.0.17.4`

### Create DNS Records

`Add-DnsServerResourceRecordA -Name "vcenter" -ZoneName "yourname.local" -IPv4Address 10.0.17.3`

`Add-DnsServerResourceRecordA -Name "480-fw" -ZoneName "yourname.local" -IPv4Address 10.0.17.2`

`Add-DnsServerResourceRecordA -Name "xubuntu-wan" -ZoneName "yourname.local" -IPv4Address 10.0.17.100`

### Create reverse lookup zone

`Add-DnsServerPrimaryZone -NetworkID "10.0.17.0/24" -ReplicationScope "Forest"`

### Create PTR records

`Add-DnsServerResourceRecordPtr -Name "3" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "vcenter.yourname.local"`

`Add-DnsServerResourceRecordPtr -Name "2" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "480-fw.yourname.local"`

`Add-DnsServerResourceRecordPtr -Name "100" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "xubuntu-wan.yourname.local"`

`Add-DnsServerResourceRecordPtr -Name "4" -ZoneName "17.0.10.in-addr.arpa" -PtrDomainName "dc1.yourname.local"`

### Verify DNS records

`Get-DnsServerResourceRecord -ZoneName "yourname.local"`

`Get-DnsServerResourceRecord -ZoneName "17.0.10.in-addr.arpa"`

### Enable Remote Desktop

`Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name "fDenyTSConnections" -Value 0`

### Enable RDP through firewall

`Enable-NetFirewallRule -DisplayGroup "Remote Desktop"`

### Verify

`Get-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name "fDenyTSConnections"`

### Install and Configure DHCP

`Install-WindowsFeature -Name DHCP -IncludeManagementTools`

### Authorize DHCP server in AD

`Add-DhcpServerInDC -DnsName "dc1.yourname.local" -IPAddress 10.0.17.4`

### Create DHCP scope

`Add-DhcpServerv4Scope -Name "480-WAN-Scope" ``

    `-StartRange 10.0.17.101 ``

    `-EndRange 10.0.17.150 ``

    `-SubnetMask 255.255.255.0 ``

    `-State Active`

### Set DHCP scope options

`Set-DhcpServerv4OptionValue -ScopeId 10.0.17.0 ``

    `-Router 10.0.17.2 ``

    `-DnsServer 10.0.17.4`

### Complete DHCP post-install configuration

`Set-DhcpServerv4Binding -BindingState $true -InterfaceAlias "Ethernet0"`

### Restart DHCP service

`Restart-Service DHCPServer`

### Verify DHCP configuration

`Get-DhcpServerv4Scope`

`Get-DhcpServerv4OptionValue -ScopeId 10.0.17.0`

### Create Domain Admin Account

`New-ADUser -Name "yourname-adm" ``

    `-GivenName "YourFirstName" ``

    `-Surname "Admin" ``

    `-SamAccountName "yourname-adm" ``

    `-UserPrincipalName "yourname-adm@yourname.local" ``

    `-AccountPassword (ConvertTo-SecureString "ComplexPassword123!" -AsPlainText -Force) ``

    `-Enabled $true ``

    `-PasswordNeverExpires $true ``

    `-ChangePasswordAtLogon $false`

### Add user to Domain Admins group

`Add-ADGroupMember -Identity "Domain Admins" -Members "yourname-adm"`

### Verify membership

`Get-ADGroupMember -Identity "Domain Admins"`

`Verification Commands`

`powershell# Verify AD installation`

`Get-ADDomain`

`Get-ADForest`

### Verify DNS

`Test-DnsServer -IPAddress 10.0.17.4`

`nslookup vcenter.yourname.local`

`nslookup 10.0.17.3`

### Verify DHCP

`Get-DhcpServerv4Statistics`

### Verify domain admin account

`Get-ADUser -Identity "yourname-adm" -Properties MemberOf`

***

### END OF LAB