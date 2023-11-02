# Lab - Windows Admin Center

* Remember the popup for the Windows admin center anytime the Server manager boots up? Lets try it out! This will allow us to view and control machines from anyone in a network. We are also going to set up a eric.local network across two window server machines and one workstation.

***

## AD01
```
## This needs to be put on the LAN network
## IP: 10.0.5.5/24
## Default gateway: 10.0.5.2
## DNS: 10.0.5.2, 8.8.8.8
```

* Open up the server manager and add roles/features
  * Click the Active Directory Domain Service
  * Accept all defaults
  * A yellow flag will light up to finish the setup
  * Create a new forest called name.local

* You can now open active directory users and computers.
  * Create a name-adm account and add it to the Domain Admins group

***

## FS01
```
## This needs to be put on the LAN network
## IP: 10.0.5.7/24
## Default gateway: 10.0.5.2
## DNS: 10.0.5.5, 8.8.8.8
## Change domain to name.local
```

***

## FS01
```
## This needs to be put on the LAN network
## IP: 10.0.5.8/24
## Default gateway: 10.0.5.2
## DNS: 10.0.5.5, 8.8.8.8
## Change domain to name.local
```

***

# Windows Admin Center Setup

* On FS01 open server manager and click the link to the admin center
  * There's a download link and accept defaults for the install wizard
  * A webpage has been opened that can be seen by going to HTTP://eric-fs01.eric.local:433
  * Because all machines setup are on the eric.local network we can search them up just by searching the device name.
  * You may notice wks01 is being a bit weird, that's ok we will deal with it later.


***

## Deliverable 1

![image](https://github.com/FlameSpyro/Tech-Journal/assets/70916199/6533b8d2-ab3c-4f87-b7f6-352d0bb26db6)

## Deliverable 2

* Clicking on settings or any machine allows us to view the machines
  * Under the extensions tab you can add Active Directory and DNS 
  * Under tools we can click the tools to view the computer folder
  * DNS will do the same
![image](https://github.com/FlameSpyro/Tech-Journal/assets/70916199/fcdaab25-f1d8-4e18-9c6d-15805ae93230)

![image](https://github.com/FlameSpyro/Tech-Journal/assets/70916199/b5010da8-2048-4c01-b38c-17f88c9d2b5c)

## Deliverable 3

* Under tools, powershell can be clicked on and interacted with by using logged in password
```
whoami
hostname
```
![image](https://github.com/FlameSpyro/Tech-Journal/assets/70916199/d185a56a-af55-4019-87aa-c83ddf8e1b32)


## Deliverable 4 

* So we try to view wks01 but oh no we get a common connection error. Time to dive into GPO

* On AD01 open group policy management
  * Create a new GPO under the eric.local domain
  * Under the WMI folder create a new one
  * Under default name space enter `select * from Win32_OperatingSystem where Product Type = "1"`
  * Once saved you can go back to the GPO and add the WMI in its own setting tab
  * Add Domain Users and Domain Computers. Remove Authenticated users.
  * Under the Delegation Tab add Authenticated Users to that list
  * Give them Read only privileges
 
* Edit the GPO policy
  * Under Computer Configuration>Preferences>Control Panel Settings>Services add WinRM to automatically start service
  * Go to Computer Configuration>Windows Settings>Security Settings> Windows Defender Firewall>Inbound Rules
  * Create a new rule, choose predefined and choose Windows Remote Management
  * Uncheck public
  * Choose allow connection

* Wks01 enter gpupdate to apply new gpo policy
  * You can now log into the machine just be sure to enter the username like this ERIC\eric-adm in order to gain access.
  * You can view rdp sessions and RDP from any machine for the final screenshot

![image](https://github.com/FlameSpyro/Tech-Journal/assets/70916199/4ce8fab3-1da4-46ba-a16c-652b92068a05)


