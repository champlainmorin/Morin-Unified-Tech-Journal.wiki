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

## Reflection on Host Discovery
This whole process was fairly straightforward, as ping is something I was already fairly familiar with and I have dabbled with nmap on my own network. The only real trouble was re-figuring out how to do for loops in bash, so below I have left a few helpful resources for a few of the things that may prove useful later on.

Nmap CL Flags:
[nmap.org cl flags](https://nmap.org/book/port-scanning-options.html)

Bash Cheat Sheet:
[devhints on bash](https://devhints.io/bash)

# Port Scanning
Port scanning is a great way to get more information about a given host, like what services may be running on it and what common ports and their protocols that are being used. In this regard, nmap is your biggest friend as it has the ability to run a variety of port scans to check for things like common ports and services that might be running.

## Setting up RDP on Windows 10
Setting up Remote Desktop Connection is pretty easy through the GUI in Windows 10, simply start by opening the Settings app. Then navigate to System > Remote Desktop. Then enable RD on the computer and it should give you the required information for signing into the computer remotely via RDP.

## Connecting to a RDP Enabled Windows Device via Remmina
To install remmina, simply run "sudo apt install remmina" and then "remmina". Click the + button to add a new Remote Connection Profile, and then fil out the following:

Server: [The IP address of the Windows box]:3389

Username: [The username of a local user on that box]

Password: [The password of the local user on that box]

Then click "Save and Connect" and it should prompt you to accept a certificate, which after doing, will log you into the Windows machine.

## nmap Flag Use

Here are a few nmap flags and what they do!

### -sV

This performs service detection, to try and get additional information on the service running (like version and sometimes OS info). When run on a system that was running Windows Remote Desktop, I got back "Microsoft Terminal Services" and "OS: Windows".

### -A

This flag enables OS detection, version detection, scanning for scripts, and traceroute. Feels like A means all here and its a whole lot of information.

## Reflection on Port Scanning

Port scanning was pretty simple, so here are a few things to keep in mind: 

To scan a range of ports use "-p [start range port]-[end range port]". To scan a list of ports, you can separate each port after -p with a comma, and it will only scan the ports listed like a CSV. Everything else in Lab 2-2 was fairly plug and play, except for the setting the password of the local user on Windows, which can be done in PS via:

```Powershell
$pass = Read-Host -AsSecureString
Set-LocalUser -name "champuser" -Password $pass
```