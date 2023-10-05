# Application Redundancy

## Goals
* Your presentation layer (the website) should be redundant across web1 and web2 (you did this with an index page in week 3 on web1 and web2)
* Your application should be integrated with a remote and redundant database that can still operate with an outage of one or more of its database servers.
* Your architecture should make use of redundant addresses such that your application is not pinned to an IP address that is liable to be unavailable if the server goes down.  For instance, your remote database IP should be a virtual ip.

## Node Setup

* Bootup u1, u2, and u3 adding them to the LAN network.
* Configuration: _/etc/netplan/press tab_
```
network:
  version: 2
  renderer: networkd
  ethernets:
    ens160:
      dhcp4: no
      addresses:
        - 10.0.5.**201**/24
      gateway4: 10.0.5.1
      nameservers:
        addresses: [10.0.5.1, 8.8.8.8]
```
* Repeat for all 3 just have
  * u1 = 10.0.5.201 
  * u2 = 10.0.5.202
  * u3 = 10.0.5.203
* Once completed make sure to:
```
sudo netplan apply
```

***
## MariaDB on Nodes
* On all 3 devices:
```
sudo apt-get update
sudo apt-get install mariadb-server -y
sudo systemctl start mariadb
sudo systemctl status mariadb
sudo mysql_secure_installation

Enter current password for root (enter for none):
Switch to unix_socket authentication [Y/n] n
Change the root password? [Y/n] Y
New password:
Re-enter new password:
Remove anonymous users? [Y/n] Y
Disallow root login remotely? [Y/n] Y
Remove test database and access to it? [Y/n] Y
Reload privilege tables now? [Y/n] Y
```

***


## Setup Galera Cluster
* On u1-3
```
sudo nano /etc/mysql/conf.d/galera.cnf
```
```
[mysqld]
binlog_format=ROW
default-storage-engine=innodb
innodb_autoinc_lock_mode=2
bind-address=0.0.0.0

# Galera Provider Configuration
wsrep_on=ON
wsrep_provider=/usr/lib/galera/libgalera_smm.so

# Galera Cluster Configuration
wsrep_cluster_name="galera_cluster"
wsrep_cluster_address="gcomm://10.0.5.201,10.0.5.202,10.0.5.203"

# Galera Synchronization Configuration
wsrep_sst_method=rsync

# Galera Node Configuration
wsrep_node_address="* 10.0.5.201"
wsrep_node_name="**mariadb01**"
```
* Change bolded to proper node number/IP

```
# On all machines
sudo systemctl stop mariadb
```

***

## Booting up nodes
* **Dont turn on u1, instead:**
```
sudo galera_new_cluster
mysql -u root -p -e "SHOW STATUS LIKE 'wsrep_cluster_size'"
```

* On u2 and u3:
```
systemctl start mariadb
sudo systemctl status mariadb
mysql -u root -p -e "SHOW STATUS LIKE 'wsrep_cluster_size'"
```

***

## Verify everything's working
* On u1:
```
mysql -u root -p
CREATE DATABASE testnamedb;
SHOW DATABASES;
USE testnamedb;
CREATE TABLE names (id int, name varchar(20), surname varchar(20));
SHOW TABLES;
INSERT INTO names VALUES (1,"leon","kennedy");
INSERT INTO names VALUES (2,"ashley","grahm");
SELECT * FROM names;
```
* It should pump out a table with the names
* On u2, add a new name
```
mysql -u root -p
SHOW DATABASES;
USE testnamedb;
SELECT * FROM names;
INSERT INTO names VALUES (3,"chris","redfield");
SELECT * FROM names;
```

* On u3:
```
mysql -u root -p
SHOW DATABASES;
USE testnamedb;
SELECT * FROM names;
INSERT INTO names VALUES (3,"jill","valentine");
SELECT * FROM names;
```
* If the chart has all names on it on u3 then congrats! You have all 3 nodes properly running!

***

# Haproxy
* On u1:
```
mysql -u root -p
CREATE USER 'universal_user'@'%';
FLUSH PRIVILAGES;
GRANT ALL PRIVILEGES ON *.* TO 'universal_user'@'%' IDENTIFIED BY '<**password**>' WITH GRANT OPTION;
SELECT User, Host FROM mysql.user;
```
* The % means the user will be compatible on all devices and can be replaced by a ip if needed. This also elevates the user to highest compatibility.

* On ha1 and ha2:
```
sudo sed -i "s/ENABLED=0/ENABLED=1/" /etc/default/haproxy
service haproxy
sudo apt-get install mysql-client
sudo nano /etc/haproxy/haproxy.cfg
```
```
frontend db
   listen mysql-cluster
   bind *:3306
   mode tcp
   default_backend dbpool

backend dbpool
   balance roundrobin
   mode tcp
   server mysql-1 10.0.5.201:3306 check fall 3 rise 2
   server mysql-2 10.0.5.202:3306 check fall 3 rise 2
   server mysql-3 10.0.5.203:3306 check fall 3 rise 2
```
