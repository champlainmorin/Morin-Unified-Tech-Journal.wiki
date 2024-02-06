Remember to add a new virtual interface in vCenter for the vyos machines for the OPT network.

* Firstly, set up the two new OPT firewalls correctly, that is step one. 
* Step 2 is reconfiguring the web01 machine to have the hostname displayed on the index HTML page.
* Step 3 is setting up the new web02 machine.

# Config for Vyos01

* `set interfaces ethernet eth2 address 10.0.6.2/24`
* `set interfaces ethernet eth2 description OPT`
* `set high-availability vrrp group OPT vrid 20`
* `set high-availability vrrp group OPT interface eth2`
* `set high-availability vrrp group OPT address 10.0.6.1/24`
* `set high-availability vrrp group OPT priority 200`
* `set service dns forwarding allow-from 10.0.6.0/24`
* `set service dns forwarding listen-address 10.0.6.1`
* `set nat source rule 40 description "OPT>>WAN"` For getting ha01 and ha02 to the internet.
* `set nat source rule 40 outbound-interface eth0`
* `set nat source rule 40 source address 10.0.6.0/24`
* `set nat source rule 40 translation address masquerade`
* `set nat destination rule 10 translation address 10.0.6.10` updates the original rule.
* `set nat destination rule 10 description HTTP>>OPT>>WEB01-02`
* `set nat destination rule 10 inbound-interface eth0`
* `commit; save`

# Config for Vyos02

* `set interfaces ethernet eth2 address 10.0.6.3/24`
* `set interfaces ethernet eth2 description OPT`
* `set high-availability vrrp group OPT vrid 20`
* `set high-availability vrrp group OPT interface eth2`
* `set high-availability vrrp group OPT address 10.0.6.1/24`
* `set high-availability vrrp group OPT priority 100`
* `set service dns forwarding allow-from 10.0.6.0/24`
* `set service dns forwarding listen-address 10.0.6.1`
* `set nat source rule 40 description "OPT>>WAN"` For getting ha01 and ha02 to the internet.
* `set nat source rule 40 outbound-interface eth0`
* `set nat source rule 40 source address 10.0.6.0/24`
* `set nat source rule 40 translation address masquerade`
* `set nat destination rule 10 translation address 10.0.6.10` updates the original rule.
* `set nat destination rule 10 description HTTP>>OPT>>WEB01-02`
* `set nat destination rule 10 inbound-interface eth0`
* `commit; save`

# Configuring Ubuntu Netplan
As root, open /etc/netplan/00-installer-config.yaml in order to configure networking:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/654aa00a-71a8-445b-a3e5-4f5b12b9713b)
Above is ha01 and below is ha02:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/d02d81c6-7b61-4772-8ecb-382105db612a)


# HAProxy (Same for both ha01 and ha02)
* `sudo apt install haproxy`
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/3c567b42-4efd-41fb-b6d5-132b6ef14164)

I appended to /etc/haproxy/haproxy.cfg:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/d7d37633-45db-4b05-ac1d-e91b7ed5b63a)

Then run:
* `sudo systemctl restart haproxy`

# Setting up VRRP on Ubuntu
* `sudo apt install keepalived`

Then create this config file in the specified location and restart the service:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/86e1dda9-3b29-467d-92e5-0cff78f1a6da)
Above is for ha01 and below is ha02:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/edfc6120-9098-4425-93ca-f13f6009c537)



