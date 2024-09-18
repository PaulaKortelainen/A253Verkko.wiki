# Kapselointi
Tietoliikenteessä käytetään samanaikaisesti useita eri tiedonsiirtoon liittyviä sääntöjä ja
menetelmiä, joita kutsutaan **protokolliksi**. MAC-osoitteet kuuluvat **Ethernet**-protokollaan,
osoitteet IP-protokollaan. Usein puhutaan protokollapinoista (protocol stack). Internet-liikenne
perustuu TCP/IP-protokollapinoon. Pinossa on useita eri protokollia, jotka hoitavat vain niille
kuuluvia tehtäviä ottamatta kantaa muiden protokollien tietoihin. Toinen tapa kuvata protokollien
toimintaa on kuvata niitä sisäkkäisinä kapseleinta (encapsule). 

![TCPIPPino](https://github.com/user-attachments/assets/3b4ebf57-b48b-47f6-bd0a-bfdd7d67bac2)

Edellisessä kuvassa näkyy TCP/IP-protokollapinon rakenne. Ylin kerron on ns. sovelluskerros, jossa
toimivat palvelinohjelmistojen protokollat, kuten web:n **http** (HyperText Transfer Protocol) ja 
**https** (Secure HyperText Transfer Protocol). Tukihenkilö ei joudu ottamaan kantaa näiden 
protokollien toimintaan muuten kuin palomuurisääntöjen yhteydessä.

Kuljetuskerroksella toimii kaksi protokollaa: **TCP (Transmission Control Protocol)** ja **UDP (User Datagram Protocol)**. Niiden tehtävänä
on pilkkoa asiakkaan ja palvelimen välinen datavirta järkevän kokoisiin tiedonsiirtoyksiköihin (protocol data unit) eli ns. paketteihin (packet). 
Kuljetuskerroksen tiedoista tärkein on porttinumero (port number), joka kertoo pakettia lähettävän ja vastaanottavan ohjelman.

TCP on tarkoitettu suurempien ja luotettavuutta vaativien datasiirto-operaatioiden suorittamiseen
UDP taas on suunniteltu lyhyiden viestien lähettämiseen. 

Internet-kerros huolehtii reitityksestä IP-osoitteiden verkko-osan perusteella. **ICMP (Internet Control Message Protocol)** mahdollistaa verkon aktiivilaitteiden ja tarvittaessa tietokoneiden
asetusten muuttamisen tai muutoksista ilmoittamisen. **PING-sovellus (Package Internet Gropher)** 
käyttää ICMP-protokollaa. **IGMP (Internet Group Management Protocol)** mahdollistaa 
ryhmäosoitteiden ylläpidon (D-luokan osoitteet). **GRE (Generic Routing Encapsulation)** mahdollistaa
erilaisten VPN-ratkaisujen (Virtual Private Network) toiminnan.

Kuljetuskerroksen porttinumero ja IP-osoite muodostavat yhdessä ns. **soketin (socket)**, joka yksilöi asiakkaan ja
palvelimen välisen yhteyden.

Liityntäkerrosten Ethernet-protokolla tarjoaa fyysiset MAC-osoitteet lähiverkkokäyttöön ja sen
avulla varmistetaan, että vastaanotetut datapaketit ovat ehjiä. 

![Kapselointi 2-Page-2 drawio](https://github.com/user-attachments/assets/5c3812b0-28ff-4391-930b-e255a43b640a)

Kuvassa näkyy kapseloinnin periaate. Ethernet kehys kuljettaa sisällään IP-pakettia, jonka sisällä on TCP-paketti,
jonka sisällä taas sovelluksen protokolla, esim. http tai https. Jokainen kerros lisää dataan omat **otsakkeensa (header)** 
TCP porttinumeron, IP-osoitteen ja verkkokortti MAC-osoitteen. Terminä kapselointi tarkoittaa sitä, että
verkkokortti tutkii vain MAC-osoitteita, eikä ota kantaa IP-osoitteeseen tai porttinumeroihin. Tietokoneen tai aktiivilaitteen reititys
tutkii vain IP-osoitteita jne.

## Porttinumerot ja socketit
Soketti (socket) tarkoittaa sananmukaisesti pistotulppaa. Töpselissä on kaksi nastaa. Samoin tietoliikenneyhteys
muodostuu kahden tiedon IP-osoitteen ja porttinumeron perusteella. Palvelinsovelluksilla on aina tietty kiinteä
porttinumero. Esim. web-sovellusten http:n porttinumero on 80, SQL Serverin 1433. Asiakasohjelma, kuten selain käyttää
dynaamisia porttinumeroita, eli jotain vapaata numeroa, joka ei ole käytössä. Kun selain muodostaa yhteyden web-palvelimeen sen IP-osoitteen ja TCP-porttinumeron `80` perusteella. Samalla se ilmoittaa oman IP-osoitteensa IP-datagramissa ja sen portin numeron, johon ladatun sivun
TCP-segmentin lähettäjän porttinumeron avulla.

Porttinumeroita voi tarkastella komennolla `netstat`, se kertoo, mitä soketteja on käytössä. Palvelimen portit eli ns. 
kuuntelevat portit voi selvittää komennolla `netstat -a`

```shell

  TCP    0.0.0.0:49665          A253-06:0              LISTENING

  TCP    0.0.0.0:49668          A253-06:0              LISTENING

  TCP    0.0.0.0:49669          A253-06:0              LISTENING

  TCP    0.0.0.0:49670          A253-06:0              LISTENING

  TCP    0.0.0.0:49684          A253-06:0              LISTENING

  TCP    0.0.0.0:49685          A253-06:0              LISTENING

  TCP    0.0.0.0:49736          A253-06:0              LISTENING

  TCP    0.0.0.0:49757          A253-06:0              LISTENING

  TCP    127.0.0.1:49732        A253-06:49733          ESTABLISHED

  TCP    127.0.0.1:49733        A253-06:49732          ESTABLISHED

  TCP    127.0.0.1:63990        A253-06:0              LISTENING

  TCP    172.27.32.1:139        A253-06:0              LISTENING

  TCP    192.168.253.106:139    A253-06:0              LISTENING

  TCP    192.168.253.106:7680   A251-00:51741          TIME_WAIT

  TCP    192.168.253.106:7680   A251-10:63835          TIME_WAIT

```
 
- Jos tilanne on `ESTABLISHED` koneesta on aktiivinen yhteys toiseen koneeseen.

- Jos tilanne on `TIME_WAIT` niin se kertoo, että yhteyttä ollaan lopettamassa, mutta ootetaan vielä mahdollisia puuttuvia paketteja.

- Jos tilanne on `CLOSE_WAIT` niin yhteyden aloittaja on ilmoittanut katkaisevansa yhteyden, mutta odottaa toisen pään ilmoittavan myös yhteyden katkaisemisesta.

- Jos tilanne on `LISTENING` niin se kertoo, että koneessa on palvelinsovellus, joka käyttää porttia ja ottaa vastaan yhteyksiä ulkopuolelta.


 
![Socketit drawio](https://github.com/user-attachments/assets/790a241a-87b2-4426-8fdf-a1e7d6510a70)

Työaseman täytyy tietää palvelimen IP-osoite ja palvelinohjelman käyttämä kuljetusprotokolla (TCP tai UDP) ja
porttinumero. Ensimmäisen viestin yhteydessä palvelin saa tietää, mihin porttiin ja IP-osoitteeseen työasemalle 
vastataan (return socket). Työaseman porttinumerot ovat **dynaamisia**, joka tarkoittaa sitä, että portiksi valitaan
jokin yli 1024 oleva portti, joka ei ole muussa käytössä sillä hetkellä. Käytännössä numerot ovat Windows-koneissa yli
10 000. Soketit esitetään usein muodossa _IP-osoite_`:` porttinumero

# Osoitteenkääntöpalvelu
Edellisessä kuvassa työasemat käyttävät intranet-osoitteita, joista ei voi todellisuudessa käydä suoraan internet-
liikennettä. Työaseman IP-osoite pitää vaihtaa julkiseksi IP-osoitteeksi ennen reititystä internettiin. IPv4-
toteutuksissa tämä tehdään yleensä reitittimeen asennetun NAT-palvelimen (Network Address Translation) avulla. 
Alkuperäinen NAT toimii siten, että organisaatiolla on esim. 100 kpl julkisia IP-osoitteita, jotka annetaan koneille
silloin, kun ne liikennöivät internettiin. Nykyisin kuitenkin käytetään NAPT (Network Access and Port Translation), 
jossa kaikki sisäverkon koneet käyttävät internet liikenteessä reitittimen julkista IP-osoitetta ja
muutettua porttinumeroa. Tästä saatetaan käyttää myös lyhennettä PAT (Port Address Translation). Arkikielessä terminä
on yleensä pelkkä NAT.

![Socketit-Page-2 drawio](https://github.com/user-attachments/assets/f0ffdeb4-0d55-40a5-8f00-6a71b3e9dd94)


Kuvassa NAPT-palvelu luo uudet soketit paluupaketteja varten. Niissä vastaanottajana on Reititin-NAPT palvelimen
julkinen IP-osoite ja jokainen yhteys saa uuden porttinumeron, esim 10 000 eteenpäin. Yhteyksien ylläpito perustuu 
yksinkertaiseen taulukkoon:

| Alkuperäinen Lähettäjä | Alkuperäinen Vastaanottaja | Muutettu Lähettäjä (dynaaminen) | Muutettu Vastaanottaja |
|---|---|---|---|
192.168.253.100 : 32101 | 135.181.140.230 : 447 | 83.138.183.2 : 10001 | 135.181.140.230 : 447
192.168.153.150 : 12550 | 135.181.140.230 : 447 | 83.138.183.2 : 10002 | 135.181.140.230 : 447

Taulukossa ei todellisuudessa muuteta vastaanottajan sokettia. Protokolla mahdollistaa kuitenkin myös sen muuttamisen, jolloin lähettäjän IP-osoite
ja portit voidaan piilottaa käyttäjiltä. Tätä ominaisuutta ei juurikaan nykyaikana enää käytetä. Tämä on esimerkki ns. dynaamisen osoitteen
käännöstä, jolla mahdollistetaan asiakkaiden (työasemien) käyttäminen yksityisistä (intranet) osoitteista. Tarvittaessa voidaan myös tehdä ns. staattinen
osoitteenkääntö, jossa palvelin on sisäverkossa ja käyttää intranet-osoitetta. Staattisesta osoitteenkäännöstä käytetään myös termiä port
forwarding.

| Alkuperäinen Lähettäjä | Alkuperäinen Vastaanottaja | Muutettu Lähettäjä | Muutettu Vastaanottaja (staattinen) |
|---|---|---|---|
0.0.0.0 : 0 | 83.138.183.2 : 80 | 0.0.0.0 : 0 | 192.168.253.10 : 8080
0.0.0.0 : 0 | 83.138.183.2 : 447 | 0.0.0.0 : 0 | 192.168.253.10 : 447

Edellisessä esimerkissä sisäverkon koneeseen `192.168.253.10` on asennettu web-palvelin, joka käyttää http-porttia TCP-porttia `8080` ja https-
porttina vakioporttia `447`. Merkintä `0.0.0.0` tarkoittaa mitä tahansa IP-osoitetta. Samoin portti `0` tarkoittaa mitä tahansa porttia. Merkintä `255.255.255.255` taas tarkoittaa kaikkia IP-osoitteita. Lisäksi on hyvä muistaa, että A-luokan osoitesarja `127.0.0.0/8` on tarkoitettu 
tietokoneen sisäiseen käyttöön, vaikka siitä käytetään vain **loopback**-osoitetta `127.0.0.1`. 

> :warning: Sovellukset, jotka eivät käytä porttinumeroita eivät välttämättä toimi NAPT-järjestelmissä oikein. Esim. **PING** (Packet Internet Groper) käyttää ICMP-protokollaa, jossa ei ole kuljetuskerroksen protokollaa lainkaan. Ainoastaan IP-osoitetta voidaan käyttää, jos NAPT-palvelimessa on vain 
yksi julkinen IP-osoite, vain ensimmäinen pingaaja saa vastaukset (ICMP Echo Reply).

