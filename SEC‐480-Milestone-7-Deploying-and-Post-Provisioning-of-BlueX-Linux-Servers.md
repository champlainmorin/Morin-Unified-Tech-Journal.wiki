# Overview 

# Setup
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/1b0a77c4-2713-402f-98db-5f70d4cd7703)
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/4410a423-5dfd-4c30-bf51-0863cab8f165)
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/980ede72-28e6-44e1-9354-63254dc96a37)
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/d1281d38-96f5-41df-b31c-8568fb4b21a2)
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/16e2db97-394a-4201-a30a-2279ddee3061)
Log into the new machine as root, and run the following:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/448b1ee5-100b-49e4-9846-dffbeab6fe1b)
Then logout and log into the user account:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/61c6c026-8d97-4f1e-9fdc-b097c6d8a7cb)
In the above, I also downloaded wget and a sysprepping script, which will then be run by doing the following:

`sudo su`

`/bin/bash rhel-sealer.sh`

Then I took a snapshot of the machine after it turned off:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/bf0d9efa-9b89-4190-9b10-df308381c54c)

# Setting up PfSense Rules
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/22745a1a-46dd-4dc9-8142-f4f3a14ff085)
We must create a new gateway for getting to the BLUEX network, like so:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/078ea19a-d66f-4f7e-aa4b-2049bf365284)
We also need a new static rule, which can be got to by clicking on "Static Routes":
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/1d87bb0b-ff5d-4f27-aa08-31fac034f3f4)
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/694e8e83-681f-4b82-81f5-a0986624f105)

Ansible scripts and more can be found here:
https://github.com/champlainmorin/Morin-Unified-Tech-Journal/tree/main/SEC-480/ansible



