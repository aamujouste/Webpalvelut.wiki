# PostgreSQL
Web-palvelimen taustapalveluiden tuottamiseen tarvitaan tietokantapalvelin. 'PostgreSQL' ja sen PostGIS-laajennus ovat useimpien paikkatietoja tarjoavien sovellusten taustalla. PostgreSQL-palvelimen voi asentaa Webmin-hallintasovelluksen avulla. Ainoastaan pääkäyttäjän salasana pitää määritellä erikseen joko komentoriviltä tai Usermin-työkalulla.

Palvelimen asennus käynnistetään avaamalla Un-used Modules ja valitsemalla sieltä PostgreSQL Server. Asennuksen jälkeen lisätään vielä mahdolliset puuttuvat Perl-moduulit, jos asennus ilmoittaa niiden puuttuvan. Ilmoituskentässä on painike, joka suorittaa niiden asennuksen.

Tämän jälkeen annetaan pääkäyttötunnukselle postgres salasanaksi esim. Q2werty ja tallennetaan käyttäjätiedot. Ulkopuoliset yhteydet sallitaan Allowed Hosts-painikkeella lisäämällä verkko 192.168.222.0/24 sallittujen koneiden listaan.
![image](https://github.com/user-attachments/assets/b99d2315-3c8e-495a-a017-2cd2ffb1a9f2)
