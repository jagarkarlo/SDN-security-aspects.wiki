# (1) Uvod

## Tema rada 
Tema ovog projekta je implementacija sigurnosnih aspekata u **Software-Defined Networking (SDN)** okruženju koristeći:
- **Ryu OpenFlow kontroler (OpenFlow 1.3)**
- **Mininet** za emulaciju mreže
- **Open vSwitch (OVS)** kao OpenFlow switch
- **web dashboard** za monitoring događaja i statistika

## Motivacija
SDN predstavlja moderan pristup mrežama gdje se upravljanje (control plane) odvaja od prosljeđivanja prometa (data plane). Takav pristup omogućuje jednostavniju kontrolu, automatizaciju i sigurnosno upravljanje jer se pravila mogu centralno implementirati na kontroleru.

Sigurnost u SDN-u je posebno zanimljiva zbog:
- centraliziranog mjesta donošenja odluka (kontroler)
- mogućnosti dinamičkog dodavanja pravila (flow entries)
- brze reakcije na sumnjivo ponašanje (npr. ACL, DoS)

## Ciljevi
Ciljevi projekta su:
1. kreirati SDN topologiju u Mininetu
2. implementirati Ryu aplikaciju koja radi kao:
   - L2 learning switch
   - ACL filtriranje (blokiranje specifičnih tokova)
3. implementirati heuristiku za detekciju sumnjive aktivnosti (DDoS flag)
4. omogućiti monitoring kroz dashboard (UI + API)
5. demonstrirati rad testovima i provjerom flow tablice na switchu

