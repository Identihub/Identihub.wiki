#### 1. Installing the software (Debian/Ubuntu + Apache + PHP7.1 + MySQL)
```bash
add-apt-repository ppa:ondrej/php
apt-get update && apt-get upgrade
apt-get install  apache2 mysql-server php7.1 libapache2-mod-php7.1 php7.1-mcrypt php7.1-mysql php7.1-curl php7.1-json php7.1-mbstring php7.1-xml composer unzip libmagickwand-dev imagemagick php7.1-dev librsvg2-bin php7.1-imagick
update-alternatives --set php /usr/bin/php7.1
```
You will need to set up a password for your database root account. 
Next you need to login to the root account in your database program
For MySQL
```bash
mysql -u root -p
```
#### 2. Setting up the database
Don't forget to change password with an actual password
~~~~sql
CREATE DATABASE identihub DEFAULT CHARACTER SET utf8 COLLATE utf8_unicode_ci;
GRANT ALL ON identihub.* TO 'identihubuser'@'localhost' IDENTIFIED BY 'password';
FLUSH PRIVILEGES;
exit
~~~~
Now we download Identihub
#### Download Identihub
```bash
wget https://github.com/uracreative/identihub/archive/master.zip
unzip master.zip -d /var/www
mv /var/www/identihub-master/ /var/www/html
chown -R www-data:www-data /var/www/html
```
Next we need to configure Apache
#### Configure Apache
```
<VirtualHost *:80>
    ServerAdmin webmaster@localhost
    DocumentRoot /var/www/html/public

    <Directory /var/www/html/>
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined

    <IfModule mod_dir.c>
        DirectoryIndex index.php index.pl index.cgi index.html index.xhtml $
    </IfModule>
</VirtualHost>
```
(Assumes you have installed Identihub in /var/www/html)
Then we enable the necessary modules and restart Apache for the config to take effect
```bash
a2enmod rewrite
systemctl restart apache2
```
#### Configure Identihub
```bash
cp /var/www/html/.env.example /var/www/html/.env
nano /var/www/html/.env
```
Edit 'DB_DATABASE' 'DB_USERNAME' and 'DB_PASSWORD' with the ones that you set up before
#### Set Identihub up

```bash
  composer install
  php artisan migrate
  php artisan db:seed
  php artisan passport:install
  php artisan key:generate
```
#### Reapply permission settings
```bash
chown -R www-data:www-data /var/www/html
chmod 600 /var/www/html/storage/oauth-public.key
```
#### Finishing steps
1. Navigate to your server URL from the web browser.
2. Click Continue.
3. Enter localhost in 'database host', your database settings, and fill the rest.

Note: Please use HTTPS. You can get a free SSL certificate using Let's Encrypt. Your users deserve security.