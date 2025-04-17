# Hosting environment
## HTTP server
(Must support WebDAV methods and also should be able to execute PHP either natively or via FastCGI proxy)
* Apache2
* Nginx

## Sync database
(Must have PHP PDO drivers)
* SQLite 
 
Support for the following are planned
* MySQL
* PostgreSQL
* SQL Server
* Oracle

## PHP 
(Apache mod_php / PHP-FPM)
* Version 5.5 and higher
* Version 7.1 recommended for better vCard v3.0 compatibility with vCard v4.0

## Disk space 
(Installation)
* Minimum 10 MB free
* Recommended 50 MB free

## Memory
* Minimum 128 MB
* Recommended 512 MB

# Backend
(Directory servers supporting LDAP v3)
* OpenLDAP

Note: Others may also work but have not been tested.  

# CardDAV client
* Mozilla Thunderbird native CardDAV client - [https://www.thunderbird.net/](https://www.thunderbird.net/)
* Mozilla Thunderbird CardBook extension - [https://addons.thunderbird.net/en-us/thunderbird/addon/cardbook/](https://addons.thunderbird.net/en-us/thunderbird/addon/cardbook/)
* Gnome Evolution native CardDAV client.  

Note: Others may also work but have not been tested.