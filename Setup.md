==========================
 PHP + Apache + MySQL Setup on Ubuntu VPS
==========================

1. Update System
--------------------------
“sudo apt update && sudo apt upgrade -y”


2. Install Apache
--------------------------
“sudo apt install apache2 -y”
“sudo systemctl enable apache2”
“sudo systemctl start apache2”


3. Install PHP & Extensions
--------------------------
“sudo apt install php libapache2-mod-php php-mysql php-cli php-curl php-json php-mbstring php-xml php-zip unzip -y”


4. Configure Apache to Use PHP
--------------------------
“sudo nano /etc/apache2/mods-enabled/dir.conf”

# Move index.php to the FIRST position
```
    DirectoryIndex index.php index.html index.cgi index.pl index.xhtml index.htm
```


5. Test PHP
--------------------------
“echo "<?php phpinfo(); ?>" | sudo tee /var/www/html/info.php”
# Open http://YOUR_SERVER_IP/info.php in browser


6. Allow Read/Write Permissions
--------------------------
“sudo chown -R www-data:www-data /var/www/html/”
“sudo chmod -R 755 /var/www/html/”
# If you want PHP to write files (like users.json):
“sudo chmod 777 /var/www/html/users.json”


7. Enable Apache mod_rewrite
--------------------------
“sudo a2enmod rewrite”
“sudo nano /etc/apache2/apache2.conf”

# Find this block and change "AllowOverride None" to "AllowOverride All"
<Directory /var/www/html/>
    Options Indexes FollowSymLinks
    AllowOverride All
    Require all granted
</Directory>


8. Restart Apache
--------------------------
“sudo systemctl restart apache2”


9. Install MySQL
--------------------------
“sudo apt install mysql-server -y”
“sudo systemctl enable mysql”
“sudo systemctl start mysql”


10. Secure MySQL
--------------------------
“sudo mysql_secure_installation”
# Answer the prompts to set root password, remove test DB, disallow remote root login


11. Create Database & User
--------------------------
“sudo mysql -u root -p”

Inside MySQL:
```
CREATE DATABASE jivhnhlm_pelu;
CREATE USER 'jivhnhlm_pelu'@'localhost' IDENTIFIED BY 'jivhnhlm_pelu';
GRANT ALL PRIVILEGES ON jivhnhlm_pelu.* TO 'jivhnhlm_pelu'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```


12. Point VPS IP to Domain (Cloudflare)
--------------------------
- Login to Cloudflare Dashboard
- Add your domain
- Go to DNS tab
- Add A record:
    Name: @
    Value: YOUR_VPS_IP
    Proxy: ON (orange cloud)
- Add another A record:
    Name: www
    Value: YOUR_VPS_IP
    Proxy: ON
- Wait for propagation


13. Enable HTTPS with Let's Encrypt
--------------------------
“sudo apt install certbot python3-certbot-apache -y”
“sudo certbot --apache”

# Follow instructions to issue SSL for your domain


14. Final Restart
--------------------------
“sudo systemctl restart apache2”
