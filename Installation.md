To publish new instance of GWATCH app run the following code from the terminal (depends on target OS):

## Ubuntu
### Install
```
#! /bin/bash

sudo apt-get update
sudo apt-get install git
sudo apt-get install apache2
sudo apt-get install libapache2-mod-php7.0
sudo a2enmod rewrite
sudo apt-get install mysql-server
sudo apt-get install php7.0
sudo apt-get install php7.0-gd
sudo apt-get install php7.0-mysql


sudo mkdir /var/www/gwatch

name=$(whoami)
sudo chown $name:$name /var/www/gwatch

git clone https://github.com/DobzhanskyCenterSPBU/gwatch.git /var/www/gwatch

EXPECTED_SIGNATURE=$(wget -q -O - https://composer.github.io/installer.sig)
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
ACTUAL_SIGNATURE=$(php -r "echo hash_file('SHA384', 'composer-setup.php');")

if [ "$EXPECTED_SIGNATURE" != "$ACTUAL_SIGNATURE" ]
then
    >&2 echo 'ERROR: Invalid installer signature'
    rm composer-setup.php
    exit 1
fi

cd /var/www/gwatch

php composer-setup.php --quiet

rm composer-setup.php

php composer.phar update

sudo cp data/gwatch.conf /etc/apache2/sites-available/gwatch.conf

sudo ln -s /etc/apache2/sites-available/gwatch.conf /etc/apache2/sites-enabled/gwatch.conf
 
sudo service apache2 restart



mysql  --user=root -p  << END

CREATE USER 'gwatch'@'localhost' IDENTIFIED BY  'gwatch';

END
mysql  --user=root -p  << END
CREATE DATABASE IF NOT EXISTS Module_TEST;
CREATE DATABASE IF NOT EXISTS GWATCH;

GRANT ALL PRIVILEGES ON Module_TEST . * TO  'gwatch'@'localhost';
GRANT ALL PRIVILEGES ON GWATCH.* TO  'gwatch'@'localhost';

END


mysql -uroot -p Module_TEST<data/Module_TEST.sql
mysql -uroot -p GWATCH<data/GWATCH.sql

```
### Remove

```
#! /bin/bash

mysql  --user=root -p  << END

DROP DATABASE Module_TEST;
DROP DATABASE GWATCH;

END
sudo rm /etc/apache2/sites-available/gwatch.conf
sudo rm /etc/apache2/sites-enabled/gwatch.conf
sudo /etc/init.d/apache2 restart

sudo apt-get remove git
sudo apt-get remove apache2
sudo apt-get remove mysql*
sudo apt-get remove php*
sudo rm -rf /var/www/gwatch

```