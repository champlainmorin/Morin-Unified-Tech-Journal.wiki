# Two Kinds of Tunneling
To begin, there are two forms of tunneling. One is forward tunneling, which makes use of SSH'ing from the attacker to the target. The other is backward tunneling, which is makes use of SSH'ing from the target to the attacker, and is more complicated and more dangerous for the attacker.

# Forward Tunneling
Forward tunneling is more or less simple in concept, just map a target's port to a local one via SSH. Here is an example:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/201c464b-ceeb-4ed1-b734-5f6a16f6ea01)
In this above example, I mapped my local port of 9111 to the target's port 8923, with the following command: 

`ssh -N -L 0.0.0.0:9111:10.0.17.200:8923 [username]@10.0.17.200`