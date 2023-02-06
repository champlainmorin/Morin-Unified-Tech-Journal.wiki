# Helpful bash Commands for DNS Enumeration:

This command gets DNS names of IP addresses by giving nmap known DNS servers to use to get those names from. It also (thanks to the -Pn flag) doesn't try to do host enumeration, it just simply throws packets at everything without checking if it is an actual host or not.
```bash
sudo nmap -Pn [IP range or address] -p 53 --dns-servers [Known DNS server]
```