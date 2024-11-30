
I was recently setting up a MySQL database on an Ubuntu server to work with a new project and encountered several challenges along the way. I’ve written this guide to share my experience with anyone who might be facing similar issues and to offer some tips to streamline the process.

I decided to host my MySQL database on a [[Vultr cloud instance](https://docs.vultr.com/vultr-cloud-gpu-quickstart)], which provides excellent performance and reliability for database-driven applications. If you're planning to use a cloud server, I highly recommend Vultr for the task. They have [[fast and secure instances cloud computer](https://docs.vultr.com/products/compute/cloud-compute)]that can support your MySQL setup.

## **Step 1: Setting Up MySQL on Ubuntu**  

The first step was to install MySQL on Ubuntu 20.04. I followed the general procedure but ran into a few hiccups along the way.  

1. First, I updated the package list and installed MySQL:  
   ```bash  
   sudo apt update  
   sudo apt install mysql-server mysql-client  
   ```  
2. After installation, I ran the `mysql_secure_installation` script to secure the installation and set a strong root password. One important tip here is to ensure you choose a good password validation policy (I used LOW with a length of 8 characters).  

3. I then proceeded to log in to MySQL:  
   ```bash  
   sudo mysql -u root -p  
   ```  
   At this point, I ran into an issue where the default root user wasn’t fully configured, which led to access problems. But following the steps in [[Full guide on installing MySQL on Ubuntu](https://docs.vultr.com/install-mysql-on-ubuntu)]solved it for me.

## **Step 2: Creating a New User and Setting Permissions**  

Next, I wanted to create a new MySQL user for my application. I used the following commands:  
```sql  
CREATE USER 'mysqluser1'@'localhost' IDENTIFIED BY 'xxxxxxxx';  
ALTER USER 'mysqluser1'@'localhost' IDENTIFIED WITH mysql_native_password BY 'xxxxxxxx';  
```  

Then, I had to assign proper privileges to this new user. Initially, I ran into permission errors, but I quickly fixed it by granting the appropriate privileges:  
```sql  
GRANT CREATE, CREATE VIEW, ALTER, DROP, INSERT, UPDATE, DELETE, SELECT, REFERENCES, RELOAD ON *.* TO 'mysqluser1'@'localhost' WITH GRANT OPTION;  
GRANT ALL ON *.* TO 'mysqluser1'@'localhost' WITH GRANT OPTION;  
FLUSH PRIVILEGES;  
```  

## **Step 3: Connecting to MySQL**  

Once the user was set up, I connected to MySQL using the following command:  
```bash  
mysql -u mysqluser1 -p  
```  

Everything worked smoothly after this, and I was able to manage my databases.  

## **Step 4: Verifying MySQL Version**  

I also checked the MySQL version to ensure I had the correct one installed:  
```bash  
sudo mysqladmin -p -u mysqluser1 version  
```  
Here’s the output I got:  
```
Server version: 8.0.22-0ubuntu0.20.04.3  
Protocol version: 10  
Connection: Localhost via UNIX socket  
```  

## **Step 5: Using Databases**  

I ran the following commands to show the databases and use the one I needed:  
```sql  
SHOW DATABASES;  
USE mysql;  # Use your specific database  
SHOW TABLES;  
```  

It was pretty smooth sailing after these steps, but in case you run into any database-specific issues, I highly recommend looking into the [[MySQL employee sample database](https://dev.mysql.com/doc/employee/en/employees-installation.html)]. It helped me understand the structure better.

## **Step 6: Useful Resources and Links**  

If you're integrating MySQL with Python, here’s the [[MySQL Python Connector](https://dev.mysql.com/downloads/connector/python/)], which I found really useful for connecting my database to Python applications.

Additionally, [[MySQL installation on Ubuntu guide on 24.04 ](https://docs.vultr.com/how-to-install-mysql-on-ubuntu-24-04)] is a great resource for setting up MySQL in a cloud environment, offering optimization and security tips specifically for cloud deployments.

## **Final Thoughts**  

Hosting MySQL on a Vultr cloud instance has been a game-changer for my project. The performance has been incredible, and the scalability allows me to grow my application easily. If you're setting up MySQL on Ubuntu, I highly recommend considering Vultr for your cloud hosting needs. Their affordable and powerful servers are perfect for both development and production environments.  

Let me know if you have any questions or run into issues—I’d be happy to help!  
