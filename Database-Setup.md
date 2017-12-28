# manually create mysql database

```sql
mysql -u root -p
CREATE DATABASE opencart;
CREATE USER opencartuser@localhost;
SET PASSWORD FOR opencartuser@localhost= PASSWORD("yourpassword");
GRANT ALL PRIVILEGES ON opencart.* TO opencartuser@localhost IDENTIFIED BY 'yourpassword';
FLUSH PRIVILEGES;
exit
```