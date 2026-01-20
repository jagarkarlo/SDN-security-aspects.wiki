# (3) Vlastiti praktični dio (implementacija)

## Pregled sustava
Sustav se sastoji od:
- Ryu kontrolera koji upravlja OpenFlow switchom
- Mininet topologije s 3 hosta i 1 switchom
- dashboard sustava koji prikazuje događaje i statistiku

## Topologija
Mrežna topologija:

- `s1` = Open vSwitch (OpenFlow 1.3)
- `h1` = 10.0.0.1
- `h2` = 10.0.0.2
- `h3` = 10.0.0.3
- kontroler = 127.0.0.1:6653

## Pokretanje
1) pokrenuti kontroler:
- Ryu aplikacija sluša OpenFlow konekcije na portu 6653
- dashboard radi na portu 8080

2) pokrenuti Mininet topologiju:
- switch se spaja na kontroler
- hostovi dobivaju IP adrese

## Implementirane funkcionalnosti

### 1) Table-miss pravilo
Kontroler postavlja table-miss (priority 0) kako bi switch slao nepoznate tokove kontroleru.

### 2) L2 Learning Switch
Kontroler uči MAC→port mapiranje:
- ako zna port destinacije → proslijedi na taj port
- ako ne zna → flood

### 3) ACL (blokiranje na L4 razini)
ACL se provodi na kontroleru kao blokirajuće pravilo (blocklist):
- kada dođe TCP/UDP paket, kontroler provjerava kombinaciju:
  - src IP, dst IP, protokol, dst port
- ako je pravilo zabranjeno → instalira se DROP flow

Primjer pravila:
- blokiranje SSH prometa (TCP/22) s h1 prema h2

### 4) DDoS heuristika (flag)
U implementaciji postoji heuristika koja prati promet prema dst IP adresi:
- u vremenskom prozoru (npr. 5 sekundi) broji se broj različitih portova
- ako je prag prijeđen, događaj se označava kao **DDoS flagged**
- u ovoj verziji projekt ne blokira promet automatski nego samo bilježi događaj

### 5) Dashboard (UI + API)
Dashboard prikazuje:
- brojače (allowed, ACL drops, DDoS flags, events)
- grafove po sekundi
- tablicu zadnjih događaja

Rute:
- UI: `/dashboard`
- API: `/api/dashboard`
