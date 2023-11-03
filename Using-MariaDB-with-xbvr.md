# Introduction
xbvr uses SQLiteDB by default for easy installation. As more and more scenes are scraped and added to xbvr, the performance of SQLite may not be acceptable. MariaDB is supported as a high performance alternative and is strongly recommended for larger xbvr collections.

# Installing MariaDB for xbvr with the Synology MariaDB package
1. Install Synology MariaDB 10 package, set root password via Synology GUI
2. Open MariaDB in Synology Package Manager. Allow TCP access if you want to connect to the DB remotely or are hosting xbvr on a different device
3. ssh to Synology, edit MariaDB config file at `/var/packages/MariaDB10/etc/my.cnf`
```[mysqld]
max_connections=500
innodb_buffer_pool_size=1024M
tmp_table_size=64M
max_heap_table_size=64M
query_cache_size=64M
```
5. (ssh) Log into MariaDB
  mysql -u root -p

6. SQL commands to create DB, allow xbvr user full access from any IP
CREATE DATABASE xbvr CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'xbvr'@'%' IDENTIFIED BY 'MyPass.456';
GRANT ALL ON xbvr.* to 'xbvr'@'%' IDENTIFIED BY 'MyPass.456' WITH GRANT OPTION;
FLUSH PRIVILEGES;
SELECT User, Host FROM mysql.user;

7. Start xbvr with connection string (see xbvr.sh)

8. Profit!

# Installing MariaDB for xbvr via a container
[MariaDB Documentation](https://mariadb.com/kb/en/installing-and-using-mariadb-via-docker/)


### Checking connections
SHOW STATUS LIKE '%connect%';


### Changing Password
SET PASSWORD FOR 'xbvr'@'%' = PASSWORD('MyPass.456');
FLUSH PRIVILEGES;


### Connection string for remote access
mysql://xbvr:MyPass.456@192.168.1.1:3306/xbvr?charset=utf8mb4&collation=utf8mb4_unicode_ci&parseTime=True&loc=Local
