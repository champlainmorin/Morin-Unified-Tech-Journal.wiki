# Setting up web01

## Setting up Networking
To begin, we need to get the web01 server online, and we can do this through trusty nmtui.
* sudo nmtui

Then we have to configure it like so:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/2947a66b-c10b-4370-bd3c-e6f95e338c3c)

The next step is then updating the yum repository with the following command:
* sudo yum update

## Setting up Apache

After that, it is finally time to install httpd in order to get Apache on the system:
* sudo yum install httpd

And also make sure to enable and start it:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/87883e4d-3048-407a-bd6f-058e058f10ca)
