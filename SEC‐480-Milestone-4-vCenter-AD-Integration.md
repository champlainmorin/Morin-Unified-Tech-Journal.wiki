# Milestone 4.1
## SSH'ing into the Domain Controller
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/e141256f-eb1f-4355-bdf7-209c918d3655)

## Installing AD Certificate Authority
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/44b5b09e-fa49-420c-852c-d6054a2ca044)
Restart the Domain Controller after this step.

## Setting Up a New Organizational Unit (OU)
I am creating a new OU for all user accounts here:

![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/466c5ae2-33cc-467f-bc02-7c7cffc14695)
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/a5a3f486-3a4c-4c30-98cb-11018f100612)
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/cfd3fbfb-88c3-4313-9249-3d0d304c4fc3)

### **CORRECTED OU LAYOUT IS BELOW:**
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/08306c9c-b928-42b2-a59d-fd0e4d979e44)


## Setting Up New User Accounts
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/6adca083-37bd-4394-9108-192894e3f5f5)

## Setting Up New Security Group
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/25e1629e-bad0-438a-9ba9-c5592d2e7e43)


## vCenter Joining AD
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/f8e3e422-a934-4f76-9f1b-50c00a3be31a)
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/ef940c09-9ada-4c2e-ab03-5004cbbe9515)
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/30910d85-a421-4d8b-a9ac-9c0aebdbb49d)
Have to reboot the node for the AD join to take effect.
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/2f34dd4c-0ef5-4655-92ec-70af93559fcc)
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/5755effa-092b-4330-920a-01a8e5c0ad7b)
After waiting an inordinate amount of time for the website to come back online, you go over to Configuration again in the Administration tab, and go to Identity Provider:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/efc027a2-c1e7-40ab-8d9f-5ea8d72095f0)

## Getting the Certificate from DC
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/9326dd23-8807-419f-b14e-9fac6bb77c56)
Copied the `BEGIN CERTIFICATE` line all the way to the `END CERTIFICATE` line, inclusively, and put it in a file called `ldapcert.cert`.
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/eddcdb96-261d-4583-b586-df671b81ea79)

## Adding Identity Source to vCenter
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/f8673bd1-3428-41c4-8450-fbbb089b7afb)
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/90c47172-004e-46ae-8a76-abddac547733)

## Adding AD Security Group to Administrators on vCenter
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/fb6d7a77-10fa-4306-8ef9-f97b59556b73)
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/282de0ba-ce64-4a00-9703-159aead0b1a0)
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/cdacea88-5df6-44ab-b5f2-c0ed1a674904)
After that, make sure to restart the vCenter machine, and also make sure that your user is added to the security group:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/a3a998e6-75a4-4bd0-a3ea-b033d06d2520)
Also make sure to move your Domain Admin user to the `Accounts` OU if that hasn't been done yet. Then you should be able to log into vCenter with your domain user credentials.
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/ee7b1646-2753-4898-9912-75d39b731987)
The command to move your domain user is the following: `Get-ADUser -Identity zach-adm | Move-ADObject -TargetPath "OU=Accounts,OU=480,DC=morin,DC=local"`

# Milestone 4.2
On my `xubuntu-wan` machine, I ran the following:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/97e31fdf-d858-4142-9729-0d86dfcdc78c)
`sudo apt install ansible`
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/23f994b8-65fa-4581-9039-c520842660b6)
The above is to install Powershell, then use the command `pwsh` to enter it.
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/6e6d52e1-5ec0-4a64-9ef6-f314af31e660)
Then make sure to configure Powershell with the above commands.

## Connecting to VI Server via Powershell
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/02624548-ce45-400f-a4bc-684e6fd82793)


## Creating a Full Clone of DC01 (Windows Server GUI 2019)
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/e3dc8aa4-5c73-4dcd-b318-083532f238a2)
To create a linked clone, simply skip the steps where you create a new VM and deleting the linked clone.

## Creating a Full Clone of 480-fw (pFsense)
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/76327a1c-7f85-4fb8-ad0e-eb9c21d77cc6)

# Milestone 4.3
Create a new folder for PROD (production), and BASEVM (self-explanatory).
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/842b0484-6d27-4504-bb6f-7c10eeba2cef)
Then put the corresponding VMs in the proper folders, the base VMs in the BASEVM folder and the currently in use VMs in the PROD folder:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/555e65a6-1d8a-4e48-8fc7-f11b8496e9d9)
Now, create a VM for Ubuntu, the same way we created the Xubuntu machine in the first milestone. Then put that VM in the BASEVM folder. On the new Ubuntu machine as root, I ran the following commands for disabling IPv6:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/28a7f044-c46f-4b8e-9868-9c1bce175dc3)
I then ran the RangeControl script to prep the machine for being cloned with the following command:

`wget https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/ubuntu-server.sh && sudo bash ubuntu-server.sh`

All that's left now is to simply shutdown the machine, make a snapshot, and then clone the VM.

## Linked Cloning Ubuntu VM
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/fd0aecce-cdf0-4b6c-83e9-f273c1854936)
Then put the new `awx` VM onto the right network with the following commands:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/495509f6-ec93-415d-b596-856d14f69f97)
The following image shows the new `awx` VM getting an IP address via DHCP and is able to ping DNS records correctly:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/61e29ed4-7b45-4f2c-b2a7-401e6ca22b21)

