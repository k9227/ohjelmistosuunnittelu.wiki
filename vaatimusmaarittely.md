# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset]()
* [Sidosryhmäkuva]()
* [Asiakaspolku]()
* [Yleinen käyttötapaus]()
* [Yleiset toiminnalliset vaatimukset]()
* [Yleiset ei-toiminnalliset vaatimukset]()
* [Palvelu MockUp]()
* [Tärkeimmät ominaisuudet]()
* [Julkaisun suunnitelma]()
* [Palvelun/ohjelmiston arkkitehtuuri]()
* [Testaus ja laadunvarmistus]()
* [Lähteet]()

## Johdatus



### Palvelukuvaus

Palvelun on tarkoituksena tarjota opinnäytetyön arviointi sähköisenä. Opiskelija pystyy lataamaan työn palveluun, ja samaa palvelua käyttäen kaikki työnarviointiin osallistuvat pystyvät näkemään
arvioimaan, sekä kommentoimaan sitä. Palvelun on myös tarkoituksena selkeyttää arvosteltavia kohtia. 

### Vaatimusmäärittelytyön tilaaja
Karo Saharinen

### Vaatimusmäärittelyn toimittaja
Mikke Passi

## Asiakastarina
Olli Opiskelija opiskelee JAMK:issa. Hän on saanut opinnäytetyönsä valmiiksi, ja päättää ladata sen arviontipalveluun. Olli suuntaa kyseisen sivuston verkko-osoitteeseen, ja kirjautuu sisään saamillaan tunnuksilla.
Olli siirtyy ala-sivulle jossa hän pystyy lähettämään työnsä. Kyseisellä sivustolla on painike jossa lukee "lataa opinnäytetösi palveluun", olli painaa kyseistä painiketta ja etsii työn avautuvan ikkunan avulla.
Hän viellä tarkistaa tiedoston olevan oikea, jonka jälkeen hän lähettää työn paveluun. Tämän jälkeen Olli siirtyy automaattisesti sivulle, joka pyytää häneltä itsearviontia. Tälle sivulle pääsee myös halutessaan jälkikäteen, mutta Olli päättää täyttää sen heti.
Jonkin ajan kuluttua työ on käynyt arvionnin läpi, ja Olli saa tästä sähköpostiinsa ilmoituksen. Olli kirjautuu jälleen palveluun jolloin hän pääsee näkemään työstään saamansa arvion.

## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)
### Sidosryhmät:
- opiskelija
- opettaja
- ohjaaja
- pomo (toimeksiantaja)
- väärinkäyttäjä

### profiilit:
- [profiili 1](https://github.com/k9227/ohjelmistosuunnittelu/wiki/Persoona-1)
- [profiili 2](https://github.com/k9227/ohjelmistosuunnittelu/wiki/Persoona-2)
- [profiili 3](https://github.com/k9227/ohjelmistosuunnittelu/wiki/Persoona-3)
- [profiili 4](https://github.com/k9227/ohjelmistosuunnittelu/wiki/Persoona-4)
- [profiili 5](https://github.com/k9227/ohjelmistosuunnittelu/wiki/Persoona-5)
- [profiili 6](https://github.com/k9227/ohjelmistosuunnittelu/wiki/Persoona-6)

## Sidosryhmäkuva (Stakeholder map)

![](https://i.imgur.com/ccwXsrK.png)

## Asiakaspolku (Customer Journey)

![](http://i.imgur.com/8VHXjWA.png)

## Tarttumapaikkakuvaus (Touchpoint Diagram)
![](http://i.imgur.com/5H2kA5C.png)

## Yleiset käyttötapaukset (General Use Cases)
![](http://i.imgur.com/EMh7MTC.png)  
* [Use case 1](https://github.com/k9227/ohjelmistosuunnittelu/wiki/Use-case-1)  
* [Use case 2](https://github.com/k9227/ohjelmistosuunnittelu/wiki/Use-case-2)  

## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)
| Id | Vaatimuksen kuvaus | kategoria |
|:-:|:-:|:-:|
| TV001 | varma toimivuus  | käytettävyys | 
| TV002 | helppokäyttöisyys | käytettävyys | 
| TV003 | helppo käyttää | käytettävyys | 
| TV004 | monikielinen (suomi,ruotsi ja englanti) | käytettävyys |
| TV005 | otettava huomioon rajoittuneet käyttäjät (esim. näkövamma) | käytettävyys |
| TV006 | mahd. mobiilikäyttöliittymä | käytettävyys |
| TV007 | helppo käyttää | käytettävyys |

## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)
| Id | Vaatimuksen kuvaus | kategoria |
|:-:|:-:|:-:|
| ET001 | toimittava kaikilla yleisimmillä selaimilla | ei-toiminnallinen | 
| ET002 | toimittava mobiililaitteilla  | ei-toiminnallinen | 
| ET003 | arvioinnin tila oltava nähtävissä  | ei-toiminnallinen | 


### Suorituskyky? (Performance)
| Id | Vaatimuksen kuvaus | kategoria |
|:-:|:-:|:-:|
| SK001 | sivuston kestettävä kävijämassa | suorituskyky | 
| SK002 | sivuston tulee olla responsiivinen (maks. n. 2 sek sivulataukset) | suorituskyky | 


### Luotettavuus?
| Id | Vaatimuksen kuvaus | kategoria |
|:-:|:-:|:-:|
| LV001 | tietojen varmuuskopiointi | luotettavuus | 
| LV002 | aina toiminnassa | luotettavuus | 
| LV003 | lähettetyjen tiedostojen tallentaminen täytyy olla luotettava | luotettavuus | 


### Tietoturva?
| Id | Vaatimuksen kuvaus | kategoria |
|:-:|:-:|:-:|
| TT001 | autentikointi | tietoturva | 
| TT002 | sivuston suojaus | tietoturva | 
| TT003 | tietojen kryptaus | tietoturva | 



## Palvelu MockUp-prototyyppi
[Linkki palvelun prototyyppiin](https://www.fluidui.com/editor/live/livePreview/cF83cUVOR3hQS1hiMUZ0U3kwbzB0ckc3YlhEazZTbHJXNA==)



## Tärkeimmät tunnistetut ominaisuudet (Features)
| Ominaisuus | Prioriteetti |
|:-:|:-:|
| [kirjautuminen](https://github.com/k9227/ohjelmistosuunnittelu/wiki/Ominaisuus-1) | tarkkailu | erittäin korkea |
| [Arvostelun tilan tarkkailu](https://github.com/k9227/ohjelmistosuunnittelu/wiki/Ominaisuus-2) | matala |
| [salasana unohtui](https://github.com/k9227/ohjelmistosuunnittelu/wiki/Ominaisuus-3) | korkea |


## Julkaisun suunnitelma

| Aika + Ominaisuuus | Vastuu | Prioriteetti |
|:-:|:-:|:-:|
| 1.1.2017 [Ominaisuus 1](https://github.com/k9227/ohjelmistosuunnittelu/wiki/Ominaisuus-1) | Pentti | erittäin korkea |
| 15.4.2017 [Ominaisuus 3](https://github.com/k9227/ohjelmistosuunnittelu/wiki/Ominaisuus-3) | Pentti | korkea |
| 30.4.2017 [Ominaisuus 2](https://github.com/k9227/ohjelmistosuunnittelu/wiki/Ominaisuus-2) | Pentti | matala |





