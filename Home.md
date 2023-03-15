# Architecture
Global: 10.0.0.0/8

## DMZ [0.0.0/28]
| service | address | active ports |
| --- | --- | --- |
| SOA | 10.0.0.1 | 53 |
| WEB server | 10.0.0.2 | 443 |
| Mail (postfix) + forward | 10.0.0.3 | 25, 110 + 110, 143|

## Trusted Zone [0.0.16/28]
| service | address | active ports |
| --- | --- | --- |
| Web server | 10.0.0.17 | 443 |
| Web DB | 10.0.0.18 | 3306 |
| Mail (dovecot) | 10.0.0.19 | 110, 143 |
| Resolver | 10.0.0.20 | 53 |

## Backup [0.0.32/28]
| service | address | active ports |
| --- | --- | --- |
| backup DB | 10.0.0.33 | 3306 |

## Users [1.0.0/16]
### zone 1 [1.1.0/24]
- pc: 'hangar' x1
- pc: 'atelier' x1
- pc: 'compta' x2

### zone 2 [1.2.0/24]
- pc: 'secrètariat' x1
- pc: 'comerciaux' x2?
- pc: 'direction' x2

### zone 3 [1.3.0/24]
- tel: 'wifi' x?

# shema
![](https://cdn.discordapp.com/attachments/1072258994183348348/1085201398066581574/Schema_darchitecture.png)
![](https://cdn.discordapp.com/attachments/1072258994183348348/1085201701906169946/image.png)