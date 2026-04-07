# Milestone 5 - 480-utils.psm1

In a previous milestone, we installed powershell and powercli and accessed vsphere both interactively through commands such as Get-VM as well as through a .ps1 script of your own making. In this module we will make a powershell module that we will build upon over the course of the semester.

Powershell/PowerCLI is the mechanism we use to deploy and configure the virtual machine and its hardware. We can also do some interesting things through the VMWare Tools guest integration.

***

## Installing VSCode 

 - go into a powershell terminal by typing `pwsh` in the terminal line
 - `sudo snap install code --classic`

***

## Installing GIT

 - `git config --global user.name "hbalmes56"`
 - `git config --global user.email "hadley-rae.balmes@mymail.champlain.edu"`
 - `cd ~`
 - `git clone https://github.com/hbalmes56/SEC-480.git`
 - `cd /SEC-480`
 - `ssh-keygen -t ed25519 -C "hadley-rae.balmes@mymail.champlain.edu"`
 - `cat ~/.ssh/id_ed25519.pub`
 - `git remote set-url origin git@github.com:hbalmes56/SEC-480.git`
 - `git add .`
 - `git commit -m`
 - `git push`

<img width="624" height="324" alt="image" src="https://github.com/user-attachments/assets/d8f72143-7b5f-46f3-b564-843a4bae32a5" />

***

## PowerCLI

 - `mkdir modules`
 - `cd ./modules/`
 - `mkdir 480-utils`
 - `cd ./480-utils/`
 - `New-ModuleManifest -Path .\480-utils.psd1 -Author "hbalmes56" -RootModule '480-utils.psm1'`
 - `touch 480-utils.psm1`
 - `exit`

<img width="625" height="75" alt="image" src="https://github.com/user-attachments/assets/90d821bc-6db5-4a4c-b2ff-64571be4bb97" />

***

## Using VsCode

 - open VsCode and start the terminal

<img width="609" height="241" alt="image" src="https://github.com/user-attachments/assets/d361eff3-e2e3-4621-baee-2d9034d29a44" />

 - create a function that looks like this:

<img width="569" height="332" alt="image" src="https://github.com/user-attachments/assets/f063356e-649d-40f2-8f42-d625d50a9ac9" />

 - use `ctrl + s` to save the file
 - In the terminal, type pwd
 - enter the following: `$env:PsModulePath = $env:PsModulePath + ":/home/hadley/SEC-480/modules"`
 - ctrl + s again and re-open terminal
 - run `$env:PSModulePath`
 - finally, run `"/home/hadley/SEC-480/modules/480-utils" -Force`
 - you should be able to see your function work now

***

## Install PowerCLI

 - `Install-Module -name VMware.PowerCLI -Scope CurrentUser`

***

## Connect to VCenter

 - run the following: `480Connect -server "vcenter.hadley.local"`
 - be sure to run the `"/home/hadley/SEC-480/modules/480-utils" -Force` command before
 - log in with credentials to ensure it works

<img width="623" height="149" alt="image" src="https://github.com/user-attachments/assets/bde04c10-616e-4d8f-b055-77b3acee22e9" />

***

### END OF LAB