# Architecture
Global: 10.0.0.0/8

## DMZ [.0.0/28]
| service | address | active ports | Broadcasted ports |
| --- | --- | --- | --- |
| SOA | 172.16.0.2 | 53 | 53 |
| WEB server | 172.16.0.3 | 443 | 443 |
| MTA + dovecot pass-through | 172.16.0.4 | 25, 110| 25, 110|

## Trusted Zone [.0.16/28]
| service | address | active ports | Broadcasted ports |
| --- | --- | --- | --- |
| Web server | 172.16.0.18 | 443 | 453 |
| Web DB | 172.16.0.19 | 3306 | 3306 |
| Resolver | 172.16.0.20 | 53 | 63 |
| MDA | 172.16.0.21 | 110, 25 | 120, 125|

## Backup [.0.32/28]
| service | address | active ports | Broadcasted ports |
| --- | --- | --- | --- |
| backup DB | 172.16.0.34 | 3306 | 3316 |

## zone 1 [.1.0/24]
- pc: 'hangar' x1
- pc: 'atelier' x1
- pc: 'compta' x2

## zone 2 [.2.0/24]
- pc: 'secrètariat' x1
- pc: 'comerciaux' x2?
- pc: 'direction' x2

## zone 3 [.3.0/24]
- tel: 'wifi' x?

# shema
![](https://media.discordapp.net/attachments/1072258994183348348/1085588774060306493/architecture.png)
![](https://cdn.discordapp.com/attachments/1072258994183348348/1085201701906169946/image.png)