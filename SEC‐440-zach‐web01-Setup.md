# Setting up web01

## Setting up Networking
To begin, we need to get the web01 server online, and we can do this through trusty nmtui.
* `sudo nmtui`

Then we have to configure it like so:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/2947a66b-c10b-4370-bd3c-e6f95e338c3c)

The next step is then updating the yum repository with the following command:
* `sudo yum update`

## Setting up Apache

After that, it is finally time to install httpd in order to get Apache on the system:
* `sudo yum install httpd`

And also make sure to enable and start it:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/87883e4d-3048-407a-bd6f-058e058f10ca)

## Setting up SSH
First off, we need to make sure that sshd is on, and we can do that with:
* `sudo systemctl status sshd`

After doing that, we can configure no root login via editing the sshd_config file like so:
* `sudo vim /etc/ssh/sshd_config`

And changing the `PermitRootLogin` from `yes` to `no`:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/9becdd57-50e1-4b22-85fa-28fcef0d54c3)


### Setting up 2FA SSH
First you need the command to install EPEL, which is done with this:
* `sudo yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm`

Then you have to install Google Authenticator.
* `sudo yum install google-authenticator`

Run through the google-authenticator setup that is documented here: [Digital Ocean Centos 7 Google SSH](https://www.digitalocean.com/community/tutorials/how-to-set-up-multi-factor-authentication-for-ssh-on-centos-7#step-1-installing-google-s-pam)

Using the following command to append this line to sshd `auth required pam_google_authenticator.so nullok`:
* `sudo vim /etc/pam.d/sshd`

Now to set up SSHD to work with this new authentication method, so we start by opening sshd_config:
* `sudo vim /etc/ssh/sshd_config`

![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/48f8102a-4169-4c2b-bcde-f003bfd1123c)

Make sure that `ChallengeResponseAuthentication` is set to yes.

Now restart sshd with the simple:
* `sudo systemctl restart sshd`

## Setting up Firewall Rules

All that is left to do is to allow for the host based firewall to accept in requests from the public for the webserver. This can be done with the following commands:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/c6ee0c66-d545-4cc8-b176-bc4a93556b4b)
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/98139a77-d77c-4f2c-994e-99a3ce4b571b)


If everything worked correctly and vyos01 firewall is set up, then you should be able to browse to the vyos01 firewall page and get the web01 website:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/a45cc92c-9fad-4370-9dbc-789fc0bce38c)


