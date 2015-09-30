# How to deploy this app to a DigitalOcean Server

## Server Setup
Most of this can be done by just using a pre-made snapshot.
* [Initial Server Setup](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-14-04)
* [Additional Setup Steps](https://www.digitalocean.com/community/tutorials/additional-recommended-steps-for-new-ubuntu-14-04-servers)

### Setup User
* Setup a user to run the node server under `sudo adduser --disabled-password --system --group --home /var/node --shell /bin/bash node`
* Create a key to login to the `node` user with `ssh-keygen -t rsa -b 4096 -C "username@domainname"`
* As a user with sudo privleges run the command ` cat ~/.ssh/id_rsa.pub | sudo -H -u node bash -c "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"` to copy over your public key to the `node` user to login.

### Setup Database
* Run the command `sudo apt-get install mysql-server` to install the MySQL server. Enter a strong password for the root user.
* After the installation is complete, run the command `mysql_secure_installation`. It will ask for the current root password and ask you to change it. It isn't required as you have already set it. After that it will ask a series of questions. You can safely answer yes to all of these.
* You can login to the MySQL command line with `mysql -u root -p` and entering your MySQL root password at the prompt.
* Once logged on to MySQL you can create a user by running `CREATE USER 'myusername'@'localhost' IDENTIFIED BY 'mypassword';`
* Create a database for the site to use by `CREATE DATABASE mydatabase CHARACTER SET utf8 COLLATE utf8_general_ci;`
* Grant permission for the site user on that database with `GRANT ALL ON mydatabase.* TO 'myusername'@'localhost';`

### Setup Node.js
* [Setup Node for Production](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-node-js-application-for-production-on-ubuntu-14-04) (Use a PPA to avoid having to update manually)

Run PM2 as a seperate user

## Deployment
To Do

## Considerations for Larger Deployment
* VPN between servers
* [PM2](https://github.com/Unitech/pm2)