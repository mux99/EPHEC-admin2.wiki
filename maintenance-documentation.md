# mail
### users
**add an account**
to add new account:
- manually, this command (executed directly in the MDA) will create the new user `useradd -g vmail -m <username> -p $(openssl passwd -1 <password>)`
- automatically, the `users.txt` file is loaded on compile to create multiple users at once. each line of the file correspond to one user, using this format `username:password`

**remove an account**
- manually, to remove an account, the user need to be deleted manually from the MDA. `userdel -r <username>`

### server
**before compile**
depending on the modifications multiple things may need to change:
    - the dovecot config: `dovecot.conf` in the MDA
    - the postfix config (MDA): `main.cf` in the MDA

**while running**
the same file can be accessed here: `/etc/dovecot/dovecot.conf` `/etc/postfix/main.cf`
after any changes the services need to be reloaded with: `dovecot restart` `postfix restart`

# web
## Troubleshooting
You can first use `curl` or `wget` to check if the website responds correctly, if it responds with a 404 error check if you spelled the name of the document correctly, if it's a 403 error it may be because there's no index.html or index.php page in the server. If you queried a PHP document and it responded with a 500 error, it may be because of an error in the PHP file.

If you encounter other errors, you first need to check if lighttpd is running, you can do so by finding the container id, then do `docker exec -it [container id] ps -A | grep lighttpd`, if you don't see lighttpd in the output, it means it's currently not running. First thing to check is if there's an error in the config, you can do so with the command `lighttpd -t -f path/to/config/file`. If there's no error reported, revert recent changes you made in the config until it works again.

## Adding resources
### page
pages can be added to different virtual hosts by creating a new file in the corresponding directory in `/var/www/localhost/htdocs`, b2b only accepts HTML files, intranet accepts both HTML and PHP files.

### server
the main server configuration is located in `/etc/lighttpd/lighttpd.conf`, virtual hosts can be added by creating a new .conf file in `/etc/lighttpd/vhosts.d` and following the model of the other vhosts files.
To apply modifications, run `lighttpd restart`

# dns - soa
depending on the changes needed, the SOA or DNS can be changed:
- to change the records: `/etc/bind/woodytoys.lab.zone` (SOA) is the zone file for woodytoys.lab zone
- to change the resolver config: `/etc/bind/named.conf` (DNS)
- the same file can be accessed on the SOA for the same kind on config


