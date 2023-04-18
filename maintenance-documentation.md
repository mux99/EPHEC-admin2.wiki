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
### page
### server

# dns
### records
**before compile**

**after compile**

### config

