# (4) Usporedba vlastitog rješenja s postojećim rješenjima

## Usporedba s tradicionalnim mrežama
U tradicionalnim mrežama ACL pravila se često konfiguriraju:
- ručno na svakom switchu/routeru
- kroz statične konfiguracije

U SDN-u se pravila provode centralno na kontroleru, što omogućuje:
- brže uvođenje promjena
- dinamičko instaliranje flowova
- lakše održavanje i monitoring

## Usporedba s drugim SDN kontrolerima
Primjeri SDN rješenja:
- OpenDaylight: robustan i bogat ekosustav, često korišten u kompleksnijim projektima
- ONOS: fokusiran na performanse i produkcijske scenarije
- Ryu: lagan, Python-based, odličan za edukaciju i prototipiranje

U ovom projektu Ryu je odabran zbog:
- jednostavne implementacije u Pythonu
- brze iteracije razvoja
- transparentnosti u načinu rada (PacketIn → FlowMod)

## Usporedba sigurnosnih funkcija
### ACL
Projekt implementira osnovni ACL pristup koji dinamički stvara DROP flow pravila za zabranjeni promet.
Slična funkcionalnost postoji i u drugim kontrolerima, ali ova implementacija je jednostavna i edukativna.

### DDoS detekcija
Projekt koristi heuristiku “flagging” mehanizma:
- detektira sumnjivo ponašanje
- bilježi događaje u dashboardu

Naprednija rješenja bi mogla uključiti:
- automatsko blokiranje izvora napada (temporary drop)
- korištenje machine learning modela
- korelaciju više metrika (flow rate, packet rate, entropy)

## Zaključak usporedbe
Najveća prednost rješenja u ovom projektu je jednostavnost i vidljivost rada:
- pravila se instaliraju dinamički
- moguće ih je provjeriti kroz `ovs-ofctl dump-flows`
- dashboard daje pregled ključnih događaja u realnom vremenu
