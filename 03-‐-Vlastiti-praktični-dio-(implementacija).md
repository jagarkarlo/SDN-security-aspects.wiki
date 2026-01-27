# 3. Vlastiti praktični dio (implementacija)

## 3.1 Pregled sustava

U ovom poglavlju opisana je implementacija praktičnog **SDN sustava** koji demonstrira osnovne sigurnosne mehanizme u *Software-Defined Networking* okruženju. Cilj implementacije je prikazati kako **centralizirani SDN kontroler** može upravljati mrežnim prometom, primjenjivati sigurnosna pravila te nadzirati stanje mreže u stvarnom vremenu.

Sustav se sastoji od sljedećih komponenti:

- **Ryu SDN kontroler**  
  Upravljanje OpenFlow switchom i implementacija upravljačke logike

- **Mininet**  
  Emulacija mrežne topologije s tri hosta i jednim switchom

- **Open vSwitch**  
  Djeluje kao OpenFlow 1.3 switch

- **Web dashboard**  
  Prikaz događaja i statistike mrežnog prometa

Komunikacija između kontrolera i switcha odvija se putem **OpenFlow 1.3** protokola, dok se komunikacija između kontrolera i dashboarda ostvaruje putem **REST API** sučelja.

---

## 3.2 Mrežna topologija

Implementirana je jednostavna, ali reprezentativna mrežna topologija koja omogućuje testiranje sigurnosnih mehanizama i različitih prometnih scenarija.

### Topologija se sastoji od:

- **Jednog OpenFlow switcha**
  - `s1` - Open vSwitch (OpenFlow 1.3)

- **Tri hosta**
  - `h1` - IP adresa `10.0.0.1`
  - `h2` - IP adresa `10.0.0.2`
  - `h3` - IP adresa `10.0.0.3`

- **SDN kontrolera**
  - `127.0.0.1:6653`

Svi hostovi povezani su na isti switch, dok je switch konfiguriran da se automatski poveže na SDN kontroler prilikom pokretanja. Ovakva topologija omogućuje jednostavno testiranje **ACL pravila**, **L2 switching funkcionalnosti** te simulaciju **DoS/DDoS napada**.

---

## 3.3 Pokretanje sustava

Pokretanje sustava odvija se u dva osnovna koraka.

### 3.3.1 Pokretanje SDN kontrolera

Prvo se pokreće **Ryu SDN kontroler**. Kontroler:

- sluša OpenFlow konekcije na portu `6653`
- pokreće web dashboard dostupan na portu `8080`
- inicijalizira module za:
  - L2 switching
  - ACL filtriranje
  - DDoS heuristiku

Po uspostavi veze sa switchom, kontroler instalira početna **OpenFlow pravila** potrebna za daljnji rad sustava.

---

### 3.3.2 Pokretanje Mininet topologije

Nakon pokretanja kontrolera, pokreće se **Mininet topologija**:

- Open vSwitch se povezuje na SDN kontroler
- hostovima se dodjeljuju IP adrese
- mreža postaje operativna i spremna za testiranje

Ovakav redoslijed pokretanja osigurava da switch odmah po povezivanju dobije pravila od kontrolera.

---

## 3.4 Implementirane funkcionalnosti

### 3.4.1 Table-miss pravilo

Po spajanju switcha na kontroler, instalira se **table-miss pravilo** s prioritetom `0`. Ovo pravilo osigurava da se svi paketi koji ne odgovaraju postojećim pravilima prosljeđuju kontroleru.

Time se omogućuje:

- centralizirano donošenje odluka
- dinamička instalacija flow pravila
- nadzor nad nepoznatim ili sumnjivim prometom

---

### 3.4.2 L2 Learning Switch

Kontroler implementira funkcionalnost **L2 learning switcha**. Prilikom obrade paketa:

- kontroler uči mapiranje **MAC adrese -> ulazni port**
- ako je odredišna MAC adresa poznata, paket se prosljeđuje na odgovarajući port
- ako odredišna MAC adresa nije poznata, paket se šalje kao **flood**

Nakon što se MAC adresa nauči, kontroler instalira odgovarajuće **flow pravilo** u switch, čime se daljnji promet obrađuje izravno u podatkovnoj ravnini bez dodatnog opterećenja kontrolera.

---

### 3.4.3 ACL - kontrola pristupa na L4 razini

**ACL (Access Control List)** funkcionalnost implementirana je na razini SDN kontrolera. Za svaki TCP ili UDP paket kontroler provjerava:

- izvornu IP adresu
- odredišnu IP adresu
- transportni protokol
- odredišni port

Ako paket odgovara zabranjenom ACL pravilu, u switch se instalira **DROP flow pravilo**, čime se daljnji paketi istog toka automatski odbacuju.

**Primjer ACL pravila:**

- blokiranje **SSH prometa (TCP port 22)** s hosta `h1` prema hostu `h2`

---

### 3.4.4 DDoS heuristika (flag)

U sustavu je implementirana jednostavna heuristika za detekciju potencijalnih **DoS/DDoS napada**. Heuristika prati promet prema odredišnoj IP adresi unutar vremenskog prozora (npr. **5 sekundi**).

Ako broj različitih odredišnih portova prema istoj IP adresi premaši definirani prag, događaj se označava kao **potencijalni DDoS napad (flag)**.

U trenutnoj verziji sustava promet se ne blokira automatski, već se događaj:

- bilježi
- prikazuje na dashboardu

---

### 3.4.5 Dashboard (UI + API)

Dashboard omogućuje praćenje mrežnog stanja i sigurnosnih događaja u stvarnom vremenu. Prikazuju se:

- brojači dozvoljenog i blokiranog prometa
- ACL drop događaji
- DDoS flag događaji
- grafovi prometa po sekundi
- tablica posljednjih događaja

#### Dostupne rute

- **UI:** `/dashboard`
- **API:** `/api/dashboard`
