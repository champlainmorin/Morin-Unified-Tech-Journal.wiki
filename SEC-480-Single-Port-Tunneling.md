# Two Kinds of Tunneling
To begin, there are two forms of tunneling. One is forward tunneling, which makes use of SSH'ing from the attacker to the target. The other is backward tunneling, which is makes use of SSH'ing from the target to the attacker, and is more complicated and more dangerous for the attacker.

# Forward Tunneling
Forward tunneling is more or less simple in concept, just map a target's port to a local one via SSH. Here is an example:

![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/201c464b-ceeb-4ed1-b734-5f6a16f6ea01)

In this above example, I mapped my local port of 9111 to the target's port 8923, with the following command: 

`ssh -N -L 0.0.0.0:9111:10.0.17.200:8923 [username]@10.0.17.200`

In theory, any set of ports can be mapped to any other set of ports, so you can simply swap out the "9111" and "8923" for whatever ports you want to target/use. And then after doing this, you can simply access your localhost to get access to the target's service on that port, like so:

![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/b912d38f-2ac4-4228-a789-257dbd05795d)

# Backward Tunneling
Backward tunneling is a tad more complicated, as it requires some nuance in order to better protect the attacker from opening oneself up to a counter-attack. 

## Setup

The first real step is SSH'ing into the target system first. From there, create an SSH key pair in order to SSH into the target from the attacking machine on an account on the attacker's computer that has restricted access. Use the following command:

`ssh-keygen -N "" -C [accountname] -f [fileoutputname]`

This looks like this in my example:

![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/ad97ec11-8016-4fe6-8bd2-3b12e0e09e89)

After that, copy the contents of the .pub file that was created. Now go back to the attacking machine and create a new user with the following command (make sure you are root by using `sudo su`):

`useradd -m -s /usr/bin/bash [accountname]` My account name was "throwaway".

Then su into the account by running:

`su - [accountname]` Mine looked like `su - throwaway`.

While in this account, I ran a bunch of commands I'll show in my example here:

![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/8d9e5895-94ce-4a4c-9e27-9e42d8838556)

Essentially, I created an .ssh folder in the new account's home directory, and then created the "authorized_keys" file in that .ssh folder. After doing so, I pasted the copied .pub file contents into the file, and promptly used chmod to limit access of the "authorized_keys" file to 600 and the .ssh folder to 700.

## Execution of the Tunnel

After doing all this, SSH back into the target from the attacking computer. then run the following command: 

`ssh -o StrictHostKeyChecking=no -T -R [local_port]:localhost:[target_port] [accountname]@[localIP] -i [privatekeyfilename]`

Here is my example of the above command:

![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/e78e9e43-888e-4f0e-a9e2-595c0a7ead61)

This should complete the tunnel, and on the local (attacking) machine, you should be able to access items on the target's port similar to the forward tunnel, like so:

![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/8fbf15fb-1cbf-45ae-8560-55303bde07e6)

