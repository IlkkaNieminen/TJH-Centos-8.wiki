# Käyttöjärjestelmä
Käyttöjärjestelmäksi asennettiin Centos 8 64-bit (X:\lnx\CentOS\CentOS-8.2.2004-x86_64-dvd1.iso)

# Tietokantapalvelin
Tietokantapalvelimeksi asennettiin EDB:n PostgreSQL versio 12.

Asennus suoritettiin Techmintin ohjeen mukaisesti (https://www.tecmint.com/install-postgressql-and-pgadmin-in-centos-8/)

Kattava asennusohje (https://www.enterprisedb.com/edb-docs/static/docs/epas/12/EDB_Postgres_Advanced_Server_Installation_Guide_Linux_v12.pdf)

| Tiedosto | Polku |
| --- | --- |
| pg_hba.conf | vi /var/lib/pgsql/12/data/pg_hba.conf |

## Käyttäjätunnukset
Tietokantapalvelimen pääkäyttötunnus `postgres` salasana `Q2werty`
PGAdmin käyttäjätunnus `41119@edu.raseko.fi` salasana `Q2werty`