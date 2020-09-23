# Käyttöjärjestelmä
Käyttöjärjestelmäksi asennettiin Centos 8 64-bit (X:\lnx\CentOS\CentOS-8.2.2004-x86_64-dvd1.iso)

## Hallintasovellukset

Palveluiden ja konfiguraatioiden hallintaa varten asennettiin Webmin-sovellus.

Webmin-repositorion määrittely: `sudo nano /etc/yum.repos.d/webmin.repo`. Tiedostoon lisätään seuraavat rivit:

```
[Webmin]
name=Webmin Distribution Neutral
#baseurl=https://download.webmin.com/download/yum
mirrorlist=https://download.webmin.com/download/yum/mirrorlist
enabled=1
```
Lisätään repositorion salausavain järjestelmän avainrenkaaseen: `sudo rpm --import http://www.webmin.com/jcameron-key.asc`

Asennetaan Webmin: `sudo dnf install webmin`

Tarvittaessa luodaan reikä palomuuriin porttiin 10000:

```
sudo firewall-cmd --zone=public --add-port=10000/tcp

sudo firewall-cmd --runtime-to-permanent
```

Webmin avataan selaimella osoitteessa https://oma IP-osoite:10000/

# Tietokantapalvelin
Tietokantapalvelimeksi asennettiin EDB:n PostgreSQL versio 12. Kattava asennusohje osoitteessa:

https://www.enterprisedb.com/edb-docs/static/docs/epas/12/EDB_Postgres_Advanced_Server_Installation_Guide_Linux_v12.pdf