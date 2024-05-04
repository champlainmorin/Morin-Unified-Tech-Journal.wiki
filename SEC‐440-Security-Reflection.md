# VRRP Priority War
1. Considering that there is probably a maximum value for VRRP priority, it would make sense to use it. This is because if another computer somehow connected to the network and set up their own VRRP firewall with a higher priority, it would take precedence over my own official ones. This could be a security risk.
2. A solution would be to do two things, lock down the network such that only my computers could ever be on it, and also set the priority for the master router to be the highest it can possibly be.

# Greater Limits on Incoming Network Traffic
1. I don't recall if I set up the blacklist on the routers, such that all incoming packets would be denied unless a rule specified otherwise. This is a wise practice, just to make sure that no unwanted packets make it to the network. I also may have been too lenient on the rules I did create, which could cause some unwanted interaction. 
2. Make sure that there is, in fact, a blacklist in place for this so no packets make it through unless they are ruled to be there.

# More Secure SSH Rules
1. I should have made it so that the SSHd needed a key to allow access to the VyOS firewall. This is because it is simply more secure than just a password.
2. Implement a key requirement for SSHing into the server.