Erillistä kokeen palautustilaisuutta ei järjestetä. Oman kokeen arvostelusta voi kysyä suoraan kunkin tehtävän korjaajalta joko emailitse tai irkissä:

* tehtävät 1 ja 2 mluukkai, mluukkai@cs.helsinki.fi
* tehtävä 3 Loezi, leo.leppanen@cs.helsinki.fi
* tehtävä 4 kaltsoon1, kalle.ilves@helsinki.fi

## tehtävä 1

MVC: periaate, jonka mukaan sovellus jaetaan erillisiin komponetteihin siten että sovelluslogiika on eristetty muista riippumattomiksi Modeleiksi. Sovelluksen toimintojen koordinoinnista (käyttäjän syötteisiin reagointi) huolehtii Kontrolleri ja HTML- (ja ideaaliilanteessa myös muuntyyppiset) näkymät generoidaan erillisten Viewien avulla.

Sovelluksen toiminta osoitteeseen http://localhost:3000/countries/1 HTTP GET -pyynön yhteydessä: 

1. routes.rb:n määrittelyn <code>get '/countries/:id', to:'countries#show'</code> takia pyynnön hoitaa <code>CountriesController</code>-luokan metodi <code>show</code>. 
2. routes.rb:n määrittelyn ansiosta urlin resurssin yksilöivä osa asetetaan <code>params</code>-hashin avaimen <code>:id</code> arvoksi
3. kontrolleri hakee tietokannasta tunnistetta vastaavan resurssin
4. tietokantahaku tapahtuu resurssia vastaavan model-luokan <code>Country</code> luokkametodin <code>find</code> avulla
5. haettua resurssia käsitellään <code>Country</code>-luokan instanssina
6. kontrolleri asettaa haetun resurssin instanssimuuttujaan <code>@country</code>
7. kontrollerin lopussa suoritetaan oletusarvoisen näkymätemplaten <code>views/countries/show.html.erb</code> renderöinti
8. template 'näkee' kontrollerin asettaman instanssimuuttujan <code>@country</code> kautta sivua vastaavan joukkueen
9. joukkuetta vastaava model-luokka on määritelty sisältämään joukon <code>City</code>-luokan olioita (has many...), joihin joukkue pääsee käsiksi metodin <code>cities</code> avulla
10. näkymätemplate renderöi joukkueen sivulle (maan nimen lisäksi) each-iteraattorin avulla läpikäydenmaahan liittyvät kaupungit
11. näkymätemplaten renderöinnin seurauksena syntyy HTML-sivu, joka palautetaan selaimelle yhdessä HTTP-statuskoodin (200) kanssa

Täydet pisteet jos suunilleen jokainen vaihe oli mainittu tai kävi vastauksesta ilmi. Noin -0.5p jokaisen oleellisen vaiheen maininnan puutteesta.

## tehtävä 2

1. selain tekee HTTP POST -pyynnön osoitteeseen _/countries_. Pyynnön mukana välittyy tieto luodun joukkueen nimestä
2. routes.rb:n määrittelyn <code>post '/countries_', to:'countries_#create'</code> perusteella kutsutaan <code>CountriesController</code>:in metodia <code>create</code>
3. kontrolleri pääsee käsiksi lomakkeen lähettämiin tietoihin <code>params</code>-muuttujan avulla, käyttäen require- ja permit-metodeja, käytännössä tieto on hash muotoa <code>{ :name => "Finland" }</code>
4. kontrolleri luo uuden Team-olion lomakkeen tiedoilla ja tallettaa sen muuttujaan @country
5. kontrolleri pyytää olioa tallentumaan kutsumalla sen metodia save
6. tallennuksen yhteydessä suoritetaan modelin määrittelemät validoinnit, eli tarkistetaan onko maan nimi uniikki _ja_ pituudeltaan vähintään 3 merkkiä

jos talletus onnistuu eli olio on validi:

1. save palauttaa toden arvon
2. uudelleenohjataan käyttäjän selain kaikkien maiden sivulle, käytännössä tämä tarkoittaa että HTTP-kutsuun vastataan statuskoodilla 302 ja tiedolla siitä, mihin urliin selaimen tulee tehdä HTTP GET 
3. selain siis tekee GET-pyynnön kaikkien maiden sivulle. Sivulla näytetään myös kontrollerin määrittelemä 'flash'-viesti

jos talletus ei onnistu eli olio on epävalidi:

1. save palauttaa epätoden arvon
2. maan luontiin tarkoitettu lomake 'new' _renderöidään_ uudelleen
3. validoinnin yhteydessä olioon on liitetty muuttuja <code>error</code>, jonka perusteella lomakkeelle renderöityvät validoinnin virheviestit
4. virheviesteillä varustettu lomake _palautetaan_ pyynnön tehneelle selaimelle

pisteytys:

* POST ja reititys oikealle metodille 1p
* formin tietojen aksessointi ja olion luominen 1p
* validointi (millä perusteella ja milloin) 1p
* redirect jos validi 1p 
* renderöinti virheilmoituksilla 1p


## tehtävä 3

**Kerro mitä ongelmia sivun toteutuksessa on suorituskyvyn kannalta? (1p)**

1. Sivua varten haetaan ensiksi kaikki joukkueet omassa tietokantakyselyssä.
2. Jokaisen joukkueen kohdalla lasketaan joukkueen maalit hakemalla kaikki joukkueen pelaajat erillisissä kyselyissä ja laskemalla näiden maalit yhteen.

* Rails käyttää relaatioissa oletusarvoisesti lazy loading-menetelmää, jossa yhteydet selvitetään vasta niitä pyydettäessä.
* Tehtävässä joukkueen pelaajat selvitettiin vasta kun näkymässä pyydettiin joukkueen maalitilastoa.
* Sivun luomiseen tehdään todella paljon tietokantapyyntöjä (N+1 ongelma), jonka takia sovelluksen suorituskyky on koetuksilla suurilla tietomäärillä.

**Millä Railsin tarjoamilla tekniikoilla näitä voidaan optimoida? (1p) Mitkä ovat kunkin optimointitekniikan hyvät ja huonot puolet? (1p) Mitä muutoksia näiden käyttöönotto edellyttäisi koodin tasolla? (1p)**

Vastauksessa piti kuvata vähintään kahta optimointitekniikkaa. Useat tekniikat ovat kompromisseja, joilla on sekä hyviä että huonoja puolia. Vastauksesta haluttiin myös konkreettinen kuvaus kunkin tekniikan käyttöönotosta.

* Joukkuelista voidaan sivuttaa ja jokaisella sivulla näyttää vain N-joukkuetta (tai rajoittaa muuten). Yksittäisen sivun lataaminen nopeutuu, mutta optimointia voidaan silti parantaa. Esim. `Team.all.limit(10).offset(1)`. Sivutukseen löytyy myös valmiita gemejä (kts. https://github.com/mislav/will_paginate). Näkymään ja kontrolleriin pitää myös toteuttaa sivujen navigointi.
* Tallennetaan tieto maaleista suoraan joukkueeseen luomalla tietokantaan esim. uusi `goals` sarake joukkueelle. Tällöin näkymän generointiin ei tarvita pelaajia, mutta toisaalta maaleja joutuu nyt hallitsemaan manuaalisesti.
* Lasketaan maalit yhteen tietokantatasolla esim. ActiveRecordin tarjoamalla `sum`-metodilla. Suoraviivaista ja nopeuttaa laskentaa, mutta jättää silti optimoitavaa.
* Käytetään eager loading-menetelmää joukkueiden lataamiseen. Tällöin joukkueiden pelaajat ladataan valmiiksi olioon, esim. `Team.includes(:players).all`. Kyselyiden määrä pienenee selvästi tässä tilanteessa, mutta eager-lataamista ei kuitenkaan kannata käyttää turhaan.
* Tallennetaan joukkueet ja pelaajat välimuistiin manuaalisesti, esim. `Rails.cache…`. Tällöin tallennuksen logiikka tulee toteuttaa itse. Vielä parempi ratkaisu on tallentaa näkymän listaus Railsin fragmenttivälimuistiin suoraan näkymästä, esim. `<% cache 'teams_list', skip_digest: true do %> … <% end %>`. Jatkossa sivu ladataan välimuistista ja tietokantakyselyitä ei tarvita. Ongelmana on pitää tieto ajantasaisena. Välimuisti voidaan päivittää manuaalisesti, aikasidonnaisesti (kts. "eventual consistency") tai automaattisesti kun joukkueisiin tai niiden pelaajiin tulee muutoksia. Välimuisti toki käyttää talletus- tai muistiresursseja riippuen asetuksista. Välimuistin käyttäminen saattaa myös tehdä testaamisesta hieman haastavampaa.
* Muita mahdollisia optimointikeinoja: HTTP ETag, laskennan siirtäminen selainpuolelle (toisaalta tällöinkin relaatiot pitää ratkoa ensin palvelimella) tai jokin muu järkevästi perusteltu optimointikeino.

## tehtävä 4

1. Modelin League luonti ja League-migraation kuvaus. (1p)

Jokin seuraavista:
* rails generate scaffold League name:string year:integer
* rails generate model League name:string year:integer
* Mallin luonti käsin, perintä ActiveRecord::Base. Migraation luonti: rails generate migration CreateLeagues + kentät.

Joko 2.1. tai 2.2.

2.1. has_many, through:n käyttö.
* Liitostaulumigraation luonti tai taulun kuvaus. (1p)
* Modeleihin League ja Team has_many:t (ja has_many, through:t). Liitostaulumodeliin belongs_to:t. (1p)

2.2. has_and_belongs_to_many:n käyttö.
* Liitostaulumigraation luonti tai taulun kuvaus. (1p)
* Modeleihin League ja Team has_and_belongs_to_many:t. (1p)

Migraatioiden suoritus tietokantaan.

2.X. Liitostaulu(migraatio) muotoa:

	class CreateJoinTable < ActiveRecord::Migration
	  def change
	    # 2.1. x on esim. :memberships
	    # 2.2. x on :leagues_teams
	    create_table x do |t|
	      t.integer :league_id
	      t.integer :team_id
	    end
	  end
	end