# Scholarship Finder

## PHP Debugging

```
sudo apt-get update
sudo apt-get install -y php5-dev
sudo pecl install xdebug
sudo mkdir -p /etc/php5/mods-available
```
```
echo "; Xdebug extension installed by Cloud9
zend_extension=xdebug.so
xdebug.remote_enable=1
" | sudo tee --append /etc/php5/mods-available/xdebug.ini
```
```
sudo php5enmod xdebug
```

Switch to Runner: PHP (built-in web server)
and click Run in Debug Mode

