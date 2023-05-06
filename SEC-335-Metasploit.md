“msfconsole” to open metasploit-console. Exploit selection is fairly straightforward, you go through the directories for the applicable exploit, as they are often broken up by platform. If you aren’t sure about the platform, you can use a website like exploit-db.com to figure it out. To select the exploit, use “use” followed by the path to the exploit you want. In my case, for Nancurunir, I selected, “exploit/multi/http/phpmyadmin_lfi_rce”. From there, you have to configure the exploit, by typing “options” and then it gives you a list of options to configure. So I had to use “set” to set each option that was required, which in this case were the following:
* username
* * The username of the phpmyadmin account I was authenticating with
* password 
* * The password of the phpmyadmin account I was authenticating with
* rhosts 
* * The IP or URL of the server I am targeting


And then, after setting all these, I can type “run” or “exploit” to run the exploit. And this exploit then opens a reverse shell for me to connect to the host through the phpmyadmin exploit. Comparing this to my previous work in doing manual hacking, this is by far the most efficient way of completing a task. However, I do find it tedious to find the name of the specific exploit I am looking for, as I have yet to find something as convenient as searchsploit or exploit-db. 
