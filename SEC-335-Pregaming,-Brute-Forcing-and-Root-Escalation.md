# Brute Forcing Passwords
First things first, create a password list of possible passwords to work with. For this, I used Kali's rockyou.txt list found in /usr/share/wordlists/ and then grepped out strings that had to do with the known username. Since I knew the username was samwise, I did the following:

```bash
cat rockyou.txt | grep sam -i | grep wise -i > sam.txt
```