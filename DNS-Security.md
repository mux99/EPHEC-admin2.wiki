# What are we protecting ?
By securing the DNS service, we are protecting multiple important aspects of our server.
* The users
* The domain name
* The private data
* The privacy of the exanges on the network
* The stability of the network
# Vulnerabilities and threats
The DNS can be used and manipulated in mutliple ways by ill intended peoples in order to access or to arm the different elements we have to protect.
* `Spoofing` is a technique where a hacker impersonate the server in order to send malicious information to the clients.
* `Cache Poisoning` is a technique where a hacker injects malicious information into the server's cache
* `DNS Tunneling` consists of using a DNS server as a relay to send information while bypassing firewalls
# Sorting of the different risks
|Risk|Likeliness|Impact
|---|---|---|
|Spoofing|High|Medium
|Cache Poisoning|Medium|High
|Tunneling|Low|Medium
# Countermeasures identification
The first essential countermeasure is DNSSEC, it will make the server sign the request to guarantee both the identity of the server and teh authenticity of the data sent.
Then we need to make the resolver inaccessible from the outside to prevent tunneling and cache poisoning.
# Countermeasures setup
To setup the access of the server, we'll keep it in a private network so that only the same network can communicate with it.
Then, to setup DNSSEC with our DNS software, Bind, we need to add these two lines to the zones in the SOA's `named.conf` file:
```
dnssec-policy default;
inline-signing yes;
```
# Maintenance
[maintenance](https://github.com/mux99/EPHEC-admin2/wiki/maintenance-documentation)
# Sources
* Graewe, Katrin, [Secure DNS](https://www.link11.com/en/glossar/secure-dns/), 05/03/2023, consulted on the 25/05/2023
* Various Authors, [DNSSEC Guide](https://bind9.readthedocs.io/en/v9.18.14/dnssec-guide.html), consulted on the 21/05/2023
* IBM Technology, [Why Secure DNS is Important](https://www.youtube.com/watch?v=iV8FYhYrUxI)