First check if you have the NTS or TS (ZTS) version of PHP installed.

`php -v` should return something like:
```
PHP 7.0.15 (cli) (built: Jan 17 2017 13:58:38) ( ZTS )
Copyright (c) 1997-2017 The PHP Group
Zend Engine v3.0.0, Copyright (c) 1998-2017 Zend Technologies
```


## XAMPP (Windows)
The default php on XAMPP is ZTS.

1. Download the latest version that supports PHP7.0 - Right now it's https://pecl.php.net/package/yaml/2.0.0/windows
1. Download the 7.0 Thread Safe (TS) x86
1. Copy the `php_yaml.dll` in your `xampp/php/ext/` dir.
1. Copy the `yaml.dll` in to your `xampp/apache/bin/` dir.
1. Add the line `extension=php_yaml.dll` to your `xampp/php/php.ini` file.
1. Restart apache2

## Ubuntu
1. `sudo apt-get install libyaml-dev`
1. Make sure `pecl` is installed. Install it using `sudo apt-get install php-pear`
1. `sudo apt-get install php7.0-dev`
1. `sudo pecl install yaml-2.0.0`
1. You should add `extension=yaml.so` to your `php.ini`
1. Reload apache2 `sudo service apache2 reload`
