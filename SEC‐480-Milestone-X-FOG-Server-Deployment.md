# Overview
In this milestone, we will be setting up a FOG server on our 10.0.17.0/24 network. This will then be used to capture a sysprepped image of an existing machine on the network.

## Setup
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/686a2b9e-2d4c-420f-befb-cdc923afb7c2)
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/a77297e6-d092-4ea1-b149-e83c19604504)
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/6f94a76d-8948-46aa-9e58-24e3cb36f31c)
Make sure the above hard disk drives are thin-provisioned, so they don't take up any undue space. And make sure to select the Rocky minimal ISO as the CD/DVD drive option.
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/9b80d76c-ba2a-434a-817e-b5221e97e8e1)
Now it's on to installing Rocky, like above. Make sure to install it onto the 16GB drive. I then sysprepped the image with a script that can be found here: https://github.com/champlainmorin/Morin-Unified-Tech-Journal/blob/main/SEC-480/sysprep-scripts/rocky-server.sh 

Make sure to configure the second drive like so:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/f2774bae-99ba-4157-acf7-53dbf772efb0)
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/76e56d88-eeae-4e29-92dc-f5b8a0193284)
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/72e8abb1-1eff-4f5f-af86-9a5bef696fce)


Now we can make a snapshot of this sysprepped image like so:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/3c8a8300-2cf2-4d97-836a-9b52a27b411e)
Now it is possible to create a linked clone of this snapshot (I named my new VM FOGserver), like so:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/21b26710-7bdb-43d2-b3e5-2452dbcde9d0)

## Configuring FOGserver
* `hostnamectl set-hostname FOGserver` To set the hostname.
* `sudo useradd fog` To create the fog user.
* `sudo usermod -aG wheel fog` To give the fog user sudo privileges.
I then edited the networking via `nmtui` to change the connection to look like this:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/c804cd88-3b7d-4ffb-bbb8-3c41086bed03)
I then created a DNS A record for my FOGserver like this:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/60e7aee2-b8c9-4f9a-bf06-aec1a67cf374)
After that, I downloaded FOG and got into root:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/386d9428-13c3-4acb-a7e8-95e9932f796f)
Then I ran the following:
* `yum install tar`
* `tar xvzf 1.5.10.tar.gz`
* `cd fogproject-1.5.10/bin`
* `./installfog.sh`

Then just pick the desired options for installation, most are good at their defaults.

## Configuring AD
Just make sure to set DHCP settings 66 and 67 to the following:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/54144fd9-8dd4-40c9-a130-62351e1733d5)

## FOG Website
The fog site can be accessed by going to `fog.morin.local/fog/management/`. Then, with the computer you want to capture, PXE network boot via the boot menu. Then you should be prompted with FOG, and choose the option to register the host. Then after that is done, you should be able to see the new host in the hosts menu of the website:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/5036629b-f830-4a5c-9b70-e4234561ca7e)
Under the tasks options in the hosts table, you can click the capture icon in order to schedule an image capture of the computer (just make an empty image first in the images section of the website and associate the empty image with the host in the host management interface for the given host), and then the next time that computer network boots the FOG server will begin capturing an image of that computer. The same thing can be done to deploy a previously captured image.

## VCenter Configs
Make sure that in the VM settings, the firmware is set to EFI and that secure boot is disabled.
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/98a3d34a-ec4d-4f8e-9838-fa45253e7f78)
