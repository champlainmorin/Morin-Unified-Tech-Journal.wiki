`show interfaces`
`config`
`set interface ethernet eth0 address 10.0.17.18/24`
`set interface ethernet eth1 address 10.0.5.2/24`
`commit save`
`set interface ethernet eth0 description WAN`
`set interface ethernet eth1 description LAN`
`commit save`
`set protocols static route 0.0.0.0/0 next-hop 10.0.17.2`
`set system name-server 10.0.17.2`
`commit save`
`set system host-name zach-vyos01` # This did not work.
`commit save`
`set system login user vyos authentication plaintext-password [passwordhere]` # This did not work.
`commit save`

I rebooted into GRUB and chose Lost Password Change in order to change the vyos password. VRID is 158.

`set high-availability vrrp group WAN vrid 158`
`set high-availability vrrp group WAN interface eth0`
`set high-availability vrrp group WAN address 10.0.17.108`
