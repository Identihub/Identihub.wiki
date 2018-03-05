Installing Identihub from source is a process that should take 10-15 minutes.
Here's the procedure
#### 1. Installing the software (Debian/Ubuntu + Apache + PHP7.0 + MySQL)
```bash
apt-get update && apt-get upgrade
apt-get install  apache2 mysql-server php libapache2-mod-php php-mcrypt php-mysql php-curl php-json php-mbstring php-xml composer unzip libmagickwand-dev imagemagick php-dev librsvg2-bin php-imagick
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
#### Compile Laravel 
```bash
npm install & npm run production
```
#### Finishing steps
1. Navigate to your server URL from the web browser.
2. Click Continue.
3. Enter localhost in 'database host', your database settings, and fill the rest.

Note: Please use HTTPS. You can get a free SSL certificate using Let's Encrypt. Your users deserve security.