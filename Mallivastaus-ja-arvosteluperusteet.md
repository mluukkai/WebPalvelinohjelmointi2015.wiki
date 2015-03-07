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

1. Sivua varten haetaan ensiksi kaikki maat omassa tietokantakyselyssä.
2. Jokaisen maan kohdalla lasketaan maan väkiluku hakemalla kaikki maan kaupungit erillisissä kyselyissä ja laskemalla näiden väkiluvut yhteen.

* Rails käyttää relaatioissa oletusarvoisesti lazy loading-menetelmää, jossa yhteydet selvitetään vasta niitä pyydettäessä.
* Tehtävässä maan kaupungit selvitettiin vasta kun näkymässä pyydettiin maan väkilukua.
* Sivun luomiseen tehdään todella paljon tietokantapyyntöjä (N+1 ongelma), jonka takia sovelluksen suorituskyky on koetuksilla suurilla tietomäärillä.

**Millä Railsin tarjoamilla tekniikoilla näitä voidaan optimoida? (1p) Mitkä ovat kunkin optimointitekniikan hyvät ja huonot puolet? (1p) Mitä muutoksia näiden käyttöönotto edellyttäisi koodin tasolla? (1p)**

Vastauksessa piti kuvata vähintään kahta optimointitekniikkaa. Useat tekniikat ovat kompromisseja, joilla on sekä hyviä että huonoja puolia. Vastauksesta haluttiin myös konkreettinen kuvaus kunkin tekniikan käyttöönotosta.

## tehtävä 4

1. Modelin Union luonti ja Union-migraation kuvaus. (1p)

Jokin seuraavista:
* rails generate scaffold Union name:string year:integer
* rails generate model Union name:string year:integer
* Mallin luonti käsin, perintä ActiveRecord::Base. Migraation luonti: rails generate migration CreateUnions + kentät.

Joko 2.1. tai 2.2.

2.1. has_many, through:n käyttö.
* Liitostaulumigraation luonti tai taulun kuvaus. (1p)
* Modeleihin Country ja Union has_many:t (ja has_many, through:t). Liitostaulumodeliin belongs_to:t. (2p)

2.2. has_and_belongs_to_many:n käyttö.
* Liitostaulumigraation luonti tai taulun kuvaus. (1p)
* Modeleihin Country ja Union has_and_belongs_to_many:t. (2p)

Migraatioiden suoritus tietokantaan.

2.X. Liitostaulu(migraatio) muotoa:

	class CreateJoinTable < ActiveRecord::Migration
	  def change
	    # 2.1. x on esim. :memberships
	    # 2.2. x on :countries_unions
	    create_table x do |t|
	      t.integer :contry_id
	      t.integer :union_id
	    end
	  end
	end