#XDEBUG PHPSTORM

## xdebug	phpstorm dbgproxy

```
xdebug	phpstorm dbgproxy

Idekey: PHPSTORM, 
Host: 0.0.0.0, 
Port: 9000
```
## xdebug	phpstorm debug port

```
xdebug	phpstorm debug port	9000
```

## xdebug	phpstorm server	

```
URL mydrupal.loc, 
Port 80, 
Use path mapping 
./data/www/mydrupal ==> /shared/httpd/mydrupal
```

## xdebug	php.ini (./cfg/php-ini-7.2/php.ini)	

```
; idekey value is specific to PhpStorm
xdebug.idekey=PHPSTORM

; Defaults
xdebug.default_enable=1
xdebug.remote_enable=1
xdebug.remote_port=9000

; The Linux way
xdebug.remote_connect_back=1

; Optional: Set to true to always auto-start xdebug
xdebug.remote_autostart=false
```