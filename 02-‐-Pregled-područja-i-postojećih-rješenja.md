# (2) Pregled područja i postojećih radova / rješenja

Ovo poglavlje daje teorijski pregled **SDN (Software-Defined Networking)** pristupa, uloge **OpenFlow** protokola te tipičnih **SDN kontrolera** i **sigurnosnih mehanizama** koji se u praksi implementiraju nad SDN arhitekturom. Naglasak je na sigurnosnim aspektima koji su relevantni za naš praktični dio: **ACL filtriranje, segmentacija/mikrosegmentacija, detekcija anomalija (DoS/DDoS) i monitoring**.

---

## SDN (Software-Defined Networking)

### Što je SDN?

**SDN** je mrežna arhitektura koja uvodi ključnu promjenu u odnosu na tradicionalne mreže:  
umjesto da svaki mrežni uređaj (switch/router) samostalno donosi odluke o prosljeđivanju prometa, SDN uvodi **centralizirano upravljanje** putem kontrolera.

U SDN-u se logika upravljanja mrežom odvaja od samog prosljeđivanja paketa, što se najčešće opisuje kroz:

- **Control plane** – dio sustava koji donosi odluke (politike, pravila, sigurnosne odluke) i upravlja mrežom  
- **Data plane** – dio sustava koji stvarno prosljeđuje pakete prema pravilima (switch uređaji)

Drugim riječima:  
**kontroler “razmišlja” (control plane), a switch “prosljeđuje” (data plane).**

---

### Zašto se SDN koristi?

SDN se koristi jer omogućuje:

- **Centralizirano upravljanje**: jedno mjesto za konfiguraciju pravila i politika
- **Programabilnost mreže**: pravila se mogu definirati i mijenjati kroz kod / API
- **Bržu automatizaciju**: jednostavnije uvođenje novih pravila (npr. ACL, segmentacija)
- **Bolju vidljivost i monitoring**: kontroler može prikupljati statistike i događaje
- **Fleksibilnost u sigurnosti**: moguće je dinamički reagirati na događaje (npr. detekcija napada → automatsko blokiranje)

---

### Izazovi i nedostaci SDN-a

Iako SDN donosi prednosti, postoje i izazovi:

- **Single point of failure**: ako kontroler padne ili postane nedostupan, mreža može izgubiti centralno upravljanje
- **Sigurnost kontrolera**: kompromitiran kontroler znači kompromitiranu mrežu
- **Performanse**: loše dizajnirana pravila ili previše događaja može opteretiti kontroler
- **Balans sigurnost/performance**: stroga sigurnosna politika može povećati latenciju ili složenost pravila

---

## OpenFlow

### Uloga OpenFlow protokola

**OpenFlow** je standardizirani protokol koji omogućuje komunikaciju između SDN kontrolera i switch uređaja (data plane).  
Kontroler koristi OpenFlow kako bi:

- instalirao pravila u switch (**flow entries**)
- prikupljao statistike i događaje
- dobivao obavijesti kada switch ne zna što napraviti s paketom (npr. *table-miss*)

U našem projektu koristi se **OpenFlow 1.3**, verzija koja pruža dovoljno napredne mogućnosti (match uvjeti, prioritete, tablice) pogodne za sigurnosne politike.

---

### Flow pravila (flow entries)

Flow pravilo se konceptualno sastoji od:

1. **Match (uvjeti)**  
   Određuje koji promet “pogađa” pravilo. Primjeri match uvjeta:
   - IP adresa izvora/odredišta
   - L4 protokol (TCP/UDP/ICMP)
   - TCP/UDP portovi (npr. 80, 22)
   - MAC adrese, VLAN tagovi (ovisno o konfiguraciji)

2. **Actions (akcije)**  
   Što se dogodi s paketom koji odgovara match uvjetima, npr.:
   - **FORWARD** (proslijedi na port)
   - **DROP** (odbaci paket)
   - **SEND TO CONTROLLER** (pošalji kontroleru)
   - označavanje/metapodaci (ovisno o scenariju)

3. **Priority (prioritet)**  
   Ako više pravila može odgovarati prometu, prioritet određuje koje se primjenjuje prvo.

---

### Dinamička instalacija pravila

Jedna od ključnih ideja SDN-a je da se pravila mogu instalirati:

- **statički** (unaprijed definirana)
- **dinamički** (na temelju događaja u mreži)

Primjer dinamičkog ponašanja:
- switch primi promet koji nema pravilo → šalje upit kontroleru
- kontroler odlučuje (npr. dopušteno/blokirano) i instalira pravilo u flow tablicu
- sljedeći paketi se obrađuju lokalno na switchu bez dodatnog opterećenja kontrolera

Ovo je važno za sigurnost jer omogućuje *reaktivnu* obranu (npr. napad → automatski DROP).

---

## SDN kontroleri (primjeri)

SDN kontroler je “mozak” SDN mreže. U praksi postoje različiti kontroleri, a odabir ovisi o cilju: edukacija, istraživanje ili produkcija.

### Ryu
- implementiran u **Pythonu**
- vrlo pogodan za **edukaciju i prototipiranje**
- jednostavno proširiv: moguće brzo implementirati ACL, detekcije i monitoring
- često korišten uz Mininet u laboratorijskim okruženjima

### OpenDaylight (ODL)
- jedan od najpoznatijih open-source SDN kontrolera
- bogat ekosustav i GUI mogućnosti
- često korišten za veće demonstracije i istraživanja

### ONOS
- fokus na performanse i stabilnost u većim mrežama
- pogodniji za produkcijske scenarije

U našem projektu fokus je na **Ryu kontroleru** jer omogućuje jasnu i brzu implementaciju sigurnosne logike u Pythonu.

---

## Sigurnosni mehanizmi u SDN-u

SDN pruža dobru osnovu za sigurnost jer kontroler vidi mrežu centralno i može provoditi politike konzistentno.

Tipični sigurnosni mehanizmi uključuju:

### 1) ACL filtriranje (L3/L4)
**ACL (Access Control List)** pravila ograničavaju promet prema:
- IP adresama (izvor/odredište)
- portovima (npr. blok SSH 22, dopušten HTTP 80)
- protokolima (TCP/UDP/ICMP)

U SDN-u ACL se implementira kroz flow pravila koja rade **DROP** ili **ALLOW**.

---

### 2) Segmentacija i mikrosegmentacija
Segmentacija znači podjelu mreže na dijelove (zone) s različitim pravilima.  
Mikrosegmentacija je preciznija varijanta gdje se pravila primjenjuju granularno po hostu/toku.

Primjer:
- h1 ne smije komunicirati s h3 (DROP)
- h3 smije komunicirati s h2 (ALLOW)

Ovakav pristup smanjuje “lateral movement” u slučaju kompromitacije uređaja.

---

### 3) Detekcija anomalija (DoS/DDoS)
SDN kontroler može pratiti statistike tokova i prepoznati sumnjive obrasce:
- nagli porast broja novih flowova
- ponavljajući promet prema mnogo portova
- neuobičajen volumen prometa u kratkom vremenu

Kod detekcije se mogu primijeniti obrambene mjere:
- privremeno blokiranje izvora
- označavanje događaja (flag)
- instalacija restriktivnih pravila u switch

---

### 4) Monitoring i logiranje
Monitoring je ključan za sigurnost jer omogućuje:
- uvid u trenutno stanje prometa
- praćenje “allowed” i “dropped” paketa
- pregled događaja (npr. ACL DROP, DDoS flag)
- evidenciju aktivnosti radi analize i izvještavanja

U našem projektu je monitoring prikazan kroz **dashboard** (UI + API), koji u realnom vremenu prikazuje metrike i događaje.

---

## Fokus našeg projekta

Naš projekt demonstrira praktičnu primjenu sigurnosnih koncepata u SDN-u kroz:

- **L2 Learning switch** funkcionalnost (osnovno prosljeđivanje: MAC → port)
- **ACL pravila** (blokiranje/dopuštanje L3/L4 tokova)
- **segmentaciju/mikrosegmentaciju** (ograničavanje komunikacije između hostova)
- **heuristiku za DoS/DDoS** (detekcija i označavanje/reakcija)
- **dashboard monitoring** (real-time prikaz metrika i event log)

Praktični dio je izveden u laboratorijskom okruženju koristeći Mininet + Open vSwitch te Ryu kontroler (OpenFlow 1.3).

---

## Povezivanje teorijskih koncepata s praktičnom implementacijom

Nakon teorijskog pregleda SDN arhitekture, OpenFlow protokola i sigurnosnih mehanizama, u ovom dijelu objašnjava se kako su navedeni koncepti **konkretno primijenjeni u praktičnom dijelu projekta**.

Cilj implementacije nije izgradnja produkcijskog SDN sustava, već **demonstracija osnovnih sigurnosnih mehanizama** i njihovo ponašanje u kontroliranom laboratorijskom okruženju.

---

### Implementacija SDN arhitekture u projektu

Projekt koristi klasičnu SDN arhitekturu s jasnom podjelom na:

- **Control plane** – implementiran kroz Ryu SDN kontroler  
- **Data plane** – implementiran kroz Open vSwitch (OVS) unutar Mininet okruženja

Ryu kontroler preuzima ulogu centralne točke odlučivanja, dok Open vSwitch izvršava pravila koja kontroler dinamički instalira putem OpenFlow protokola (verzija 1.3).

Mininet omogućuje emulaciju mreže s više hostova i jednim OpenFlow switchom, čime se postiže realističan, ali jednostavan testni scenarij.

---

### Primjena OpenFlow pravila u praksi

U projektu se OpenFlow koristi za instalaciju **flow pravila** koja definiraju:

- koji promet je dopušten (ALLOW)
- koji promet se blokira (DROP)
- koji paketi se šalju kontroleru na daljnju obradu (table-miss)

Flow pravila koriste kombinaciju L2, L3 i L4 uvjeta, uključujući:
- IP adrese izvora i odredišta
- transportni protokol (TCP)
- odredišne portove (npr. 80, 22)

Ovakav pristup omogućuje preciznu kontrolu nad prometom te implementaciju sigurnosnih politika na razini pojedinih tokova.

---

### L2 Learning switch funkcionalnost

Kako bi mreža mogla normalno funkcionirati, kontroler implementira **L2 learning switch logiku**.  
Kontroler uči mapiranje između MAC adresa i portova na kojima se nalaze hostovi.

Na temelju tih informacija omogućeno je:
- ispravno prosljeđivanje paketa
- smanjenje nepotrebnog floodanja prometa
- realistična simulacija ponašanja standardnog Ethernet switcha

Ova funkcionalnost služi kao temelj na koji se nadograđuju sigurnosni mehanizmi.

---

### Implementacija ACL sigurnosnih pravila

ACL (Access Control List) mehanizam implementiran je kroz skup pravila unutar kontrolera koji analiziraju promet na L3 i L4 razini.

Primjeri primijenjenih pravila uključuju:
- dopuštanje HTTP prometa (TCP port 80)
- blokiranje SSH prometa (TCP port 22)
- selektivno blokiranje komunikacije između određenih hostova (mikrosegmentacija)

Kada promet odgovara pravilu koje je označeno kao zabranjeno, kontroler:
- instalira DROP pravilo u switch
- bilježi događaj kao ACL DROP
- ažurira statistike koje se prikazuju na dashboardu

---

### Mikrosegmentacija i kontrola lateralnog prometa

Projekt demonstrira osnovni koncept **mikrosegmentacije**, gdje se promet ne kontrolira samo prema portovima i protokolima, već i prema izvoru i odredištu komunikacije.

Ovakav pristup omogućuje:
- ograničavanje lateralnog kretanja u mreži
- preciznu kontrolu pristupa između pojedinih hostova
- simulaciju realnih sigurnosnih politika unutar podatkovnih centara

Mikrosegmentacija se u SDN-u ostvaruje jednostavnom izmjenom flow pravila, bez potrebe za fizičkom rekonfiguracijom mreže.

---

### Heuristika za DoS/DDoS detekciju

Projekt implementira jednostavnu heuristiku za detekciju DoS/DDoS napada temeljenu na ponašanju mrežnog prometa.

Kontroler prati:
- broj novih tokova u određenom vremenskom intervalu
- učestalost zahtjeva koji uzrokuju table-miss događaje

Ako se detektira neuobičajeno velik broj novih tokova u kratkom vremenu, promet se označava kao potencijalno zlonamjeran.

U takvim slučajevima kontroler može:
- podići sigurnosni flag
- instalirati restriktivnija pravila
- evidentirati događaj u sustavu za nadzor

Ova heuristika ne predstavlja potpuni sustav za obranu od DDoS napada, već služi kao demonstracija kako SDN omogućuje brzu reakciju na anomalije.

---

### Monitoring i vizualizacija stanja mreže

Kako bi se osigurala vidljivost nad stanjem mreže, implementiran je **monitoring sloj** u obliku web dashboarda.

Dashboard koristi REST API za dohvaćanje podataka iz kontrolera i omogućuje:
- prikaz broja dopuštenih tokova
- prikaz broja blokiranih tokova (ACL DROP)
- prikaz sigurnosnih događaja (npr. DDoS flag)
- pregled događaja u realnom vremenu

Ovakav pristup naglašava važnost **observability-a** u SDN sustavima, gdje centralizirani kontroler omogućuje jednostavno prikupljanje i prikaz mrežnih metrika.

---

### Sažetak povezanosti teorije i prakse

Implementacija u ovom projektu pokazuje kako se teorijski koncepti SDN-a mogu izravno preslikati u praktično rješenje:

- razdvajanje control i data plane-a
- dinamička instalacija OpenFlow pravila
- primjena ACL i mikrosegmentacije
- osnovna detekcija anomalija
- centralizirani monitoring i upravljanje

Time se potvrđuje da SDN arhitektura predstavlja prikladan temelj za implementaciju fleksibilnih i programabilnih sigurnosnih mehanizama u mrežama.


## Napomena o literaturi

Za teorijski dio preporučuje se korištenje znanstvenih izvora i radova dostupnih kroz **Google Scholar**.  
U literaturi se fokus stavlja na:
- osnovne principe SDN-a
- OpenFlow arhitekturu i flow tablice
- sigurnosne izazove SDN-a (kontroler kao kritična točka)
- primjene ACL-a, segmentacije i detekcije anomalija u SDN-u
- monitoring i telemetriju u programabilnim mrežama

