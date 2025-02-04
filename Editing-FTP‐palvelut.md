# Ylläpitäjän tiedostojen siirto
Ylläpitäjä ei yleensä ole IT-ammattilainen, jolloin Webmin saattaa olla liian monimutkainen sovellus. Sivujen siirtoa varten asennettiin SFTP-palvelin.

Suijattu FTP-siirto (File Transfer Protocol) SFTP edellyttää SSH-palvelun asentamista. Se on asennettu koneeseen perusasennuksen yhteydessä. Jos asennus puuttuu, katso hhtp://linuxtechi.com/setup-sftp-server-on-debian/. Asennuksen voi varmistaa komennolla `systemctl status sshd`.

# FTP-ryhmä ja käyttäjätunnus
FTP-palvelimen käyttöoikeuksien määrittely helpottuu, kun ne annetaan ryhmälle. Ryhmän voi luoda esim. seuraavasti: `groupadd contentcreators`.

Seuraavaksi luodaan käyttäjätunnus ja liitetään se tähän ryhmään. Tyypillisesti käyttäjä ainoastaan siirtää tiedostoja omalta työasemaltaan palvelimelle, jolloin hänelle luodaan tunnus, jolla ei voi kirjautua suoraan palvelimelle:

`useradd -m -G contencreators -s /usr/sbin/nologin creator1`. Seuraavaksi määritellään salasana ko. käyttäjälle komennolla `passwd creator1` ja annetaan salasanksi Q2werty. 

Seuraavaksi muokataan asetustiedostoa komennolla `nano /etc/ssh/sshd_config`- Tiedostoon tehdään seuraavat lisäykset:

```shell
# Add group contentcreators to settings
Match Group contentcreators

# Restrict commands to stp only
ForceCommand in# Allow client to pass locale environment variables
AcceptEnv LANG LC_*

# override default of no subsystems
#Subsystem      sftp    /usr/lib/openssh/sftp-server
Subsystem stfp internal-sftp
# Example of overriding settings on a per-user basis
#Match User anoncvs
#       X11Forwarding no
#       AllowTcpForwarding no
#       PermitTTY no
#       ForceCommand cvs server
# Add group contentcreators to settings
Match Group contentcreators

# Restrict commands to stp only
ForceCommand internal-sftp
```