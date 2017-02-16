# Installing YAML extension for php 7.0

First check if you have the NTS or TS (ZTS) version of PHP installed.


## XAMPP (Windows)
The default php on XAMPP is ZTS.

1. Download the latest version that supports PHP7.0 - Right now it's https://pecl.php.net/package/yaml/2.0.0/windows
1. Download the 7.0 Thread Safe (TS) x86
1. Copy the `php_yaml.dll` in your php/ext dir.
1. Copy the `yaml.dll` in to your xampp/php dir.
1. Add the line `extension=php_yaml.dll` to your `php.ini` file.
