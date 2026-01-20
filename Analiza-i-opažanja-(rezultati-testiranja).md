# (4b) Analiza i opažanja (rezultati testiranja)

Ova sekcija prikazuje analizu dobivenih rezultata testiranja implementiranog SDN sustava.

## 1) Povezivost i osnovno prosljeđivanje
Test `pingall` potvrđuje da topologija radi i da se hostovi mogu međusobno dosegnuti.
To pokazuje da L2 learning switch logika radi ispravno (MAC → port učenje i forwarding).

## 2) ACL blokiranje
Prilikom slanja prometa koji je zabranjen (npr. TCP/22 h1→h2):
- kontroler instalira DROP flow pravilo (priority 150)
- promet se ne prosljeđuje prema odredištu
- događaj se bilježi u dashboardu kao ACL drop

Ovaj rezultat potvrđuje da ACL mehanizam radi i da se sigurnosne politike mogu centralizirano provoditi na SDN kontroleru.

## 3) DDoS heuristika (flag)
Kod slanja većeg broja paketa na velik broj portova prema istom cilju:
- kontroler označava aktivnost kao “DDoS flagged”
- događaj i brojač su vidljivi u dashboardu

Napomena: u ovoj implementaciji radi se o *flagging* pristupu, bez automatske blokade.

## 4) Monitoring (dashboard)
Dashboard omogućuje jasan pregled:
- ukupnih brojača (ACL drops, allowed, DDoS flags, events)
- promjena kroz vrijeme (graf “per second”)
- zadnjih događaja i detalja (src/dst/port)

Ovo olakšava demonstraciju i analizu sustava te predstavlja osnovu za buduća poboljšanja (npr. automatska mitigacija).

## Zaključak analize
Rezultati pokazuju da implementirani sustav uspješno provodi osnovne sigurnosne funkcije (ACL) i omogućuje prepoznavanje sumnjivih obrazaca prometa (DDoS flag), uz nadzor putem web dashboarda.
