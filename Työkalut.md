# Verkon vianhaku
Käyttöjärjestelmä tarjoaa verkon toiminnnan selvittämiseen ja vianhakuun on valmiit perustyökalut. Ne
ovat pääosin komentopohjaisia. 

| Ohjelma | Käyttötarkoitus | 
|---|---|
PING (Packet Internet Gropher) | Lähettää yhteyden testauspaketin kohdejärjestelmälle
NSLOOKUP | Lähettää kyselyitä DNS-palvelimillle 
NETSTAT | Selvittää yhteyksien tilan ja kuuntelussa olevat palvelinportit
IPCONFIG (Windows) IFCONFIG (Linux) | Koneen IP-asetukset ja MAC-osoitteet
TRACERT | (reitityksen selvittämiseen oman ja kohdejärjestelmän välillä
ROUTE | Oman koneen reititystaulun tutkiminen ja muokkaus
ARP | IP-MAC-osoiteparien selvittäminen

## PING 
Työkalua käytetään testipakettien lähettämiseen. Kun yhteyttä halutaan testata, ohjelma lähettää
ICMP Echo Request -viestinä testipaketin vastaanottajalle. Vastaanottaja lähettää (jos haluaa) 
paketin takaisin ICMP Echo Reply -viestinä. Komennolla voi selvittää nopeasti toimivatko IP-verkon
peruspalvelut.

`ping www.raseko.fi` selvittää saadaanko DNS-palvelusta tieto koneen IP-osoitteesta. Jos saadaan 
IP-osoite, DNS-palvelin toimii. Tarvittaessa selvitetään, onko IP-osoite oikein käyttämällä 
NSLOOKUP-komentoa.
`ping 10.66.0.2` selvittää muodostuuko yhteys tiettyyn IP-osoitteeseen. Pääsääntönä palomuureissa on
se, että palvelimet vastaavat ICMP Echo -viesteihin ja työasemat eivät.

`ping /?` näyttää komennon syntaksin ja käytettävissä olevat parametrit

## NSLOOKUP
Työkalu on tarkoitettu nimenselvitysongelmien hakemiseen. Komennolla on suora ja interaktiivinen tila. 
`nslookup www.raseko.fi` selvittää oletusnimipalvelimelta, mitä IP-osoitteita kohdejärjestelmä käyttää.
`nslookup` käynnistää interaktiivisen tilan, jossa voi kysyä useamman koneen tietoja tai hakea muita kuin
osoitetietueita DNS-palvelimilta. Interaktiivisesta tilasta poistutaan `exit` -komennolla.

Komennon ohjeen saa näkyviin interaktiivisessa tilassa komennolla `help`. Ohjeen alku näyttää seuraavalta:

```C:\Users\KortelainenPaula>nslookup
Default Server:  DC1.starasoft.intra
Address:  10.66.0.2

> help
Commands:   (identifiers are shown in uppercase, [] means optional)
NAME            - print info about the host/domain NAME using default server
NAME1 NAME2     - as above, but use NAME2 as server
help or ?       - print info on common commands
set OPTION      - set an option
    all                 - print options, current server and host
    [no]debug           - print debugging information
    [no]d2              - print exhaustive debugging information
    [no]defname         - append domain name to each query
    [no]recurse         - ask for recursive answer to query
    [no]search          - use domain search list
    [no]vc              - always use a virtual circuit
    domain=NAME         - set default domain name to NAME
    srchlist=N1[/N2/.../N6] - set domain to N1 and search list to N1,N2, etc.
    root=NAME           - set root server to NAME
    retry=X             - set number of retries to X
    timeout=X           - set initial time-out interval to X seconds
    type=X              - set query type (ex. A,AAAA,A+AAAA,ANY,CNAME,MX,NS,PTR,SOA,SRV)
    querytype=X         - same as type
    class=X             - set query class (ex. IN (Internet), ANY)
    [no]msxfr           - use MS fast zone transfer
    ixfrver=X           - current version to use in IXFR transfer request
server NAME     - set default server to NAME, using current default server
lserver NAME    - set default server to NAME, using initial server
root            - set current default server to the root
ls [opt] DOMAIN [> FILE] - list addresses in DOMAIN (optional: output to FILE)
    -a          -  list canonical names and aliases
    -d          -  list all records
    -t TYPE     -  list records of the given RFC record type (ex. A,CNAME,MX,NS,PTR etc.)
view FILE           - sort an 'ls' output file and view it with pg
exit            - exit the program

>
```
`nslookup www.raseko.fi 8.8.8.8` komennolla kysytään Rasekon web-palvelimen tietoja Googlen DNS-palvelimelta 
`8.8.8.8`.

![DNS drawio](https://github.com/user-attachments/assets/ae3a1fc2-6143-4f29-b674-e11249dcb12b)

Koneen asetuksissa on määritelty käytettävissä olevat DNS-palvelimet. Yleensä ne ovat AD-integroidut oman sisäverkon / DNS-palvelimet. Niiden tehtävänä on vastata oman organisaation koneita koskeviin kyselyihin. Jos kysytään ulkopuolisten (internetissä olevien) koneiden osoitteita, kysely ohjataan oman
operaattorin DNS-palvelimille. Niiden välimuistista tieto löytyy suurella todennäköisyydellä. Jos tietoa ei saada kysytään osoitetta juuritason palvelimilta.