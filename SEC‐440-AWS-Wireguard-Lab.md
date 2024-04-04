# Overview

This lab involves setting up a Wireguard VPN between our local xubuntu-lan computer and a new AWS Ubuntu Peer instance. 

# Step 1: Create an AWS Ubuntu Peer
Create an instance with the following settings:
* Name: Morin-Ubuntu-Peer
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/9f2d8086-b3c6-4f48-8e00-03b688eccba8)
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/b80d02d2-5262-41a4-894e-3e63eb38f496)

Then launch the instance. Then, in the Instances tab, click on the new instance and get the public IP of the instance for SSH'ing into the server. Like so:

![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/c6f75d23-2cdd-4d17-a53f-aba8e4732e09)

# Step 2: Installing and Configuring Wireguard 
Run `sudo apt update` on both xubuntu-lan and the AWS Ubuntu machine. Then install Wireguard on both:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/4acf6d04-cdc8-4421-b006-e6b9a50487aa)

Then create a key pair on both the AWS and local computers like so:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/defb0367-b8c8-4874-907c-904d433c0d70)

Then create a `wg1.conf` file in the current `/etc/wireguard/` directory and insert the following into them:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/6b5ac9db-e330-466e-8b7f-4d9d39b9b21e)

Make sure that for the `[Peer]` section, you put the public key of the opposite server (the local machine's public key when editing the config of the AWS machine). Also, in the `[Interface]` section, use the private key that was created on that computer.

Then go back into the Security Groups section of the EC2 Dashboard and update the security group you are using for the Ubuntu peer and add the following two rules:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/f42b9b79-9386-4346-b705-12d53b5ff476)

Then enable Wireguard by running `wg-quick up wg0` on both computers after configuring the wg0.conf file. Then you can run `wg show` to check if everything is working as intended:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/569ad24b-2a15-4ac2-8001-aa08bd9581c5)

### Proof of SSH from AWS to xubuntu-lan
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/94e76054-35db-42a3-9730-7a85a703587b)

# Step 3: Configuring Apache on AWS Ubuntu Peer
Firstly, I ran as root `apt install apache2 -y` in order to install Apache on my AWS computer. Then I created an `index.html` file that looked like this:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/9d9b4a57-0da3-4528-964c-2a545756bc1c)

I then edited the `/etc/apache2/ports.conf` file to change the port the AWS computer listens for traffic from 80 to 8080.
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/e7f9b848-b4a5-4530-a894-5f16b6c57a50)

I then restarted Apache2 on my AWS computer as root with `systemctl restart apache2` and then curl'd the webpage from my xubuntu-lan machine and got the following output:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/15f8cdc6-a893-4f9b-94c2-f63a18caaf37)

# Step 4: AWS Ubuntu Peer to web via xubuntu-lan Forwarding
I updated both `wg0.conf` files to look like this:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/8f10d69c-6788-417f-aa61-85b0ddb6ffcd)

### Proof of curl'ing 10.0.6.0/24 from AWS Ubuntu Peer
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/c788730b-c7ca-42d5-bfa2-881547095131)

# Reflection

This was supposed to be a fairly straight-forward and simple lab, but I had made a few mistakes:
* Make sure to always have the right IP addresses, especially when things change like if the lab runs out of time and you have to restart. The IP of the instance will change.
* Make sure the keys are in the right places, and not messed up anywhere. You have to make sure all four keys are assigned to the right locations, and don't mix up private and public keys.
* Don't confuse endpoints and allowed IPs like I did, and don't forget that endpoints want ports whilst allowed IPs want subnets.


