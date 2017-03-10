# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](#sidosryhm%C3%A4t-stakeholders-ja-profiilikuvaukset-profile-descriptions)
* [Sidosryhmäkuva](#sidosryhm%C3%A4kuva-stakeholder-map)
* [Asiakaspolku](#asiakaspolku-customer-journey)
* [Yleinen käyttötapaus](#yleiset-k%C3%A4ytt%C3%B6tapaukset-general-use-cases)
* [Yleiset toiminnalliset vaatimukset]()
* [Yleiset ei-toiminnalliset vaatimukset]()
* [Palvelu MockUp](#palvelu-mockup-prototyyppi)
* [Tärkeimmät ominaisuudet]()
* [Julkaisun suunnitelma]()
* [Palvelun/ohjelmiston arkkitehtuuri]()
* [Testaus ja laadunvarmistus]()
* [Lähteet]()

## Johdatus

Ohjelmiston vaatimusmäärittely on dokumentti, jossa kuvataan ohjelmistoprojektin tavoitteita ja vaatimuksia. Siinä määritellään miten lopullisen ohjelmiston tulisi toimia ja millä keinoilla nämä toiminnallisuudet saavutetaan. Toiminnallisuuksia kuvataan usein käyttötapausten avulla. Käyttötapaukset kuvaavat käyttäjän ja ohjelmiston välistä vuorovaikutusta. Vaatimusmäärittely jaotellaan pääpiirteissään kahteen osaan eli toiminnallisiin ja ei-toiminnallisiin vaatimuksiin. Ei-toiminnallisia vaatimuksia ovat laadulliset vaatimukset ja resurssivaatimukset. Eri osat voivat olla myös omia erillisiä dokumenttejaan. Vaatimusmäärittely tehdään yhdessä asiakkaan kanssa. (Wikipedia. 2015. Ohjelmiston vaatimusmäärittely.) 

### Palvelukuvaus

Ohjelmiston ”Thesis electronic system” suunnittelu. Ohjelmiston avulla käsitellään oppinäytetyön valmistaminen sähköisesti. 

### Vaatimusmäärittelytyön tilaaja

JAMK - Jyväskylän Ammattikorkeakoulu

### Vaatimusmäärittelyn toimittaja

Rintamäki Marko Tapani

## Asiakastarina

Jyväskylän Ammattikorkeakoulussa ei ole elektronista järjestelmää, jolla avulla olisi helppo käsitellä oppinäytetyön valmistamisprosesseja. Asiakas haluaisi automatisoida prosessit ja tehdä valmistamisprosessi selkeämpi ja helpompi. 

## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)


# Persoona 1 - "ei paras" opiskelja

![](https://i.imgur.com/D2vOo7o.png) 
* Pekka Hölmöläinen 

Opiskelu menee vaikeasti, keskiarvosana on 2, mutta Pakalla on korkea itsearviointi. Pekan mielestä hän osaa paljon enemmän, kuin opettajat huomaavat. Ei pysty laittaa itselle matalat arvosanat.


# Persoona 2 - erittäin ahkera opiskelja
![](https://imgur.com/V62AExm.png) 
* Markus Viisas

Ahkera opiskelija, opiskemu menee hienosti, keskiarvosana on 4,9. Markus on vaatimainen itselle ihminen. Markuksen mielestä hän ei ansaita maksimaalista arvosanaa, aina tuntuu, että työ ei ollut tehty riittävästi hyvin, hänen mielestä sen pitäisi olla vielä parempi, sen takia ei pysty antaa itselle korkeat arvosanat.

# Persoona 3 - Opiskeljan kaveri
![](https://i.imgur.com/RBiajCW.png)
* Linda Kiireinen

Lindalla on aina kiire, ei hirveästi kiinnostunut tutustua materiaaliin, jota pitää arvioda, sen takia hän heittaa arvosanat perusteettomasti. Että arvosanat näyttäisi todellisimmalta, hän ei laita liian korkeat arvosanat.


# Persoona 4 - Opiskeljan kaveri
![](https://i.imgur.com/sgu92Zr.png)
* Taina Niskanen

Taina toivoo, että se kysely auttaa kaveria saada parempi arvosana, sen takia hän huolisesti tutustunut materialeihin, mutta silti yrittää laittaa mahdollisimman korkeat arvosanat.


# Persoona 5 - Opettaja
![](https://i.imgur.com/1krn9BB.png)
* Ville Tarkka

Opettaja, joka aina tarkkaa arvioi opiskelijan työtä. Hänen mielestä työ oli tehty ei riittävästi hyvin, 
anna pieni arvosanaa, pienempi kuin opiskelijan oma arvosana.


# Persoona 6 - Opettaja
![](https://i.imgur.com/ETs1r0C.png)
* Sofia Pehmonen

Opettaja, vaatimaton ihminen. Anna korkeammat arvosanat, kuin muut opettajat. 


## Sidosryhmäkuva (Stakeholder map)

![](https://i.imgur.com/1Q77gpt.png)

## Asiakaspolku (Customer Journey)


![](https://i.imgur.com/GA6EBdy.png)

## Touchpoint kuva

![](https://github.com/Anzku/repo/blob/master/touchpoint.PNG?raw=true)


## Tuotteen yleisiä vaatimuksia ja rajoituksia (General Requirements and restrictions)

Id	Vaatimuksen kuvaus	kategoria	Vastuullinen
VAAT001	Järjestelmä, jolle saa kirjautua web-selaimella	Design	Frontend-kehittaja
VAAT002	Järjestelmään sää kirjautua käyttämällä  JAMKin tunnuksen	Kirjautuminen	Turvallisuusosasto
VAAT003	Järjestelmän käyttäjät: opiskelija, koulutusvastaava, ohjaava opettaja, vierainen arvioija, kielitarkastus henkilöt, arvosteluasteikon henkilöt	Kirjautuminen	Turvallisuusosasto
VAAT004	Järjestelmässä opiskelija voi tehdä opinnäytetyön aiheen valinta	Tiedon siirto	Beckend-kehittaja
VAAT005	Koulutusvastaava voi hyväksyä tai hylätä opinnäytetyön aiheen, lähettää kommentteja opiskelijalle	Tiedon siirto	Beckend-kehittaja
VAAT006	Tietojen vaihtomahdollisuudet opiskelijan ja ohjaavan opettajan välillä	Tiedon siirto	Beckend-kehittaja
VAAT007	Itsearviointi mahdollisuus	Design / Tiedon siirto	Frontend/Beckend-kehittaja
VAAT008	Vieraiden arviointi mahdollisuus	Design / Tiedon siirto	Frontend/Beckend-kehittaja
VAAT009	Kielitarkastus	Tiedon siirto	Beckend-kehittaja
VAAT010	Loppulinen arvostelu tekevät arvosteluasteikon henkilöt	Tiedon siirto	Beckend-kehittaja
VAAT011	Opiskelja saa ilmoitus, kun opinnäytetyö on arvostettu	Tiedon siirto	Beckend-kehittaja

|Id|Vaatimuksen kuvaus|kategoria|Vastuullinen|
|:-:|:-:|:-:|:-:|

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| GENREQ001 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| GENREQ002 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| GENREQ003 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| GENREQ004 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| GENREQ005 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 



## Yleiset käyttötapaukset (General Use Cases)

### Vaihtoehto 1

![](https://github.com/Anzku/repo/blob/master/usecase1.png?raw=true)

### Vaihtoehto 2

![](https://github.com/Anzku/repo/blob/master/usecase2.PNG?raw=true)



## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)

..............

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ002 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ003 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ004 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ005 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)

.........

### Suorituskyky? (Performance)

.........

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 

### Luotettavuus?

....

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 


### Tietoturva?

.....

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 

### Käytettävyys

.....

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 


## Palvelu MockUp-prototyyppi


...........

![](https://openclipart.org/image/800px/svg_to_png/236916/1452485143.png&disposition=attachment)
![](https://github.com/Anzku/repo/blob/master/Prototyypi.PNG?raw=true)
[Fluid UI prototyyppi](https://www.fluidui.com/editor/live/livePreview/cF9kSnpwZkFGMmFJNXlPUVRYRkFBbnRPc1B2MUVjb2FseA==)

## Tärkeimmät tunnistetut ominaisuudet (Features)

.........

| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 5](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 6](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 7](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |



## Julkaisun suunnitelma

| Aika + Ominaisuuus | Kuvaus | Vastuu | Prioriteetti |
|:-:|:-:|:-:|:-:|
| 1.1.201x [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 1.4.201x [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 15.4.201x [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 5.5.201x [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |


# Palvelun/ohjelmiston arkkitehtuuri 

### Yleinen sijoittelunäkymä (Deployment diagram )

![](...)


# Arkkitehtuuriin/teknologiaan liityvät vaatimukset

### Ylläpito (Maintenance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Yllläpito | Kuka vastaa | 
| REQ00x | Vaatimus? | Tekninen | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 

### Yleinen tietokantakuvaus (Database ER-diagram)

ER-kaavio

![](https://)


# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 



# Tunnistetut riskit ja testikohteet

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve



### Dokumentit, standardit ja lähteet

......


*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 

