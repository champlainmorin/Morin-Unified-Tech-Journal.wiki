# Setting up ESXI
To begin, we had to access the IPMI for our server and plug in the installation media that contained ESXI 8.0 on it. 
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/6046b645-b483-4d43-a51b-8aca1d35b4a3)

Then we had to get to iKVM to remote into the machine from IPMI:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/7195f1a4-64ec-425f-89ed-6f3f899edb7a)

iKVM/HTML5 in IPMI to connect to the machine. Then press F11 to get into the boot menu, and then load the "UEFI: General UDisk 5.00."
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/462d290c-d590-43df-a273-55c08dbdb332)

Overwrote the larger drive in the drive selection to install ESXI 8.0.0.




Press F2

Navigate to Configure Management Network.

Then go to IPv4 Configuration and configure the proper IPv4 static address:

Now I log into the ESXi Host Client at that above IPv4 address:

And now I want to create a new datastore.

End result:

Now I want a virtual network, so I clicked the Networking tab and am now going to Add standard virtual switch:


Creating a new virtual machine:

In the above screenshot I had to upload ISO’s containing the installation media for getting the operating system onto any of my virtual machines. I just uploaded all the images that I found on the school’s X: drive that were in the 480 folder.

For installing Pfsense, I just left everything at its defaults and simply selected ZFS for filesystem and chose the only drive I had made for the virtual machine.


Webconfigurator setup for pfsense is above.
