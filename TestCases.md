# TESTCASE1 (Vaatimuspohjainen)

## Testitapaus ID : T1
Testitapauksen suunnittelija: Seppo Taalasmaa  
Date : 14.09.2015

## Testin kuvaus(Topic): Export CSV-muotoon

Vaatimus/Syy: (VaatimusREQID10202)- Pitää saada ladattua ehjä CSV-tiedosto laudasta.  
Alkutilanne (Pre-state): Lauta johon luotu 5 tickettiä.

## Testiaskeleet (Test Steps)
* Avaa palvelun verkkosivu
* Kirjaudu sisään ja paina enter
* Tee uusi lauta ja luo 5 tickettiä.
* Avaa export ikkuna.
* Suorita export (paina export nappulaa).
* Avaa tiedosto ja tarkista CSV tiedosto.
* Hyväksy / hylkää tulos.

## Huomioitava testin aikana

    Huomioi: CSV generoituu oikein.

## Testin lopputilanne (End-State)

    Tiedosto ladattu onnistuneesti.

## Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS: CSV tiedoston lataus onnistui ja tiedosto on ehjä.  
FAIL: Tiedoston lataus epäonnistui tai ei ollu ehjä.

## Testin tulos

PASS.

# TESTCASE2 (Negaatio)

## Testitapaus ID : T2
Testitapauksen suunnittelija: Seppo Taalasmaa  
Date : 14.09.2015

## Testin kuvaus(Topic): Lauta jossa 0 tickettiä export CSV-muotoon

Vaatimus/Syy: (VaatimusREQID10202)- Pitää saada ladattua ehjä CSV-tiedosto laudasta.  
Alkutilanne (Pre-state): Puhdas juuri luotu lauta.

## Testiaskeleet (Test Steps)
* Avaa palvelun verkkosivu
* Kirjaudu sisään ja paina enter
* Tee uusi lauta.
* Avaa export ikkuna.
* Suorita export (paina export nappulaa).
* Avaa tiedosto ja tarkista CSV tiedosto.
* Hyväksy / hylkää tulos.

## Huomioitava testin aikana

    Huomioi: CSV generoituu oikein.

## Testin lopputilanne (End-State)

    Tiedosto ladattu onnistuneesti.

## Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS: CSV tiedoston lataus onnistui ja tiedosto on ehjä.  
FAIL: Tiedoston lataus epäonnistui tai ei ollu ehjä.

## Testin tulos

PASS.

# TESTCASE3 (Riskipohjainen)

## Testitapaus ID : T3
Testitapauksen suunnittelija: Seppo Taalasmaa  
Date : 14.09.2015

## Testin kuvaus(Topic): Laudan käyttö kun toinen käyttäjä samaan aikaan poistaa laudan.

Vaatimus/Syy: (VaatimusREQID10202)- Guest käyttäjä ei saa pystyä jatkamaan laudan käyttöä.  
Alkutilanne (Pre-state): Laudan omistaja kutsunut Guest käyttäjän omalle laudalleen.

## Testiaskeleet (Test Steps)
* Avaa palvelun verkkosivu
* Kirjaudu sisään ja paina enter
* Tee uusi lauta.
* Kutsu Guest käyttäjä (Anna linkki laudalle toiselle käyttäjälle).
* Guest käyttäjä rupeaa muokkaamaan lautaa ja laudan omistaja poistaa sen.
* Hyväksy / hylkää tulos.

## Huomioitava testin aikana

Huomioi: Mitä tapahtuu kun lauta poistetaan.  
Huomioi: Viive tapahtuneelle.  
Huomioi: Tuleeko virheilmoituksia.

## Testin lopputilanne (End-State)

Guest käyttäjä lensi ulos laudalta n. 2 sekunnin kuluttua laudan poistosta.

## Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS: Guest käyttäjä ei pystynyt jatkamaan laudan käyttöä.  
FAIL: Guest käyttäjä pystyi jatkamaan laudan käyttöä.

## Testin tulos

PASS.