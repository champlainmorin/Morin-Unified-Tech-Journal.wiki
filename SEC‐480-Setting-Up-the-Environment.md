# Setting up ESXI
To begin, we had to access the IPMI for our server and plug in the installation media that contained ESXI 8.0 on it. 
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/6046b645-b483-4d43-a51b-8aca1d35b4a3)

Then we had to get to iKVM to remote into the machine from IPMI:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/7195f1a4-64ec-425f-89ed-6f3f899edb7a)

iKVM/HTML5 in IPMI to connect to the machine. Then press F11 to get into the boot menu, and then load the "UEFI: General UDisk 5.00."
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/462d290c-d590-43df-a273-55c08dbdb332)

Overwrote the larger drive in the drive selection to install ESXI 8.0.0.


![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/f7006b1d-b427-4174-80e3-9fd0bb10f0e5)

Press F2 to configure the server. Navigate to Configure Management Network. Then go to IPv4 Configuration and configure the proper IPv4 static address: 
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/00f65869-3020-4d40-9060-a4ede3cf569d)


Now I log into the ESXi Host Client at that above IPv4 address in a browser and navigate to the storage tab:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/43964e33-9a89-4ad0-b2bf-841aff35f6a1)

And now I want to create a new datastore.
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/0b80b588-2481-45af-b517-de3db6d066ce)

Now I want a virtual network, so I clicked the Networking tab and am now going to "Add standard virtual switch":
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/ae53bad9-8751-4701-9fab-c18ab375b5d3)

Then I had to create a new port group that is attached to the newly created virtual switch:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/8f531ae5-f904-43ef-a6bb-84b903d12991)

Creating a new virtual machine, which I followed the defaults for:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/8fae8d4a-4749-496f-a936-5e8e77c079fb)

Giving the virtual machine network adapters and the ISO for pfsense:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/cb746528-8c55-4680-be49-5e6f87dddc08)

In the above screenshot I had to upload ISO’s containing the installation media for getting the operating system onto any of my virtual machines. I just uploaded all the images that I found on the school’s X: drive that were in the 480 folder.

# Setting Up Pfsense
For installing Pfsense, I just left everything at its defaults and simply selected ZFS for filesystem and chose the only drive I had made for the virtual machine.


Webconfigurator setup for pfsense is below:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/10f4ac2d-73e7-46d0-bef0-cc409a4a5479)

Set the DNS Resolver setting Outgoing Network Interfaces to WAN:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/634bdc4b-896e-4647-9bd3-a99b775185fa)

# Xubuntu Setup
Setting up Xubuntu was as easy as booting the installation media and following the directions to make a named administrator user. I then had to set my manual IP address settings in the following menu:

![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/e7f2b5a1-711a-4164-9384-ba3ce4689de3)

Then I had to set the hostname with the following command:

![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/2e6b3fc2-50ef-4a59-b0a1-85f5d63a2edf)



