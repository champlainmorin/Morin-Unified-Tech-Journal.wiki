# Host Discovery Recon
Performing host discovery can be done with a multitude of tools, from simple ICMP pings to using nmap to do TCP and UDP scans of hosts on a network. So let's say a host blocks ICMP requests, if that host has an open web server operating on a given TCP port, then it can still be found via nmap. Here are a few examples of scripts to get host addresses:

ping with output to sweep.txt file:
```bash
for ip in $(seq 2 50); do ping 10.0.5.$ip -c 1 -W 1 | grep icmp_seq |
grep -E "10.0.5.[0-9]|10.0.5.[0-9][0-9]" -o; done > sweep.txt
```

fping with output to sweep.txt file:
```bash
for ip in $(seq 2 50); do fping 10.0.5.$ip -t 100 | grep alive | grep -E "10.0.5.
[0-9]|10.0.5.[0-9][0-9]" -o; done > sweep.txt
```

nmap with output to sweep.txt file:
```bash
for ip in $(seq 2 50); do sudo nmap -sn 10.0.5.$ip | grep -E "10.0.5.[0-9]|10.0.5.[0-9][0-9]" -o; done > sweep.txt
```

# Reflection
This whole process was fairly straightforward, as ping is something I was already fairly familiar with and I have dabbled with nmap on my own network. The only real trouble was re-figuring out how to do for loops in bash, so below I have left a few helpful resources for a few of the things that may prove useful later on.

Nmap CL Flags:
[nmap.org cl flags](https://nmap.org/book/port-scanning-options.html)

Bash Cheat Sheet:
[devhints on bash](https://devhints.io/bash)