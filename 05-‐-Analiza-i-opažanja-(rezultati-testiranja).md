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
