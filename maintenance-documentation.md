# General
Each service and their structure are detailed right below that section, this one is about the files at the root of the directories structure
## Directory Structure
```
EPHEC-admin2/
    └── docker-compose.yml
    └── testing.rb
```
### Files
* `docker-compose.yml` this is the file that contains the configuration necessary to run all the containers
* `testing.rb` simple Ruby script to quickly test if the services are reachable

# Mail
## Directory Structure
```
EPHEC-admin2/
├── mail
    ├── MDA
        └── dovecot.conf
        └── main.cf
        └── createuser.sh
        └── users.txt
    ├── MTA
        └── dovecot.conf
        └── main.cf
```
### Files
* `main.cf` is the main config file for Postfix
* `dovecot.conf` is the main config file for Dovecot
* `createuser.sh` is a script executed when the container starts up to create the users used by Dovecot
* `users.txt` is a file containing the name and password of mail users
## Adding and modifying resources
### Adding an account
- execute this command in the MDA, it will create the new user, `useradd -g vmail -m <username> -p $(openssl passwd -1 <password>)`
- alternatively, add its name and password with this format `username:password` in the users.txt file and rebuild the container.

**remove an account**
- run this command in the MTA `userdel -r <username>`

### server
**before compile**
depending on the modifications multiple things may need to change:
    - the dovecot config: `dovecot.conf` in the MDA
    - the postfix config (MDA): `main.cf` in the MDA

**while running**
the same file can be accessed here: `/etc/dovecot/dovecot.conf` `/etc/postfix/main.cf`
after any changes the services need to be reloaded with: `dovecot restart` `postfix restart`

# Web
## Directory Structure
```
EPHEC-admin2/  
├── database/
    └── init.sql
├── web/  
    ├── public/  
        └── start.sh  
        ├─── conf/  
            └── lighttpd.conf  
            ├─── vhosts.d/  
    ├─── intranet/  
        └── start.sh  
        ├─── conf/  
            └── lighttpd.conf  
            └── mod_fastcgi.conf  
            ├─── vhosts.d/
```

### Files
* `init.sql` is a SQL script that is executed when the container starts, it contains all the instructions necessary to initialize the database
* `start.sh` is the script that will be executed when the server starts
* `lighttpd.conf` is the main configuration file
* `mod_fastcgi.conf` is the FCGI config file, it's necessary in order to serve PHP documents
* `vhosts.d` is the directory that contains config files for virtual hosts

## Troubleshooting
You can first use `curl` or `wget` to check if the website responds correctly, if it responds with a 404 error check if you spelled the name of the document correctly, if it's a 403 error it may be because there's no index.html or index.php page in the server. If you queried a PHP document and it responded with a 500 error, it may be because of an error in the PHP file. Such errors are reported in the server logs, which you can find in `/var/log/lighttpd`, each virtual host has its own access and errors log file.

If you encounter other errors, you first need to check if lighttpd is running, you can do so by finding the container id, then do `docker exec -it [container id] ps -A | grep lighttpd`, if you don't see lighttpd in the output, it means it's currently not running, most likely because an error made it crash. First thing to check is if there's an error in the config, you can do so with the command `lighttpd -t -f path/to/config/file`. If there's no error reported, revert recent changes you made in the config until it works again.

## Adding and modifying resources
### Page
Pages can be added to different virtual hosts by creating a new file in the corresponding directory in `/var/www/localhost/htdocs`. Note that the public web server is not configured to serve PHP pages.

### Virtual Host
Virtual hosts can be added by creating a new .conf file in `/etc/lighttpd/vhosts.d` and following the model of the other vhosts files.
To apply modifications, run `lighttpd restart` in the corresponding container.

### DB
The database schema can be modified via the `init.sql` file in database/, the container needs to then be restarted and rebuilt to apply the changes. Or you can connect to the mysql database by executing `mysql -u root -p [password]` in the container and then executing SQL statements inside it.

# DNS
## Directory Structure
```
EPHEC-admin2/
    ├── dns
        ├── resolver
            └── named.conf
        ├── soa
            └── named.conf
            └── woodytoys.lab.zone
            └── m2-7.ephec-ti.be.zone
```
### Files
* `named.conf` is the main config file of both servers
* `*.zone` files define the ip address and names of machines in the public and internal network

## Troubleshooting
`ping` and `dig` are great tools to check if the service is working, if there are errors, Bind logs are always a good start, you can get them by running `docker logs [container id]`.  
To check the config files, you need to run `named-checkconf -t /etc/bind/named.conf` on the server you want to check.   For errors related to zones, they can be checked with the command `named-checkzone [zonename] /etc/bind/[zonefile]`

## Adding and modifying resources
### Add records to an existing zone
To do so, you need to modify the corresponding zone file, `woodytoys.lab.zone` is for the internal infrastructure, `m2-7.ephec-ti.be` is the public infrastructure.   New records should be appended to either of these files following this model:
```
[name] IN A [ip address]
```
name being the last part of the domain name (i.e. for `www.woodytoys.lab` you would use `www`)

### Add a new zone
First you need to create a .zone file in /etc/bind/ named like your zone. Follow other zone files for writing records and such. Then you need to add it to the `named.conf` file of both the SOA and the resolver like this:
in the SOA
```
zone "[zonename]" IN {
    type master;
    file "/etc/bind/[zonefile]";
    allow-update { none; };
    dnssec-policy default;
    inline-signing yes;
};
```
in the Resolver
```
zone "[zonename]" IN {
    type forward;
    forwarders { 172.42.0.14; };
    forward only;
};
```

