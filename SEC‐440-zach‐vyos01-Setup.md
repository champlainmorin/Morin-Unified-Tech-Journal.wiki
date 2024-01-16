* `show interfaces`
* `config`
* `set interface ethernet eth0 address 10.0.17.18/24`
* `set interface ethernet eth1 address 10.0.5.2/24`
* `set interface ethernet eth0 description WAN`
* `set interface ethernet eth1 description LAN`
* `set protocols static route 0.0.0.0/0 next-hop 10.0.17.2`
* `set system name-server 10.0.17.2`
* `set system host-name zach-vyos01` # This did not work.
* `set system login user vyos authentication plaintext-password [passwordhere]` # This did not work.
* `commit` 
* `save`

I rebooted into GRUB and chose Lost Password Change in order to change the vyos password. VRID is 158.

`set high-availability vrrp group WAN vrid 158`
`set high-availability vrrp group WAN interface eth0`
`set high-availability vrrp group WAN address 10.0.17.108/24`
`set high-availability vrrp group WAN priority 200` # Have a higher priority to make it the master firewall.
`commit` 
`save`
`run show vrrp`

`set high-availability vrrp group LAN vrid 10`
`set high-availability vrrp group LAN interface eth1`
`set high-availability vrrp group LAN address 10.0.5.1/24`
`set high-availability vrrp group LAN priority 200`
`commit; save`

