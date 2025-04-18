# Hosting environment
## HTTP server
(Requires support for WebDAV methods and PHP execution support either natively or via FastCGI proxy)
* Apache2
* Nginx

## Sync database
(Requires a relational database with transaction, referential integrity (foreign keys) and PHP PDO driver support)
* SQLite 
 
Support for the following are planned
* MySQL
* PostgreSQL
* SQL Server
* Oracle

## PHP 
(Requires Apache mod_php / PHP-FPM)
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
(Requires directory server with LDAP v3 support)
* OpenLDAP

Note: Other products may also work but have not been tested.  

# Address book application
(Requires CardDAV support)
## Desktop
* Mozilla Thunderbird native CardDAV client - [https://www.thunderbird.net/](https://www.thunderbird.net/)
* Mozilla Thunderbird CardBook extension - [https://addons.thunderbird.net/en-us/thunderbird/addon/cardbook/](https://addons.thunderbird.net/en-us/thunderbird/addon/cardbook/)
* Gnome Evolution native CardDAV client.  

Note: Other products may also work but have not been tested.

## Mobile
### Android
* DAVx5 - [https://www.davx5.com/](https://www.davx5.com/)