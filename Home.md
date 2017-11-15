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

## Google login

### Google account
Email address: `codetnwest@gmail.com`
Password: `CodeTN*12345`

### Google API
https://console.developers.google.com/apis/library?pli=1&creatingProject=true&project=scholarshipfinder-186121

Client ID - `1002827436732-avkn4eo67advgdv9g2nkgum6nvenajgf.apps.googleusercontent.com`
Client secret - `24Um1V7NCsW5pop-05-47kkz`


