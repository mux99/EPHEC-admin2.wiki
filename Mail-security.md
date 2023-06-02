by Maxime

# What are we protecting ?
- the confidentiality of the emails, in transit or siting inside the inboxes
- the reputation of the company's domain
- the clients and employees of the company

# Vulnerabilities and threats
Because e-mail is a widely used technology it is a frequent target of attacks that can vary in form and threat level.
## Social engineering
In a lot of cases, attackers will need to use social engineering in order to gain trust or informations from a victim. This is the root of a lot of problems with email servers. Social engineering is not a threat but a powrefull and dangerous tool that the company should take into consideration and that every client and emplyee should be aware of.
## Spam
Spam are the most common threat when it comes to email, it consists in sending a large amount of unsolicited email to a target. Those email can themselves be attempts at phishing or malware distribution.
## Phishing and spear Phising
Phishing is a very classic way of an attacker to try and get sensitive informations from a victim. The attacker will, most of the time, inpersonate a trusted entity. Spear phishing are a more targeted version of phishing, spear phishing will be directed to a specific individual or institution.
## Email Spoofing
This is the creation of emails with false sender adresses in order to gain trust. Email spoofing could be a part of a phishing campaign.
## Malware distribution
A large variety of malwares can be distributed via email, ranging from minor viruses to ransomwares. Sometimes distributing a malware will be the objective of a phishing or spear phishing campaign.
## Distributed denial-of-service or DDoS
A DDoS attack is a malicious attempt to disrupt the normal operations of a system by sending a very large amount of requests to said system. In the case of a mail server, a DDoS attack can be performed by trying to brute force a password, or by email bombing (sending a very large amount of emails). Tje point of a DDoS attack is to slow down or crash a targeted system.
## Directory Harvest Attacks or DHA
A DHA is a process with the goal of finding valid email adresses in a mail server in ordre to target those emails with email bombs, spam or phishing.
## Man-in-the-Middle
This type of attack involves an attacker intercepting and possibly altering the content of an exchange between to victims.
## Password and identity theft
Once an attacker has access to restricted informations, they can use it in ordre to impersonate trusted personel in order to steal money or even more restricted informations (like credit card infos, passwords ...)
## Zero-Day Threats
This type of threats consiste in the usage of an unknown vulnerability in a system in order to gain access to restricted informations. They are called "Zero-day" because there is no defens known at the time of the first attack. The best way to defend against those attacks is to avoid having vulnerabilies in a system.
## Insider Threats
Persons with access to restricted informations could become a danger to a system if those people decide to cause harm to a company (an unhappy employee for example)

# Associated risks
All the threats faced by a mail server range in probability and severity.
- `Social engineering` is probably the most frequent threat when it comes to mail. It's severity and effectiveness depends on the person that are targeted and what are the goals of the attackers.
- `Spam` is also really frequent but is not a big threat most of the time.
- `Phishing and spear phishing` are common threats but spear phishing is less common but a lot more dangerous due to its ability to mislead peoples.
- `Email spoofing` is really common but is not a big risk in itself, it becomes more dangerous when it's used with social engineering and phishing. An other danger of email spoofing is that it can harm the reputation of the company that has their email impersonated
- `Malware distribution` can be really dangerous and cause large amount of damages to either clients or companies and it is a frequent occurence.
- `DDoS attacks` are less frequent and most of the time will not cause irreversible damages to a service. It can harm slightly the reputation of a buisness and caus it to loos money however.
- `DHA` are common but not talked about a lot because they are not directly a threat, but the results of a DHA can make the life of the attackers a lot easier when it comes to performing DDoS attacks or spear phishing.
- `Man in the middle` attacks not as frequent but can cause really serious problems when it comes to sesitive data privacy and the reputation of a company
- `Password and identity theft` are on the rarer side because they can only occures after an severe and sucessful attack 
- `Zero-Day Threats` are rare, and their risks depends on the type of breach left in the system
- `Insider Threats` are also rare, but their consequences can be quite severe if the insider has high credentials
# Sorting of the different risks
|Risk|Likeliness|Impact
|---|---|---|
|Social engineering|High|Low, Medium paired with other attacks
|Spam|High|Low
|Phishing|High|High
|Spear Phishing|Medium|High and has a greater success rate than simple phishing
|Email spoofing|High|Low, Medium paired with other attacks
|Malware distribution|High|High
|DDoS attacks|Medium|Medium
|DHA|High|Low but facilitates other attacks
|Man in the middle|Low|High
|Password and identity theft|Low|Very High
|Zero-Day Threats|Low|High but can vary on the breach
|Insider Threats|Low|High but depends on the insider's credientials
# Countermesures identification
forming the personel to help them spot phishing attempt and to have more secure habits when they use the mail server is one of the most important aspect of security when we talk about mail. Talking about security and the potiential threats with the clients can also help reduce some threats and increase the trust of the clients in the company.

Correctly setting up the email server can prevent a lot of Zero-day attacks. Using atiypical address format (adding the hiring year of an employee in their email address for example) and sending false non-delivery reports (NDRs) can help prevent DHA attacks. Also correctly setting up autorisation among the employees can greatly reduce the risks of a inner man attack.

There is a lot of ways to help prevent against a DDoS attack, but most of the time the challenge of a DDoS attacks is to differentiate between the attacker trafic and the normal trafic. The largest and the more complex the attack, the higher is the chance to have an impact on the normal trafic. Setting up things like a rate limiter, a web application firewall or an anycast network diffusion can help a lot. In the worst case scenario (if the DDoS attack is trying to bruteforce passwords for example) you can set up Blackhole routing, but it will also stop normal trafic.

Spam filters like spam-assasin are a really usefull tool when it comes to mail. Most of the threats faced by a mail server have spam mail as their roots.

An SPF record can help protect both parties in a mail communication from phishing, spoofing and spam.

DKIM is a protocol that allows the sender of an email to sign it in a way that a mailbox provider can verify, preventing email spoofing and protecting the client.

DMARC is a standard that prevents spammeres from spoofing the domain of a user, in this case a company. This way protecting the image of the company.

SSL is a standard technology that encrypts the exchange of data between two servers. Making an exchange secure in this way helps prevent Man-in-the-middle attacks.
# Countermesures setup
### DMARC
seting up dmark is straightforward, it is simply a new record of TXT type in the SOA.
`_dmarc.m2-7.ephec-ti.be. IN TXT "v=DMARC1; p=quarantine; sp=quarantine; rua=mailto:test@m2-7.ephec-ti.be"`
it is added to the `m2-7.ephec-ti.be` sone file.

### DKIM
to setup dkim a pair of private and public key need to be generated, via `opendkim` or a specialized website.

the public key need to be setup as a new TXT record of the `m2-7.ephec-ti.be` zone file as follows.
`default._domainkey IN TXT "v=DKIM1; t=s; p=<replace with the key>"`

the private key is given to the opendkim instance running on the postfix server.

 ### spf
je l'ai pas fait je sait pas

### spam-assasin
after openassasin has been installed on the mail server, two files need to be setup:
`/etc/spamassassin/local.cf` should look something like this:
```
rewrite_header Subject ***** SPAM _SCORE_ *****
report_safe             0
required_score          5.0
use_bayes               1
use_bayes_rules         1
bayes_auto_learn        1
skip_rbl_checks         0
use_razor2              0
use_dcc                 0
use_pyzor               0

logfile /var/log/spamassassin/spamd.log
logformat raw
```
it contains the parameters used by spamassasin

the second, `/etc/default/spamassassin` contains the options like the pid and the log parameters. it loks like this:
```
ENABLED=1
SPAMD_HOME="/home/spamd/"
OPTIONS="--create-prefs --max-children 5 --username spamd --helper-home-dir ${SPAMD_HOME} -s ${SPAMD_HOME}spamd.log"
PIDFILE="${SPAMD_HOME}spamd.pid"
CRON=1spamc -t < /home/user/message.txt 
```
# Residual risks
Some risks like Zero day threats and Insider threats can't really be predicted and are really hard to prevent against.
DHA are also almost really hard to completly avoid.
Really complex and massive DDoS attacks will almost always have an impact on the normal trafic no matter what, the best is to try and mitigate the effects.
And things like Social engineering and phishing will always exist.
# Maintenance
[maintenance](https://github.com/mux99/EPHEC-admin2/wiki/maintenance-documentation)
# Sources
- https://www.thesslstore.com/blog/10-email-server-security-best-practices-to-secure-your-email-server/
- https://postmarkapp.com/guides/spf
- https://www.proofpoint.com/us/threat-reference/dkim
- https://postmarkapp.com/guides/dmarc
- https://www.digicert.com/what-is-ssl-tls-and-https
- https://bok.ahima.org/doc?oid=99319
- https://www.cloudflare.com/learning/ddos/what-is-a-ddos-attack/
- https://www.techslang.com/definition/what-is-an-email-bomb/
- https://www.electric.ai/blog/directory-harvest-attack-prevention-4-ways-to-protect-your-company