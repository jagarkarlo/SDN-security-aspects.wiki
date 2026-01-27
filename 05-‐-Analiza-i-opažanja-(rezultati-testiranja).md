# 4b. Analiza i opažanja (rezultati testiranja)

Ova sekcija prikazuje detaljnu analizu rezultata testiranja implementiranog **SDN sustava**, s ciljem provjere funkcionalnosti, sigurnosnih mehanizama i vidljivosti rada mreže. Testiranja su provedena u emuliranom okruženju koristeći Mininet, Open vSwitch i Ryu SDN kontroler, uz praćenje događaja putem web dashboarda.

---

## 1. Povezivost i osnovno prosljeđivanje prometa

Osnovni test povezivosti proveden je pomoću naredbe `pingall` unutar Mininet okruženja.

Rezultati testa potvrđuju sljedeće:

- svi hostovi u topologiji međusobno su dostupni
- ICMP paketi se uspješno prosljeđuju između hostova
- ne dolazi do gubitka paketa u normalnim uvjetima rada

Ovi rezultati potvrđuju da:

- **L2 learning switch logika** radi ispravno
- kontroler uspješno uči mapiranje **MAC adresa na portove**
- nakon inicijalnog učenja, promet se prosljeđuje direktno na razini switcha bez dodatnog angažmana kontrolera

Time je potvrđena ispravna osnovna funkcionalnost mreže i stabilna komunikacija između svih čvorova.

---

## 2. ACL blokiranje prometa

Test ACL mehanizma proveden je generiranjem prometa koji je unaprijed definiran kao zabranjen.

### Scenarij testiranja

- TCP promet na **port 22 (SSH)**
- izvor: `h1`
- odredište: `h2`

### Opažanja tijekom testiranja

Prilikom slanja zabranjenog prometa uočeno je sljedeće:

- kontroler prima `PacketIn` događaj za prvi paket toka
- provjerom ACL pravila kontroler identificira promet kao zabranjen
- kontroler instalira **DROP flow pravilo** s višim prioritetom (npr. `priority = 150`)
- promet se **ne prosljeđuje prema odredišnom hostu**
- daljnji paketi istog toka se odbacuju izravno na switchu
- događaj se evidentira i prikazuje u dashboardu kao **ACL drop**

### Zaključak

Rezultati testiranja potvrđuju da:

- ACL mehanizam radi ispravno
- sigurnosne politike se uspješno provode **centralizirano na SDN kontroleru**
- dinamička instalacija flow pravila učinkovito rasterećuje kontroler
- ponašanje sustava je determinističko i transparentno

---

## 3. DDoS heuristika (flag)

DDoS heuristika testirana je simulacijom scenarija s povećanim brojem paketa prema jednom cilju, uz korištenje većeg broja različitih odredišnih portova.

### Scenarij testiranja

- veliki broj paketa u kratkom vremenskom intervalu
- isti odredišni IP
- različiti odredišni portovi
- vremenski prozor praćenja (npr. 5 sekundi)

### Opažanja tijekom testiranja

Tijekom testiranja uočeno je:

- kontroler detektira neuobičajen obrazac prometa
- aktivnost se označava kao **“DDoS flagged”**
- brojači i događaji se ažuriraju u stvarnom vremenu
- događaji su vidljivi na dashboardu zajedno s pripadajućim metapodacima

### Napomena o implementaciji

U trenutnoj verziji sustava:

- heuristika se koristi isključivo za **detekciju i označavanje (flagging)**
- **ne provodi se automatsko blokiranje prometa**
- odluka o reakciji ostaje na administratoru

Ovakav pristup omogućuje:

- analizu ponašanja prije primjene restriktivnih mjera
- smanjenje rizika lažno pozitivnih detekcija
- jednostavno proširenje sustava u budućnosti

---

## 4. Monitoring i dashboard

Web dashboard predstavlja ključni alat za praćenje rada sustava i analizu sigurnosnih događaja u realnom vremenu.

Dashboard omogućuje jasan i pregledan uvid u:

- **ukupne brojače događaja**, uključujući:
  - dozvoljeni promet
  - ACL drop događaje
  - DDoS flag događaje
- **promjene kroz vrijeme**, prikazane pomoću grafa *“per second”*
- **tablicu posljednjih događaja**, s detaljima kao što su:
  - izvorna IP adresa
  - odredišna IP adresa
  - korišteni port i protokol

### Značaj monitoringa

Ovakav oblik monitoringa:

- značajno olakšava demonstraciju rada SDN sustava
- omogućuje brzu analizu i razumijevanje sigurnosnih događaja
- predstavlja čvrstu osnovu za buduća poboljšanja, poput:
  - automatske mitigacije napada
  - naprednije analitike i korelacije događaja

---

## Zaključak analize

Provedena testiranja pokazuju da implementirani SDN sustav:

- ispravno prosljeđuje legitimni promet
- uspješno provodi osnovne sigurnosne funkcije putem ACL mehanizma
- omogućuje prepoznavanje sumnjivih obrazaca prometa kroz DDoS heuristiku
- pruža visoku razinu vidljivosti i nadzora putem web dashboarda

Rezultati potvrđuju da sustav ispunjava ciljeve projekta te predstavlja stabilnu i proširivu osnovu za daljnji razvoj naprednijih sigurnosnih funkcionalnosti u SDN okruženju.


# 4c. Ograničenja sustava

Iako implementirani SDN sustav uspješno demonstrira osnovne funkcionalnosti upravljanja prometom i sigurnosne mehanizme, važno je istaknuti njegova ograničenja. Ova ograničenja proizlaze prvenstveno iz edukativne i prototipne prirode projekta te pojednostavljene topologije i implementacije.

---

## Ograničenja mrežne topologije

Implementacija koristi jednostavnu mrežnu topologiju koja se sastoji od jednog OpenFlow switcha i tri hosta. Takva topologija pogodna je za testiranje i demonstraciju osnovnih SDN koncepata, ali ima sljedeća ograničenja:

- ne odražava kompleksnost stvarnih mreža s više switcha i hijerarhijskom strukturom
- ne omogućuje testiranje međuswitch komunikacije i višerazinskog routanja
- ne pruža uvid u ponašanje sustava u većim i opterećenijim mrežama

Zbog toga se rezultati testiranja ne mogu izravno generalizirati na produkcijska okruženja bez dodatnih prilagodbi.

---

## Ograničenja skalabilnosti

Sustav je dizajniran kao centralizirani SDN model s jednim kontrolerom. Takav pristup ima određena ograničenja u pogledu skalabilnosti:

- sav nepoznati ili novi promet inicijalno se šalje na kontroler (`PacketIn`)
- povećani broj tokova može dovesti do većeg opterećenja kontrolera
- ne postoji mehanizam za distribuirani ili redundantni kontroler (HA)

U većim mrežama bilo bi potrebno implementirati dodatne mehanizme poput distribuiranih kontrolera ili optimizacije učestalosti `PacketIn` događaja.

---

## Ograničenja ACL implementacije

ACL mehanizam u projektu implementiran je kao osnovna demonstracija kontrole pristupa na L4 razini. Ograničenja uključuju:

- statički definirana pravila (bez dinamičkog učitavanja iz konfiguracije ili baze)
- nedostatak vremenski ograničenih pravila (npr. privremeni blok)
- nema hijerarhije ili grupiranja pravila (policy-based ACL)
- pravila se primjenjuju samo na osnovne L3/L4 atribute

U produkcijskim sustavima ACL funkcionalnost bi često bila znatno složenija i integrirana s vanjskim sustavima (npr. identitet korisnika, aplikacijski kontekst).

---

## Ograničenja DDoS detekcije

Implementirana DDoS detekcija temelji se na jednostavnoj heuristici koja promatra broj različitih odredišnih portova u određenom vremenskom prozoru. Takav pristup ima nekoliko ograničenja:

- moguće su lažno pozitivne detekcije (npr. legitimni sken servisa)
- heuristika ne uzima u obzir dodatne metrike poput:
  - brzine paketa
  - broja tokova
  - entropije izvorišnih IP adresa
- ne provodi se automatska mitigacija napada

Sustav se trenutno oslanja na **flagging pristup**, koji služi isključivo za detekciju i obavještavanje administratora.

---

## Ograničenja monitoringa i vizualizacije

Iako dashboard pruža jasan pregled osnovnih događaja, postoje određena ograničenja:

- prikazuju se samo osnovne metrike i brojači
- ne postoji dugoročna pohrana podataka (historical data)
- ne postoji filtriranje ili napredno pretraživanje događaja
- nema integracije s vanjskim monitoring alatima (npr. Prometheus, Grafana)

Dashboard je prvenstveno namijenjen demonstraciji i praćenju rada sustava u realnom vremenu, a ne dubinskoj analizi performansi.

---

## Zaključak ograničenja

Ograničenja sustava su očekivana s obzirom na ciljeve projekta i korištene alate. Implementacija je svjesno pojednostavljena kako bi:

- jasno demonstrirala SDN koncepte
- omogućila transparentno praćenje rada kontrolera
- poslužila kao edukativna i istraživačka platforma

Unatoč navedenim ograničenjima, arhitektura sustava pruža dobru osnovu za daljnje nadogradnje i proširenja u budućem radu.

