# 4. Usporedba vlastitog rješenja s postojećim rješenjima

Ovo poglavlje uspoređuje implementirano SDN rješenje s (1) tradicionalnim mrežama te (2) drugim SDN kontrolerima. Fokus usporedbe je na načinu upravljanja pravilima, brzini primjene promjena, razini automatizacije i vidljivosti (monitoring), kao i na sigurnosnim funkcijama poput ACL-a i detekcije DDoS-a.

---

## 4.1 Usporedba s tradicionalnim mrežama

U tradicionalnim mrežama sigurnosna pravila (npr. ACL) najčešće se provode decentralizirano, na svakom pojedinačnom uređaju (switchu ili routeru). Takav pristup dobro funkcionira u manjim i stabilnim mrežama, ali postaje teško upravljiv kada se mreža širi ili kada su promjene česte.

### 4.1.1 Kako se ACL pravila konfiguriraju u tradicionalnim mrežama

U klasičnom modelu upravljanja mrežom:

- ACL pravila se često postavljaju **ručno** na svakom uređaju zasebno  
- promjene se provode kroz **statične konfiguracije** (CLI/GUI), uz potrebu za dokumentiranjem i koordinacijom
- dosljednost pravila ovisi o disciplini administratora (lako je pogriješiti ili nešto zaboraviti)
- otklanjanje problema (troubleshooting) često znači provjeravanje konfiguracije na više uređaja

Tipični problemi u praksi:

- **sporije uvođenje promjena** (svaki uređaj je posebna “točka konfiguracije”)
- **rizik nekonzistentnosti** (pravilo postoji na jednom switchu, ali ne i na drugom)
- **teže održavanje** u mrežama s puno segmenata i uređaja
- **slabija vidljivost** – događaji i statistika su raštrkani po uređajima, a centralni pregled zahtijeva dodatne sustave

### 4.1.2 Prednosti SDN pristupa u odnosu na tradicionalni model

U SDN-u se upravljačka ravnina (control plane) odvaja od podatkovne ravnine (data plane). Umjesto da svaki uređaj samostalno odlučuje i čuva pravila, odluke se centraliziraju u kontroleru.

U implementiranom sustavu to omogućuje:

- **centralnu primjenu pravila** na kontroleru (jedno mjesto za upravljanje)
- **brže uvođenje promjena** – pravilo se definira jednom, a kontroler ga instalira na switch
- **dinamičko instaliranje flow pravila** – pravila nastaju po potrebi, prema prometu i sigurnosnoj logici
- **lakše održavanje i monitoring** – kontroler može voditi evidenciju događaja i statistika u realnom vremenu

U kontekstu ovog projekta, dodatna prednost je što se ponašanje mreže može jasno pratiti i demonstrirati kroz OpenFlow mehanizme (npr. `PacketIn` i `FlowMod`).

---

## 4.2 Usporedba s drugim SDN kontrolerima

Na tržištu i u akademskoj zajednici postoje brojni SDN kontroleri, s različitim ciljevima: neki su fokusirani na produkcijske mreže i visoku dostupnost, dok su drugi namijenjeni edukaciji, prototipiranju i istraživanju.

### 4.2.1 Primjeri SDN kontrolera

**OpenDaylight (ODL)**  
- robustan i široko korišten u složenijim rješenjima  
- bogat ekosustav modula i integracija  
- pogodan za veće i heterogene mreže  
- često zahtijeva više resursa i kompleksniji setup

**ONOS (Open Network Operating System)**  
- fokusiran na produkcijske scenarije, performanse i skalabilnost  
- snažan u distribuiranim i visoko dostupnim kontrolnim ravninama  
- tipično korišten u telekom okruženjima i većim sustavima

**Ryu**  
- lagan i jednostavan, Python-based  
- odličan za edukaciju, prototipiranje i eksperimentiranje  
- nudi jasnu i transparentnu kontrolu OpenFlow događaja  
- idealan za implementacije koje žele naglasiti razumijevanje rada SDN-a

### 4.2.2 Zašto je u ovom projektu odabran Ryu

Ryu je odabran jer najbolje odgovara ciljevima projekta, koji su primarno:

- demonstracija SDN koncepta kroz jasnu implementaciju
- jednostavna integracija sigurnosnih mehanizama (ACL, heuristika)
- mogućnost brzih iteracija i testiranja u Mininet okruženju

Konkretno, prednosti odabira Ryu kontrolera u ovom projektu su:

- **jednostavna implementacija u Pythonu** (brži razvoj i lakše debugiranje)
- **brže iteracije razvoja** (manje “overheada” nego u težim frameworkovima)
- **transparentnost rada kontrolera**  
  - jasno se vidi tok obrade paketa: `PacketIn` → logika odlučivanja → `FlowMod`
  - pogodno za objašnjavanje rada sustava i dokumentiranje
- **dobra kompatibilnost s Mininet + Open vSwitch okruženjem**

Važno je napomenuti da bi u većim produkcijskim sustavima izbor kontrolera često ovisio o zahtjevima za HA (high availability), distribuiranosti, podršci za integracije i operativnim standardima. U ovom projektu, cilj je edukativna i praktična demonstracija funkcionalnosti, gdje Ryu ima najviše smisla.

---

## 4.3 Usporedba sigurnosnih funkcija

Sigurnosne funkcije u SDN okruženju mogu se implementirati na više razina, ovisno o kontroleru, dostupnim modulima i ciljevima sustava. Ovaj projekt implementira osnovne, ali reprezentativne mehanizme koji pokrivaju kontrolu pristupa i detekciju anomalija.

### 4.3.1 ACL (kontrola pristupa)

U ovom projektu ACL je implementiran kao logika unutar SDN kontrolera koja:

- analizira TCP/UDP promet na temelju L3/L4 atributa (IP adrese, protokol, port)
- za zabranjeni promet dinamički instalira **DROP flow pravila** u switch

Time se postiže sljedeće:

- **prvi paket** (ili prvi paketi) završavaju na kontroleru kroz `PacketIn`
- kontroler provjerava odgovara li promet zabranjenom pravilu
- ako je zabranjeno: instalira se **DROP flow** i daljnji paketi istog toka se odbacuju na switchu (data plane)
- kontroler se time rasterećuje jer se ponovljeni promet više ne šalje na kontroler

Ovakav pristup je sličan pristupu koji koriste i drugi SDN kontroleri, ali je ovdje naglasak na:

- jednostavnoj logici
- jasnoj demonstraciji kako se sigurnosna odluka “pretvara” u OpenFlow pravilo
- edukativnom prikazu dinamike instalacije pravila u stvarnom vremenu

**Primjer pravila iz projekta:**

- blokiranje SSH prometa (**TCP port 22**) s hosta `h1` prema hostu `h2`

### 4.3.2 DDoS detekcija (heuristika i “flagging”)

U sustavu je implementirana osnovna heuristika koja služi kao indikator sumnjivog ponašanja, odnosno potencijalnog DoS/DDoS scenarija.

Heuristika radi po principu:

- promatra promet prema određenoj odredišnoj IP adresi u vremenskom prozoru (npr. 5 sekundi)
- prati broj različitih odredišnih portova prema istoj IP adresi
- kada broj premaši prag, događaj se označava kao **DDoS flag**

U trenutnoj verziji implementacije:

- promet se **ne blokira automatski**
- sumnjivi događaji se **bilježe** i prikazuju u dashboardu
- cilj je demonstrirati detekciju i vidljivost, bez agresivnih automatskih mjera

Prednost ovakvog pristupa je što:

- smanjuje rizik “false positive” blokiranja legitimnog prometa
- daje administratoru uvid u ponašanje prometa prije reakcije
- omogućuje daljnje nadogradnje bez promjene osnovne arhitekture

### 4.3.3 Moguće nadogradnje sigurnosnih funkcija

Naprednija rješenja u praksi često uključuju dodatne mehanizme koji kombiniraju više metrika i aktivno reagiraju.

Primjeri mogućih nadogradnji:

- **automatsko privremeno blokiranje izvora napada** (*temporary drop / rate-limit*)
- **korištenje više metrika istovremeno**, npr.:
  - flow rate (broj novih tokova u sekundi)
  - packet rate (paketi u sekundi)
  - entropy (raspodjela IP/portova – indikator abnormalnosti)
- **korelacija događaja** kroz više vremenskih prozora i više odredišta
- **machine learning pristupi** za klasifikaciju anomalija (npr. model treniran na normalnom prometu)

U smislu arhitekture, SDN omogućuje da se takve nadogradnje relativno lako dodaju jer kontroler već ima centralnu točku promatranja i upravljanja pravilima.

---

## 4.4 Zaključak usporedbe

Najveća prednost rješenja u ovom projektu je **jednostavnost** i **visoka vidljivost rada** SDN sustava.

Ključne prednosti:

- pravila se instaliraju **dinamički**, prema stvarnom prometu i sigurnosnim odlukama
- moguće je provjeriti stanje u switchu kroz:
  - `ovs-ofctl dump-flows`
- dashboard daje pregled ključnih događaja u realnom vremenu:
  - ACL drop događaji
  - DDoS flag događaji
  - osnovna statistika prometa

Usporedno s tradicionalnim mrežama, SDN pristup omogućuje brže promjene, centralizirano upravljanje i lakši monitoring. U usporedbi s “težim” SDN kontrolerima (OpenDaylight/ONOS), Ryu se pokazuje kao optimalan izbor za edukativne i prototipne implementacije gdje su važni brz razvoj, transparentnost i jednostavna integracija sigurnosne logike.
