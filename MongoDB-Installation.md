## Extension Dir
php -i |grep extension_dir

## Check whether MongoDB Config Loaded

echo "extension=mongodb.so" >> `php --ini | grep "Loaded Configuration" | sed -e "s|.*:\s*||"`

grep -Hrv ";" /etc/php | grep -E "extension(\s+)?="

pecl install -f mongodb-1.2


https://docs.mongodb.com/ecosystem/drivers/php/ <br/>
https://github.com/mongodb/mongo-php-library

composer require vendor/package:version

pecl install -f mongodb-1.3.0
php -i |grep extension_dir
php -i | grep ini

https://stackoverflow.com/questions/40979377/laravel-homestead-mongo-install-causing-php-error-undefined-symbol-php-json-ser


wire version 0 php mongodb


## Set Recursive Permission

To change all the directories to 755 (drwxr-xr-x):
```bash
find /opt/lampp/htdocs -type d -exec chmod 755 {} \;
```
To change all the files to 644 (-rw-r--r--):
```bash
find /opt/lampp/htdocs -type f -exec chmod 644 {} \;
```

## To know running process 
ps aux
## php process
ps aux | grep php
