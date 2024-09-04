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
