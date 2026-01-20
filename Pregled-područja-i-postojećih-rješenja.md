# (2) Pregled područja i postojećih radova / rješenja

## SDN (Software-Defined Networking)
SDN je arhitektura mreža koja odvaja:
- **Control plane**: donošenje odluka i logika upravljanja (kontroler)
- **Data plane**: prosljeđivanje prometa (switch)

Prednosti SDN-a:
- centralizirano upravljanje i bolja kontrola
- jednostavnija automatizacija mrežnih politika
- brzo uvođenje sigurnosnih pravila i segmentacije

Nedostaci / izazovi:
- kontroler može biti “single point of failure”
- sigurnost kontrolera postaje kritična
- potrebno je balansirati sigurnost i performanse

## OpenFlow
OpenFlow je protokol kojim kontroler upravlja switch uređajima preko flow pravila. Pravila se sastoje od:
- **match** (uvjeti prepoznavanja prometa)
- **actions** (što učiniti s paketom)
- **priority** (prioritet primjene pravila)

OpenFlow 1.3 omogućuje detaljne match uvjete (npr. IP + TCP port) i prikladan je za sigurnosne politike poput ACL-a.

## SDN kontroleri (primjeri)
U praksi se često koriste:
- **Ryu** (Python, jednostavan za edukaciju i prototipe)
- **OpenDaylight** (širi ekosustav i GUI mogućnosti)
- **ONOS** (usmjeren na performanse i produkcijske scenarije)

## Sigurnosni mehanizmi u SDN-u
Tipični sigurnosni mehanizmi uključuju:
- **ACL** filtriranje prometa (L3/L4)
- segmentaciju i mikrosegmentaciju
- detekciju anomalija (DoS/DDoS)
- monitoring i logiranje događaja

Ovaj projekt fokusira se na demonstraciju:
- ACL blokiranja određenih tokova
- heuristike za “DDoS flagged” detekciju
- prikaz metrike kroz dashboard

## Napomena o literaturi
Za akademski dio rada preporučuje se korištenje znanstvenih izvora s Google Scholar:
https://scholar.google.com/
