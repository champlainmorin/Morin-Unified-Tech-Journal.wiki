# Password List Generation
First things first, create a password list of possible passwords to work with. For this, I used Kali's rockyou.txt list found in /usr/share/wordlists/ and then grepped out strings that had to do with the known username. Since I knew the username was samwise, I did the following:

```bash
cat rockyou.txt | grep sam -i | grep wise -i > sam.txt
```

This put the generated list through a filter which was then outputted to sam.txt. This list had around 30 passwords to try. Next step was a little more challenging.

# Hydra Brute Forcing
The first step to this was fixing Hydra to work with the old version of Linux I was attacking. In order to do this, I changed some settings in the /etc/ssh/ssh_config file. I had to append this under "Host *" and then restart the ssh service:

```bash
Host *
    HostKeyAlgorithms ssh-rsa,ssh-dss
```