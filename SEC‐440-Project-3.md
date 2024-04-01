# Overview
This project involves setting up three MySQL servers running MariaDB, clustering them into a single Galera cluster, load-balancing that cluster, and then utilizing that load-balanced cluster in a tiered web-application. In this case, I used Wordpress as my tiered web-application and HAProxy as my load-balancing solution. 

* u1 through u3 = MariaDB servers
* ha01 and ha02 = HAProxy servers
* web01 and web02 = Wordpress servers


# u1 Setup
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/56a62c9f-be52-4702-b0df-c0d769de4326)
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/1dbfb322-840d-4c1a-b2cf-587585143422)
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/e5fc49cb-05c0-4a32-88b1-95996744ec10)
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/f6046550-9b5b-4431-b49b-6c521767fc5c)
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/83292618-e938-479f-ae42-23f94b10ad0f)
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/97a315b9-a92c-4ef0-b2d5-4962c5da83eb)

The `galera_new_cluster` command is really important here, don't forget to run it before trying to start mariadb for the first time.

# u2 Setup
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/f3e27829-04b5-4941-ba4e-836dfcf453e4)
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/5da01a46-6edf-44e3-8ac0-6aafc2020dc1)
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/fd4035a9-a9d4-490b-9082-c67090556af9)
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/b34ad4da-c602-40a0-b347-60fafc874a0a)

# u3 Setup
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/3ef81ed3-7424-4fa5-86e6-e3b11740f34c)
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/01f8f9cd-3df3-4d2e-a366-bde19f87ca12)
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/29170ed5-f06f-42ec-ac0e-92dea2ffb72b)
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/29cb68e1-ec73-4163-ac2f-d1903bde8c3c)
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/a3fc81d0-7ea0-418f-bd25-6c93b379cbb1)

# u1 Master Installation of MariaDB
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/4f96063c-7d98-4815-896d-855d34c509db)
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/284cb205-70d3-4982-ba61-b6305195922f)

### Creating an Admin User for MariaDB

![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/90062d04-12c2-4f37-a039-171dc76a2f6a)
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/ee91b9bc-cb7a-4fe3-8fa0-a39359472aa2)

Now go back to u2 and u3 to turn on mariadb and you should be able to see that the user that was created was replicated to these servers through the commands below:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/82917016-2869-4e7c-b329-062234de31c8)



# Load Balancing Galera Cluster
On ha1 and ha2, open the following file in `nano`:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/bb8cc52a-ad2f-42c3-973b-984b93060564)

Then append the following to it:

![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/5c77a9b7-1574-4bef-b709-b156f69b222f)

And run this on both:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/6ef25dbd-c0e6-478b-b0c5-1f0ec9b97295)

You can then see that the ha servers are listening on port 3306:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/5a380dbb-dff6-4a43-9596-58446037afd2)

# Creating a Tiered Web Application
Run the following commands on both web servers:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/1573c6a3-e2b7-4985-b251-02e74ee0ab3b)
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/d88e2687-0cb1-4baa-85a9-a883a8633b1d)
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/a0789bbb-49d4-4f46-bd1a-008981e549d0)

Then create the following file on both web servers:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/60f4c0d1-6d4e-4ba0-86e0-864bc5b5631d)

Basic setup of my database:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/22d91d35-a74e-407e-bb9c-254ae6206866)

# Setting Up Wordpress
Create a wpdb database on u1:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/db0af534-3a85-4c84-a542-9f4b3d57e952)

On web01 and web02 run the following:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/0d581962-d2bb-42fe-813a-578eb3fe60dd)
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/f1c37802-de12-4392-8000-d2bbc90ebcfa)

Then rename the config file:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/5d28f65e-99c9-439b-9f6f-2900199138fe)

And then configure that file to look like the following:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/7ab4b4ff-3a8f-4c08-812c-95a0dc897751)

Don't forget to install this on the web servers:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/255a7368-2719-4ace-9ae7-289b333f204e)
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/0ab3af72-4b89-459b-9e00-529451edae70)

Then edit this config file to put in the proper bind address on web servers:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/1f864108-89fd-4b5d-a83c-13cc948fc8bd)


Then, after installing Wordpress by navigating to the IP/wordpress in a browser, make sure to update this setting to be the external facing IP address so redirects happen correctly:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/aff26c1e-3bce-4983-92b9-c65a750919db)





# Troubleshooting
### Wordpress
I needed to install php 7, and I did so by running the following commands:
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/c12d0961-0c51-4e91-ace6-808ed083caa8)
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/2689596a-aa5f-4653-8221-28e29d7daf8f)
![image](https://github.com/champlainmorin/Morin-Unified-Tech-Journal/assets/71420491/67590ee6-be5f-4513-966a-923eafd02a19)

# Helpful Resources
https://stackoverflow.com/questions/535534/wordpress-host-ip-changed

