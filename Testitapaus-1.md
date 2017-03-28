### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Anzhelika Kettunen
  * Testitapauksen hyväksyjä: Pekka Jokinen
  * Luontipvm : 26.03.2017

### Päivityshistoria

* versio 0.1 - 26.03.2017 - Anzhelika - testitapaus luotu

### Testitapauksen kuvaus

Testata, että ei valtutettu henkilö ei voi saada tiedot tietokannasta. 

### Lähde testille

* käyttäjä ei voi päästä järjestelmään, jos hän ei syöttänyt oikea login+salasanaa

### Alkutilanne (Pre-state): 

* Sivu avattu web-seilaimella

### Testiaskeleet (Test Steps)


Askel ja odotettu tulos

| # | Askel | Odotettu tulos |
| :-:  | :-:|:-:|
| 1 | oikea login ja väärä salasana|Kirjautuminen ei onnistu|
| 2 | väärä login ja oikea salasana|Kirjautuminen ei onnistu|
|3|väärä login ja väärä salasana|Kirjautuminen ei onnistu|
|4|oikea login ja tyhjä salasana|Kirjautuminen ei onnistu|
|5|väärä login ja tyhjä salasana|Kirjautuminen ei onnistu|
|6|tyhjä login ja oikea salasana|Kirjautuminen ei onnistu|
|7|tyhjä login ja väärä salasana|Kirjautuminen ei onnistu|
|8|tyhjä login ja tyhjä salasana|Kirjautuminen ei onnistu|
|9|oikea login ja oikea salasana|Kirjautuminen onnistuu|

 
### Huomioitava testin aikana

* Käytä login ja salasana eri tililtä

### Testin lopputilanne (End-State)

* Kaikki vaihtoehdot ovat testattu

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: 
