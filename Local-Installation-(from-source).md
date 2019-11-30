### 1. Installing PHP and MySQL
For this project, you will need PHP and MySQL (or mariadb) to be installed in the system along with other php dependencies.

Following is the installation guide for PHP in debian:
```bash
sudo apt update
sudo apt install apt-transport-https ca-certificates curl software-properties-common
curl -fsSL https://packages.sury.org/php/apt.gpg | sudo apt-key add -
sudo add-apt-repository "deb https://packages.sury.org/php/ $(lsb_release -cs) main"
sudo apt update
sudo apt install php7.1 libapache2-mod-php7.1 php7.1-mcrypt php7.1-mysql php7.1-curl php7.1-json php7.1-mbstring php7.1-xml libmagickwand-dev imagemagick php7.1-dev librsvg2-bin php7.1-imagick composer
```
Verify the installation:
```
php -v
```
```
PHP 7.2.25-1+0~20191128.32+debian9~1.gbp108445 (cli) (built: Nov 28 2019 07:41:38) ( NTS )
Copyright (c) 1997-2018 The PHP Group
Zend Engine v3.2.0, Copyright (c) 1998-2018 Zend Technologies
    with Zend OPcache v7.2.25-1+0~20191128.32+debian9~1.gbp108445, Copyright (c) 1999-2018, by Zend Technologies
```

Install MySQL in Debian:
```
wget http://repo.mysql.com/mysql-apt-config_0.8.13-1_all.deb
sudo dpkg -i mysql-apt-config_0.8.13-1_all.deb
```
You will be asked to set a root password during the configuration phase of the installation. Choose and confirm a secure password to continue. Next, a prompt will appear asking for you to select a default authentication plugin. Read the display to understand the choices. If you are not sure, choosing Use Strong Password Encryption is safer.
```
sudo apt update 
sudo apt install mysql-server
sudo systemctl restart mysql
sudo mysql_secure_installation
```
This will ask you for the MySQL root password that you set during installation. Type it in and press ENTER. Now we’ll answer a series of yes or no prompts.
Try logging in to mysql with the root password
```
mysql -u root -p
```
If everything is fine, you should be able to login.

### 2. Setting up the database.
Change the `password` with the actual password you want.
```
CREATE DATABASE identihub DEFAULT CHARACTER SET utf8 COLLATE utf8_unicode_ci;
CREATE USER 'identihubuser'@'localhost' IDENTIFIED BY 'password';
GRANT ALL ON identihub.* TO 'identihubuser'@'localhost';
FLUSH PRIVILEGES;
exit
```

### 3. Clone Identihub
To clone the Identihub repository, use the following steps:
```
git clone https://github.com/Identihub/Identihub.git
```
If you don't want to clone the repository using git, you can download it directly as follows:
```
wget https://github.com/uracreative/identihub/archive/master.zip
unzip master.zip -d ./
```
You might need to install `unzip` as `sudo apt install unzip` if you don't have it installed already.

### 4. Install Laravel Dependencies
Copy the `.env.example` file to `.env` as `cp .env.example .env`. Make any changes in the configuration you want.
```
composer install
php artisan migrate
php artisan db:seed
php artisan passport:install
php artisan key:generate
```

### 5. Install Node Dependencies
You will need to have node v8 and yarn installed

Node:
```
# Using Debian, as root
curl -sL https://deb.nodesource.com/setup_8.x | bash -
apt-get install -y nodejs
```

Yarn:
```
curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list
sudo apt update
sudo apt install yarn
```

That should install node v8 and yarn. Now to install all the frontend dependencies, 
run `yarn install`

This should install everything.

### 6. Run the server
Firstly, we need webpack to build the css and js bundle files. To do that, run:
```
yarn dev
```
You can also alternatively do `yarn watch` in case you want hot reload frontend changes.

To run the project finally, go to the folder `public` and run a php server.
```
cd public
php -S localhost:9999
```
Now if you visit [http://localhost:9999/](http://localhost:9999/), you should be able to see the introduction pages of Identihub.

Thanks to new PHP version, we don't need apache or anything else to run a PHP server.


