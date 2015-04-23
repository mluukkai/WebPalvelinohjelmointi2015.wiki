Kurssiin liittyy 1-2 opintopisteen laajuinen itsenäisesti (myös pareittain tehtävä työ on mahdollinen) tehtävä harjoitustyö, jonka voi suorittaa 4 periodin aikana (deadline su 10.5. klo 23.59).

Harjoitustyöhön ei sisälly ollenkaan kontaktiopetusta. Periodin lopussa järjestetään demotilaisuus, jossa osallistujat esittelevät tuotoksiaan.

Wadror-kurssin irc-kanava #wadror toimii myös harjoitustyön kanavana.

### demot

Demot pidetään tiistaina 28.4. 10-12 tilassa BK107.

### ilmoittautuminen

Rekisteröi projektisi osoitteeseen http://wadrorstats2015.herokuapp.com/projects/new viimeistään su 15.3.

Github-repositoriosi README.md-tiedostossa tulee olla linkki projektin heroku-instanssiin (sekä Travisiin, CodeClimateen etc... jos ne ovat käytössä) sekä dokumentaatioon (ks. ensimmäisen pallolistan alin bulletti)

### 1 op:n laajuisen suorituksen vaatimukset 

Vapaavalintainen Rails-sovellus, joka oletusarvoisesti sisältää

* sisältää vähintään 4 tietokantataulua
* mielellään sekä oneToMany- että manyToMany-yhteyksiä
* sisältää käyttäjän kirjautumisen tai session käytön jollain muulla mielekkäällä tavalla 
* jonkun verran testejä
* koodi githubissa
* deployattuna herokuun tai vastaavaan
* sovelluksen käyttötarkoitus, lyhyt käyttöohje, datamalli (esim. [yuml.me](http://yuml.me):llä) sekä testausperiaate (mitä testattu rspecillä, mitä jätetty testauksen ulkopuolelle) kuvattuna githubin wikissä

**Projektin github-wikistä tulee löytyä myös päivittäisellä tasollä täytetty työaikakirjanpito**

Edellisillä vaatimuksilla arvosana on "hyväksytty".

Arvosanan 5 voi saada jos
* simplecov-gemin raportoima testien rivikattavuus on yli 90% 
* continuous integration ja deployment Travisin avulla

Neuvoteltaessa vaatimuksista voidaan myös joustaa jos ne eivät ole sovelluksen kannalta mielekkäitä.

### 2 op:n laajuisen suorituksen vaatimukset 

Edellisen laajennus vapaavalintaisella tavalla, esim:

* lisää featureita
* ulkoasun hiominen
* selainpuolella toteutettua toiminnallisuutta
* integrointi ulkoisiin palveluihin
* gemien käyttö

Laajennus sovitaan tapauskohtaisesti. Oikeastaan mikä tahansa mielekäs tapa laajentaa sovelusta käy. Tarkoitus ei ole tehdä mitään eeppistä, laajennuksen yhdestä kahteen opintopisteeseen on tarkoitus olla ajallisesti noin 15-20 tunnin työ.

