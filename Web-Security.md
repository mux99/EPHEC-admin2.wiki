# What are we protecting ?
We need to protect the internal services from the outside so that only employees can access it, on the other hand we need to protect the public services from various attacks that can be harmful in different ways.
# Vulnerabilities and threats
* **DDoS**: this attack consists of sending a huge amount of requests to a server until it crashes in order to prevent users from accessing the service
* **Database access**: the database access needs to be secured by using strong passwords and unprivileged users to interact with the database and preventing root access to the database entirely. That way hackers can't easily access the database and even if they find the username and password used by the website, they won't be able to gather more information than what the website does.
* **Privacy and data integrity**: HTTP isn't a secure protocol as it sends data in plain text, making them easy for hackers to gather private information through packet sniffing, and doesn't include ways to ensure the received packet is from the right server, making it vulnerable to spoofing.
* **SQL Injection**: this vulnerability allows hackers to inject any SQL code they want in the SQL request that is sent by the website. It can lead to hackers scraping large amount of private information from the database or the deletion of large amount of data.
# Sorting of the different risks
| Threat | Likeliness | Risk |
|---|---|---|
| DDoS | High | High |
| Database Access | Medium | Very High
| Privacy & integrity | Very High | Very Very High
| SQL Injections | Medium | Low
# Counter-measures identification
* **DDoS**: to protect against DDoS, Google Cloud provides what they call 'Google Cloud Armor' which protects against various attacks, including DDoS
* **Database access**: In order to protect the database, we need to make it available to the server through environment variables so that they don't appear in the code. Another measure that needs to be done is accessing the database though an unprivileged user instead of the root user, that way a hacker that gains access to the database will do next to no damage to the database if he gains access to it
* **Privacy and integrity**: using HTTPS will solve these issues as it encrypts the data, to ensure it can't be read before arriving at its destination, and signs responses with an SSL certificate, to ensure it comes from the right server
* **SQL Injection**: our website doesn't allow the user to enter information to the database at the moment so this isn't a risk for now, however if it happens to be the case later on, some form of sanitation of the SQL requests will need to be implemented in the PHP code, like with parameterized queries for example.
# Counter-measures setup
* **Database access**: to do that, we need to create a new user with the command `CREATE USER` and then pick the privileges we want to give it with `GRANT`. We then add environment variables to the web server so that PHP can use them to access the DB.

* **HTTPS**: to enable HTTPS we need to first get a certificate, I used LetsEncrypt with Certbot for that as it's free and simple to use. Then we need to add the certificate to the container and the lighttpd configuration. As it's not possible to directly copy it from the host to the container, I opted for a volume. Then I just needed to add this to the lighttpd.conf file:
```
$SERVER["socket"] == ":443" {
   ssl.engine                  = "enable"
   ssl.pemfile                 = "/etc/letsencrypt/live/www.m2-7.ephec-ti.be/fullchain.pem"
   ssl.privkey                 = "/etc/letsencrypt/live/www.m2-7.ephec-ti.be/privkey.pem"
}
```
# Residual risks
# Maintenance
[maintenance](https://github.com/mux99/EPHEC-admin2/wiki/maintenance-documentation)
# Sources
1. Google, [Google Cloud Armor](https://cloud.google.com/armor?hl=fr#section-5), consulted on the 25/05/2023
2. Cloudflare, [What is HTTPS?](https://www.cloudflare.com/learning/ssl/what-is-https/), consulted on the 26/05/2023
3. Arch Wiki (Various Authors), [Lighttpd](https://wiki.archlinux.org/title/lighttpd), consulted on the 25/05/2023
4. Eter Sverdlov, [How To Create a New User and Grant Permissions in MySQL](https://www.digitalocean.com/community/tutorials/how-to-create-a-new-user-and-grant-permissions-in-mysql), consulted on the 26/05/2023
5. Cloudflare, [What is a DDoS attack?](https://www.cloudflare.com/learning/ddos/what-is-a-ddos-attack/), consulted on the 25/05/2023
6. PortSwigger, [SQL injection](https://portswigger.net/web-security/sql-injection), consulted on the 26/05/2023