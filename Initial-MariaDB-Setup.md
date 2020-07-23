# Initial MariaDB Setup
This page details the initial setup of MariaDB on Linux (debian based).

## Installation
1. `sudo apt -y install mariadb-server`  
2. `sudo mysql_secure_installation` 
    - Skip root password as none has been set yet. 
    - Don't set a root password. ([reference](https://www.digitalocean.com/community/tutorials/how-to-install-mariadb-on-ubuntu-18-04#step-2-%E2%80%94-configuring-mariadb))
    - "y" to accept all default.  
3. `sudo mysql` - For initial access. Follow the next step to make an admin account.   

## Global Admin User 
1. `CREATE USER admin@localhost IDENTIFIED BY 'password';`  
2. `GRANT ALL ON *.* TO admin@localhost IDENTIFIED BY 'password' WITH GRANT OPTION;`  
3. `FLUSH PRIVILEGES;`