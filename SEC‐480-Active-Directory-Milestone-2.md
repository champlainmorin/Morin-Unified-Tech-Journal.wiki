# Initial Setup
Create a basic VM with thin provisioning for storage and an ISO for Windows, along with making sure it has an internet connection. Then go through the installation process, but when it asks you for a password, instead input `CTRL+SHIFT+F3` to enter audit mode.
Open Powershell and run `sconfig` to get this menu:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/362386da-2ac1-4b2c-86f8-a3958bfdf300)
Then make changes to set updates to manual only, set the date and time to USA Eastern, and then run the updater. The last of these can be done by selecting option 6 and looks like this:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/66bed2ac-9832-4889-bbe4-131bbca42b27)

Make sure to spam the "Enter" key to make sure it actually starts downloading and installing.

# Installing VMWare Tools
In the ESXI website, make sure to click on the VM you want to install the tools on and then follow the prompt that comes up for installing the VMWare tools.
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/f935bad3-2e28-44fc-9515-c52d12551c4b)

# Sysprepping the Domain Controller
On the machine to be sysprepped, download the following file (using the `curl` command with the `-o` flag specifying an output file) https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/windows/windows-prep.ps1 and then uncomment all of the lines pertaining to the creation of a deployer user. Then run the script in Powershell. This should result in the shutting down of the VM:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/6cf7c625-bce8-4a2a-8880-2f84c1b618d8)
Then in the ESXI, click on the VM and go to "Edit settings" and make sure to disconnect any not necessary additional drives like the ISO file. After that, right click on the VM again and go to "Screenshots" and take a screenshot:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/83331387-4882-4e91-aaf9-5a190aea3f5f)

# Setting up the Domain Controller
Firstly, let's move the VM to my local network and then configure the networking for the VM in Windows:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/17aa21a3-7e2d-48e4-9b6a-454bf9478020)

I then renamed the computer to something more memorable and descriptive:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/36bb45ac-8a29-4728-a101-fa39a1896c0b)

Now we can SSH into the computer from our xubuntu-wan virtual machine:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/883ddc51-d47f-4049-ab3c-ebd0fe130bf3)

Here is how to install Domain Services via Powershell:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/2516d0ab-660a-40c8-a448-c6f15ca9d765)

## Setting up DNS
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/e357684e-cefb-4648-b0d2-18e645ef8aaf)

Here is some of the DNS pointers and Domain Admin user account creation:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/da0f36f2-eee3-49a9-a1a3-7884508b8215)

## Setting up DHCP
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/6b33db1c-7e8c-4916-a16a-decbc0173cb2)
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/9c64b5fe-fda4-4b7b-8837-e79cf69d2147)
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/155b8680-2ce5-4d01-9f04-363fcc68fb19)

## Setting up RDP
There really isn't a nicer way to implement RDP, so I had to just edit the Registry and change the firewall.

![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/633e9d34-b9f3-4a55-9ccd-bd1c581f4ee2)



