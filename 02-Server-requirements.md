# Web server

## Apache2
Enable the below modules.  

`rewrite`  
`socache_shmcb`  
`headers`  

Contents of virtual host configuration file (as an example) is given below.

`<VirtualHost *:80>`  
`    ServerName ldap-carddav`  
`    ServerAdmin admin@example.org`  
`    `  
`    # The DocumentRoot is also required`  
`    DocumentRoot <doc_root_path>`  
`    `  
`    RewriteEngine On`  
`    `  
`    # If using mod_php use below`  
`    RewriteRule ^/(.*)$ /server.php [L]`  
`    `  
`    # If using FastCGI use below instead of above`  
`    #RewriteRule ^/(.*)$ /server.php [E=HTTP_AUTHORIZATION:%{HTTP:Authorization},L]`  
`    `  
`    # PHP flags if using mod_php. If using FastCGI comment out PHP flags below`  
`    # and add them to FastCGI server.`  
`    `  
`    # Error logging`  
`    php_flag log_errors on`  
`    php_flag display_errors off`  
`    php_value error_log /var/log/apache2/error.log`  
`    `  
`    # Output buffering needs to be off, to prevent high memory usage`  
`    php_flag output_buffering off`  
`    `  
`    # This is also to prevent high memory usage`  
`    php_flag always_populate_raw_post_data off`  
`    `  
`    # This is almost a given, but magic quotes is *still* on on some`  
`    # linux distributions`  
`    php_flag magic_quotes_gpc off`  
`    `  
`    # SabreDAV is not compatible with mbstring function overloading`  
`    php_flag mbstring.func_overload off`  
`</VirtualHost>`

# Sync database
1. Database used as sync database must have transactions and referential integrity constraint (foreign keys) enforced.
2. Must support database triggers.