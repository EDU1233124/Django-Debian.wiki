# Hallinan mahdollistaminen

Jotta pääkäyttäjät pääsevät hallitsemaan PostgreSQL-palvelinta verkkoyhteyden kautta ilman SSH-tunnelointia, on aktivoitava verkkokortti kuuntelemaan TCP-porttia 5432ja sallittava yhteydet VMWare NAT -verkon IP-osoitteista. Tämä edellyttää muutoksia `postgresql.conf` ja `pg_hba.conf` tiedostoihin. Ne löytyvät `/etc/postgresql/17/main`-hakemistosta. Muokkaaminen vaatii pääkäyttöoikeudet.

## pg_hba.conf

