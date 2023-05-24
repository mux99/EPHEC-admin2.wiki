# Architecture
Global: 10.0.0.0/8

## DMZ [.0.0/28]
| service | address | active ports | Broadcasted ports |
| --- | --- | --- | --- |
| SOA | 172.42.0.14 | 53 | 49200 |
| WEB server | 172.42.0.13 | 443 | / |
| MTA + dovecot pass-through | 172.42.0.12 | 25, 110| 49300, 49400|

## Trusted Zone [.0.16/28]
| service | address | active ports | Broadcasted ports |
| --- | --- | --- | --- |
| Web server | 172.42.0.30 | 443 | 49500 |
| Web DB | 172.42.0.29 | 3306 | 49600 |
| Resolver | 172.42.0.28 | 53 | 49700 |
| MDA | 172.42.0.27 | 110, 25 | 49800, 49900 |

## Backup [.0.32/28]
| service | address | active ports | Broadcasted ports |
| --- | --- | --- | --- |
| backup DB | 172.42.0.34 | 3306 | / |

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