# PostgreSQL
Web-palvelimen taustapalveluiden tuottamiseen tarvitaan tietokantapalvelin. **PostgreSQL** ja sen **PostGIS**-laajennus ovat useimpien paikkatietoja tarjoavien sovellusten taustalla. PostgreSQL-palvelimen voi asentaa Webmin-hallintasovelluksen avulla. Ainoastaan pääkäyttäjän salasana pitää määritellä erikseen joko komentoriviltä tai Usermin-työkalulla.

Palvelimen asennus käynnistetään avaamalla `Un-used Modules` ja valitsemalla sieltä PostgreSQL Server. Asennuksen jälkeen lisätään vielä mahdolliset puuttuvat `Perl`-moduulit, jos asennus ilmoittaa niiden puuttuvan. Ilmoituskentässä on painike, joka suorittaa niiden asennuksen.

Tämän jälkeen annetaan pääkäyttötunnukselle `postgres` salasanaksi esim. `Q2werty` ja tallennetaan käyttäjätiedot. Ulkopuoliset yhteydet sallitaan `Allowed Hosts`-painikkeella lisäämällä verkko 192.168.222.0/24 sallittujen koneiden listaan.
![image](https://github.com/user-attachments/assets/b99d2315-3c8e-495a-a017-2cd2ffb1a9f2)

Kaikki käyttäjät pääsevät näistä osoitteista kaikkiin tietokantoihin ja salasanat salakirjoitetaan MD5-algoritmilla (Message Digest version 5). Tämä luo rivin `host all all 192.168.222.0/24 md5` tiedostoon `pg_hba.conf.` PostgreSQL v. 15 ei kuitenkaan kuuntele oletuksena muita verkkokortteja kuin `127.0.0.1`-korttia. Jos halutaan, että kone kuuntelee kaikkia verkkokortteja lisätään rivi `listen_addresses = '*'` tiedostoon `postgresql.conf`. Debian-asennuksessa tiedosto löytyy `/etc/postgresql/15/main-hakemistosta`.

Kun `.conf`-tiedostoja on muokattu, palvelin on käynnistettävä uudelleen Webminin stop ja start-painikkeiden avulla tai annettava komentoriviltä komento `systemctl restart postgresql`.

# Hallintatyökalujen asentaminen
Windows-työasemaan asennetaan **PG Admin 4** -ohjelma osoitteesta [Pg Admin org:n sivuilta](https://www.pgadmin.org/download/pgadmin-4-windows/). Jos koneessa on ennestään hallintojärjestelmä, kannattaa se poistaa kokonaisuudessaan ennen uuden version asentamista. Tietokantojen suunnittelua varten asennetaan **SQL Power Architect** -sovellus [Besto of BI:n sivuilta](https://bestofbi.com/products/sql-power-architect-data-modeling/). Koska itse palvelin on asennettu Debian-alustalle, tarvitaan Windows-ajurit. **Java Database Connector (JDBC)** ajurit mahdollistavat SQL Power Architect -sovelluksen ja **DBeaver** -monitietokantasovelluksen käyttämisen Ajurit ladataan [Postgresql.org:n sivuilta](https://jdbc.postgresql.org/download/).

## PG Admin
PG Admin on ilmainen hallintatyökalu PostgreSQL-tietokantapalvelinten hallintaan. Sovelluksessa on runsaasti virheitä ja siitä syystä sitä kannattaa päivittää aina, kun ohjelma ilmoittaa uudesta päivityksestä. Tietokantayhteyden määrittely näyttää seuraavalta:

![image](https://github.com/user-attachments/assets/c6d834c2-1a3d-4d38-beaa-bb0b6410f7a6)

Hallintaohjelma piilottaa hakemistopuun oletuksena. Sitä tarvitaan kuitenkin kyselyissä tietokantaobjektien tuomisessa kyselyikkunaan. Sen saa näkyviin muuttamalla asetuksia: `File --> Preferences --> Miscellaneous --> User Interfaces --> Layout --> Classic`. 

## SQL Power Achitect
Sovellukseen on alussa lisättävä JDBC-ajurit. Ajurit lisätään `.jar`-tiedostoina. Lisäys tapahtuu valikkoriviltä: `Connections --> Database Connection Manager --> JDBC Drivers`. Ajureiden lisäyksen jälkeen luodaan yhteys tietokantapalvelimeen Connection Manager -työkalulla. Yhteyden luomisen jälkeen on aina syytä testata yhteyden toiminta `Test Connection`-painikkeella. 

![image](https://github.com/user-attachments/assets/1241a96a-14c9-42c4-9712-059d4d35ec6a)

Yhteyden luomisen jälkeen on aina syytä testata yhteyden toiminta Test Connection -painikkeella. JDBC-ajurit löytyvät [Postgresql.org:n sivuilta](https://jdbc.postgresql.org/download/). Jos tietokantapalvelin asennetaan Windows-alustalle ajurit asennetaan palvelimen asennusohjelman ** Stack Builder** avulla. Jos asennusohjelmaa ei käytetä ajurit on asennettava käsin. Ajurien latauslikit ilmenevät seuraavasta taulukosta:

| Ajuri | Latausosoite |
|---|---|
Java Database Connector (JDBC) | https://jdbc.postgresql.org/download/
.net (npgsql) | https://github.com/npgsql/npgsql/releases
Open Database Connector (ODBC) | https://www.postgresql.org/ftp/odbc/releases/

# DBeaver
Yhteys tietokantaan luodaan painikevalikon "töpseli" -painikkeen avulla. Tietokannan tyypiksi valitaan PostgreSQL ja annetaan tietokannan yhteystiedot.

![image](https://github.com/user-attachments/assets/40fc6aa5-8b66-4655-939f-44445b2069ef)

Valitsemalla `Show all databases`-ruudun yhteys näyttää palvelimen kaikki tietokannat. Yhteyden toiminta varmistetaan `Test Connection`-painikkeella.

## Käyttöoikeudet
Tietokantoihin liittyviä käyttöoikeuksia voidaan määritellä sekä komentopohjaisesti että PG Admin ja DBeaver -sovelluksien graafisista käyttöliittymistä. PostgreSQL:n käyttäjähallinta on erittäin pelkistetty. Käyttäjästä ja käyttäjäryhmästä käytetään termiä rooli (role). Jos roolin avulla voi kirjautua, kyseessä on käyttäjätunnus (user, login). Jos roolilla ei ole kirjautumisominaisuutta se on ryhmä.

![image](https://github.com/user-attachments/assets/c8333c3d-4619-4e2a-b027-852e5fee3a00)

Kuvan yläosassa olevat oikeudet mahdollistavat pääkäyttöoikeuksien antamisen (Super User). Create Role -oikeuden omaava käyttäjä voi tehdä uusia käyttäjätunnuksia ja ryhmiä. Create Database -oikeuden omaava käyttäjä voi luoda itse omia tietokantoja palvelimella. Tietokannan luoja on ns. `OWNER`, jolla on tietokantaan täydet oikeudet. Replication -oikeuden omaava käyttäjä voi tehdä tietokannasta kopioita toiselle tietokantapalvelimelle. Yleensä tämä oikeus antaa myös tehdä varmuuskopioita tietokannasta. Bypass RLS -oikeus mahdollistaa rivikohtaisten (Row Level Security) käyttöoikeusasetusten ohittamisen.

Sekä käyttäjälle että ryhmälle voidaan määritellä käyttöoikeuksia eri tietokantaobjekteihin. Oikeudet ilmenevät seuraavasta taulukosta:
| Nimitys | Oikeus |
|---|---|
`SELECT` | Lukea tiedot
`USAGE` | Proseduurien ja funktioiden suoritus
`INSERT` | Lisätä tietoja
`UPDATE` | Muokata tietoja
`DELETE` | Poistaa tietoja
`TRUNCATE` | Poistaa kaikki tiedot
`CREATE` | Luoda tietokantaobjekteja
`GRANT` | Myöntää oikeuksia
`REFERENCES` | Määritellä relaatioviittauksia
`TRIGGER` | Käyttää liipaisimia

> 💡 Termi `TRUNCATE` voi virheilmoituksissa tarkoittaa myös sitä, että syötetty tieto ei mahdu sille varattuun tilaan taulussa. Truncat --> katkaista.

Käyttöoikeudet kannattaa ensisijaisesti määritellä käyttäjäryhmille (rooleille, joilla ei ole Can Login -oikeutta) ja liittää sitten yksittäiset käyttäjät näihin ryhmiin. DBeaver ei kuitenkaan tarjoa mahdollisuutta käyttäjien ryhmään lisäämiseen, vaan se on tehtävä PGAdmin-sovelluksessa.

![image](https://github.com/user-attachments/assets/052e5fa6-2839-4aa0-a5e0-2ebdcc708e82)

Jos käyttäjä on jo luotu DBeaver-ohjelmassa, käyttäjätunnus avataan PGAdmin-sovelluksessa ja sitä päästään muokkaamaan valitsemalla ominaisuudet (Properties) hiiren 2-painikkeella. Ryhmäjäsenyydet ovat muokattavissa **Membership**-välilehdessä. 

### Harjoitus
Laiterekisteriä käyttävät sekä organisaation tietotekniset palvelut, johto ja taloushallinto. Luo ryhmät näitä osastoja varten. Tarvittavat käyttöoikeudet ilmenevät seuraavasta taulukosta:

| Rooli | Kohde | Oikeudet |
|---|---|---|
Tietotekniset palvelut | Kaikki taulut | RWM
Johto | Kaikki taulut | R
Taloushallinto | Laite-taulu | R
Liisa Lipevä | Kaikki taulut | RD

Oikeuslyhenteet:
* **R** (Read) **lukuoikeus**
* **W** (Write) **tallennusoikeus**
* **M** (Modify) **muokkausoikeus**
* **D** (Delete) **poisto-oikeus**

Joissakin yhteyksissä käytetään myös lyhennettä **CRUB**, jossa **C** on **Create** (luonti), **R** on **Read** (luku), **U** on **Update** (päivitys/muokkaus) ja **D** on **Delete** (poista).

Luo seuraavat käyttäjät:
| Käyttäjä | Ryhmät joihin kuuluu |
|---|---|
Jakke Jäynä | Tietotekniset palvelut
Calle Keckelberg | Tietotekniset palvelut, Johto
Harri Herkkäsuo | Johto
Assi Kalma | Taloushallinto, Johto
Tuittu Kiukkunen | Taloushallinto
Liisa Lipevä | Osastosihteerit, Tietotekniset palvelut
