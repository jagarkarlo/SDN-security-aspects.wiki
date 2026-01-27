# 5. Zaključak

Ovaj projekt uspješno demonstrira praktičnu primjenu **Software-Defined Networking (SDN)** paradigme na primjeru implementacije osnovnih sigurnosnih politika u mrežnom okruženju. Korištenjem SDN pristupa prikazana je jasna razlika u odnosu na tradicionalne mreže, posebno u pogledu centraliziranog upravljanja, fleksibilnosti i vidljivosti mrežnog prometa.

Implementirani sustav temelji se na kombinaciji **Ryu SDN kontrolera**, **Mininet emulacijskog okruženja** i **Open vSwitcha** s podrškom za **OpenFlow 1.3**, čime je ostvareno potpuno funkcionalno SDN okruženje pogodno za testiranje i analizu.

---

## Ključni rezultati projekta

Rezultati projekta potvrđuju da su postavljeni ciljevi uspješno ostvareni:

- **Mininet topologija i Ryu kontroler** uspješno su povezani putem OpenFlow 1.3 protokola
- implementiran je **L2 learning switch mehanizam**, koji omogućuje ispravno prosljeđivanje prometa
- razvijen je **ACL mehanizam** za blokiranje odabranog prometa na L4 razini
- implementirana je **heuristika za DDoS detekciju (flagging)**, koja omogućuje prepoznavanje sumnjivih obrazaca prometa
- razvijen je **web dashboard** koji prikazuje brojače, grafove i sigurnosne događaje u realnom vremenu

Ovi rezultati potvrđuju ispravnost arhitekture i funkcionalnost svih ključnih komponenti sustava.

---

## Značaj SDN pristupa

Zaključno, SDN se pokazuje kao iznimno fleksibilan i učinkovit pristup za sigurnost i upravljanje mrežama. Centralizirana kontrola omogućuje:

- brže i jednostavnije uvođenje sigurnosnih politika
- dinamičku instalaciju pravila na mrežnim uređajima
- bolju vidljivost i nadzor mrežnog prometa
- lakšu integraciju sigurnosne logike i monitoringa

Projekt jasno pokazuje kako se sigurnosne odluke mogu donositi na razini kontrolera, dok se njihova provedba učinkovito delegira mrežnim uređajima u podatkovnoj ravnini.

---

## Završna napomena

Iako je sustav razvijen kao edukativni i prototipni primjer, njegova arhitektura predstavlja čvrstu osnovu za daljnja proširenja i nadogradnje. Uvođenjem naprednijih sigurnosnih mehanizama, skalabilnijih topologija i automatizirane mitigacije napada, ovakav SDN sustav mogao bi se primijeniti i u složenijim, produkcijskim okruženjima.

Projekt u konačnici potvrđuje da SDN paradigma donosi značajne prednosti u modernim mrežama te predstavlja snažan temelj za daljnji razvoj sigurnosno orijentiranih mrežnih rješenja.
