# Helpful bash Commands for DNS Enumeration and Otherwise:

This command gets DNS names of IP addresses by giving nmap known DNS servers to use to get those names from. It also (thanks to the -Pn flag) doesn't try to do host enumeration, it just simply throws packets at everything without checking if it is an actual host or not.
```bash
sudo nmap -Pn [IP range or address] -p 53 --dns-servers [Known DNS server]
```

To do a DNS zone transfer use the command:
```bash
dig axfr [IP address of DNS server]
```
However, this will fail against secured DNS servers.

Link to the scripts in week03:
[https://github.com/champlainmorin/Morin-Unified-Tech-Journal/tree/main/SEC-335/Week03](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/tree/main/SEC-335/Week03)

## Reflection for the Week
All things considered, I really struggled with the bash programming portion this week, as I fought with variable types and such. Turns out that echo'd output which is saved to a variable and is separated by a space is not an array, but still technically a string. So I had to figure out how to parse that information with the cut command and iterate over the length of string by getting the amount of arguments that were passed to the first command, which ended up being 22. Then I did a for loop with seq from 1 to 22 and cut each iteration to get the IP and DNS name, before finally splicing the output together in a readable format.