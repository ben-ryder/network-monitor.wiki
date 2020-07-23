# Project Database Setup
This page details how to set up the database for the project. All these steps should be run in a mysql session.

## Database & Table Setup  
1.`CREATE DATABASE network_monitor;`   
2.`USE network_monitor;`  
3. Create `speed_tests` table:  
```
CREATE TABLE IF NOT EXISTS speed_tests (
    id INT NOT NULL AUTO_INCREMENT,
    test_date DATE NOT NULL,
    test_time TIME NOT NULL,
    ping_speed DECIMAL(5,2) UNSIGNED NOT NULL,
    download_speed DECIMAL(5,2) UNSIGNED NOT NULL,
    upload_speed DECIMAL(5,2) UNSIGNED NOT NULL,
    PRIMARY KEY (id)
);
```
4. `DESCRIBE speed_tests;` should return:
```
+----------------+-----------------------+------+-----+---------+----------------+
| Field          | Type                  | Null | Key | Default | Extra          |
+----------------+-----------------------+------+-----+---------+----------------+
| id             | int(11)               | NO   | PRI | NULL    | auto_increment |
| test_date      | date                  | NO   |     | NULL    |                |
| test_time      | time                  | NO   |     | NULL    |                |
| ping_speed     | decimal(5,2) unsigned | NO   |     | NULL    |                |
| download_speed | decimal(5,2) unsigned | NO   |     | NULL    |                |
| upload_speed   | decimal(5,2) unsigned | NO   |     | NULL    |                |
+----------------+-----------------------+------+-----+---------+----------------+
```

## Dedicated User Setup (optional)
1. `CREATE USER network_monitor@localhost IDENTIFIED BY 'password';`
2. `GRANT ALL PRIVILEGES ON network_monitor.* TO network_monitor@localhost;`
3. `FLUSH PRIVILEGES;`