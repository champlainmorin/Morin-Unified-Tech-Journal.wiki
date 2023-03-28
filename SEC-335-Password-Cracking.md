How to grab password hashes, Can you extend the example to grab only those shadow accounts that have a hash?  Some lines don't even have a hash.

You can grab password hashes by looking at the shadow file and grabbing the information after the $6$ that indicates the algorithm. You can grep out this information by grepping the information after the algorithm and then sed’ing out the excess information. And then you can write a program to not include lines that lack a hash.

The format of the shadow file, with emphasis on username, algorithm, salt and hash.  
the use of unshadow

Unshadow is a command that is bundled with John the Ripper, and it is used with a passwd file and an shadow file like so: unshadow passwd shadow 
This creates an unshadow file that bundles the information of shadow and passwd, like the username, algorithm used (usually sha512 indicated by $6), then the salt and hash with the given salt. These items are separated by dollar signs. 


Cracking with John the Ripper


Cracking with John is quite simple, just use the following syntax:


`john [unshadow file] --wordlist=[wordlist path]`


Cracking with Hashcat
Hashcat is more efficient than john, and it can be used like so: 


`hashcat -m 1800 -a 0 -o [output file name] [unshadow file name] [wordlist file name]`


https://hashcat.net/wiki/doku.php?id=hashcat has shadow references like `$6$`.


## Reflection
I spent a lot of time fixing git, which isn't totally related. But the real trouble is simply waiting for calculations to finish, because it takes so long for a computer to crack a password. It takes six hours, which doesn't exactly flow with my work style.