# Hacking Pippin!
So to start, I ran an nslookup on the known DNS server to find pippin.shire.org. So:

`nslookup pippin.shire.org 10.0.5.22` and got 10.0.5.25. 

## Nmap
After doing that, I ran an nmap -A scan against it to check out what it has running. Here is the result:
![image](https://user-images.githubusercontent.com/71420491/229401714-3908192a-aefb-4947-834f-15a788af6e8b.png)

## FTP Server
After messing around with FTP, I figured out how to ftp into the system, which I did with anonymous credentials, which was "anonymous" for the username and a bogus email address for the password, like "dwadawa@dwada.co". I then looked through the main directory with the `ls` command and found a not-protected folder called upload, which I `cd` into. I then used the FTP `put` command to upload my own file to this directory, which happens to be my own php script that has a few commands stored in it, which I used to reverse shell my way into the system. I could run the php script by simply navigating to 10.0.5.25/upload/morin5.php in a web browser, which yielded this result:
![image](https://user-images.githubusercontent.com/71420491/229402297-b75c0238-965c-4b41-b7aa-cf8d102686ee.png)

What you don't see is the part where it runs a reverse shell, because I didn't echo that part. There was also a file of note in the first directory of the FTP server, named LocalSettings.php, that had a password still in it.

## MySQL
I then found out that there was an SQL server running on here, which I discovered by `cat`ing the /etc/passwd file. I logged in to the MySQL server with the credentials I had found earlier in the FTP server, the file called LocalSettings.php, which had the root MySQL password. I then used my Database training to navigate through the MySQL database with the following commands:

```bash
mysql -u root -p 

SHOW DATABASES;
USE mediawiki;
SHOW TABLES;
SELECT * FROM user;

```

This gave me a list of the mediawiki users who were there, and their password hashes. There was Pippin, with a password hash, which I cracked in the next segment.

## Password Cracking
I had to do a little digging, but I ultimately found the right set of formatting and commands to get this working. I had to modify the hash string to remove a `:64:` string from the hash, so it would run in hashcat properly. This looked like this:

```bash
sha512:30000:64:7zMbdjXKrFDDq4CRF5q9ow==:49ImFWdWRVz2dCDsJPj+P0Xovz153VenjKk7npuK7u5xgo21IUh+eY0QH8fQxdH/Cjx3zxZyQcfNChAnP11GNg== (Original)
sha512:30000:7zMbdjXKrFDDq4CRF5q9ow==:49ImFWdWRVz2dCDsJPj+P0Xovz153VenjKk7npuK7u5xgo21IUh+eY0QH8fQxdH/Cjx3zxZyQcfNChAnP11GNg==    (Modified)
```

I then ran the following netcat command to get it cracked:

```bash
hashcat -m 12100 peregrinhash.txt -w4 -a0 rockyou.txt -o perecracked.txt
```

The `-m 12100` was for the specific type of hash that mediawiki uses by default, and then I inputted the rockyou.txt wordlist and outputted to a file called perecracked.txt. The `-w4` is the workload profile, and 4 is the highest setting (meaning it is the highest performance but also the most power heavy) and I was able to crack it in half an hour while my CPU redlined at 105 degrees Celsius (which I will not repeat). The `-a0` specified that the attack I was trying to do was a dictionary attack, and allowed me to feed in the rockyou wordlist. This resulted in me getting the password 'palentir'. 

## Result
With the cracked password, I attempted to SSH into root of pippin.shire.org, and to my surprise, that was it! I then got the flag for the the root and finished the assignment.

# Reflection
This week was a fun one, as I had the chance to put all of my combined skills to the test on a project that was pretty hands off. I managed to only need help really for the first part with FTP, as I have never touched FTP before, and I have always used SCP to copy files to and from another machine via CL. 

The administrator made the mistake of using the same password for his mediawiki account as his root password for the computer. He also made the mistake of allowing SSH into root, which I was able to do, but that still wouldn’t have stopped me from su’ing as root and using the password I cracked anyway.

Also the mistake of allowing anyone to access the FTP files from a browser, as people could simply upload executable code. Also the anonymous access thing just seems like a bad idea.
