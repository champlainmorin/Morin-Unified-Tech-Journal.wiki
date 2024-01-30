To begin, this is the same document that will be followed for both vyos01 and vyos02 setups. Just change things like priority to make sure that vyos01 is always the master.

# Starting Setup commands

* `show interfaces`
* `config`
* `set interface ethernet eth0 address 10.0.17.18/24`
* `set interface ethernet eth1 address 10.0.5.2/24`
* `set interface ethernet eth0 description WAN`
* `set interface ethernet eth1 description LAN`
* `set protocols static route 0.0.0.0/0 next-hop 10.0.17.2`
* `set system name-server 10.0.17.2`
* `set system host-name zach-vyos01` 
* `set system login user vyos authentication plaintext-password [passwordhere]`
* `commit` 
* `save`

I rebooted into GRUB and chose Lost Password Change in order to change the vyos password. VRID is 158.

* `set high-availability vrrp group WAN vrid 158`
* `set high-availability vrrp group WAN interface eth0`
* `set high-availability vrrp group WAN address 10.0.17.108/24`
* `set high-availability vrrp group WAN priority 200` # Have a higher priority to make it the master firewall.
* `commit` 
* `save`
* `run show vrrp` This command shows the configuration of the VRRP.



* `set high-availability vrrp group LAN vrid 10`
* `set high-availability vrrp group LAN interface eth1`
* `set high-availability vrrp group LAN address 10.0.5.1/24`
* `set high-availability vrrp group LAN priority 200`
* `commit; save`

# Setting up NAT on vyos:
## Setting up WAN to LAN rules for external computers to access our internal website.
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/c63a9093-3b1c-4670-a891-187e641de7fb)

## Setting up WAN to LAN rules for external computers to SSH into our webserver.
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/00ad6212-a2b5-4d81-845b-76aa770ef03b)

## Setting up LAN to WAN rules for internal computers to reach the internet.
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/3bd023dc-0a3c-486c-a46f-147a8abf034e)
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/5cb5f66d-32ed-475c-98f0-ec854004d8f6)

# Setting up DNS on vyos:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/81a232f1-7e7b-410d-9973-61082b0d74a0)
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/edecd3af-f203-4d28-a967-ba1fbd6701ce)




