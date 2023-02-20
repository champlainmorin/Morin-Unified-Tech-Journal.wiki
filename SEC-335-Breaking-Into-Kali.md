# Breaking into a Kali System (Physical Access)
During boot, enter the GRUB bootloader by pressing space. When hovering the first Kali option, press E. Then in that menu, in the first box, navigate to the line that says linux, append “init=/bin/bash” and do CTRL+X. This is where you can run the following commands:

“mount -rw -o remount /” to mount the filesystem. 

“passwd” To change root’s password.

“sync” 

“umount /” To unmount root.

Then feel free to power cycle the machine and login!
