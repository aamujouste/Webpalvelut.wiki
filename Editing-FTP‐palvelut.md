# Ylläpitäjän tiedostojen siirto
Ylläpitäjä ei yleensä ole IT-ammattilainen, jolloin Webmin saattaa olla liian monimutkainen sovellus. Sivujen siirtoa varten asennettiin SFTP-palvelin.

Suijattu FTP-siirto (File Transfer Protocol) SFTP edellyttää SSH-palvelun asentamista. Se on asennettu koneeseen perusasennuksen yhteydessä. Jos asennus puuttuu, katso hhtp://linuxtechi.com/setup-sftp-server-on-debian/. Asennuksen voi varmistaa komennolla `systemctl status sshd`.

# FTP-ryhmä ja käyttäjätunnus
FTP-palvelimen käyttöoikeuksien määrittely helpottuu, kun ne annetaan ryhmälle. Ryhmän voi luoda esim. seuraavasti: `groupadd contentcreators`.

Seuraavaksi luodaan käyttäjätunnus ja liitetään se tähän ryhmään. Tyypillisesti käyttäjä ainoastaan siirtää tiedostoja omalta työasemaltaan palvelimelle, jolloin hänelle luodaan tunnus, jolla ei voi kirjautua suoraan palvelimelle:

`useradd -m -G contencreators -s /usr/sbin/nologin creator1`. Seuraavaksi määritellään salasana ko. käyttäjälle komennolla `passwd creator1` ja annetaan salasanksi Q2werty. 