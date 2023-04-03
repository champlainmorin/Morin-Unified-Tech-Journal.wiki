# Hacking Pippin!
So to start, I ran an nslookup on the known DNS server to find pippin.shire.org. So:

`nslookup pippin.shire.org 10.0.5.22` and got 10.0.5.25. 

## Nmap
After doing that, I ran an nmap -A scan against it to check out what it has running. Here is the result:
![image](https://user-images.githubusercontent.com/71420491/229401714-3908192a-aefb-4947-834f-15a788af6e8b.png)

## FTP Server
After messing around with ftp, I figured out how to ftp into the system, which I did with anonymous credentials, which was "anonymous" for the username and a bogus email address for the password, like "dwadawa@dwada.co". I then looked through the main directory with the `ls` command and found a not-protected folder called upload, which I `cd` into. I then used the FTP `put` command to upload my own file to this directory, which happens to be my own php script that has a few commands stored in it, which I used to reverse shell my way into the system.