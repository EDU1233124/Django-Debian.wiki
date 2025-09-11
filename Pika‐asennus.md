# Näissä ohjeissa kerrotaan miten asennetaan tarvittavat asiat vaihe vaiheelta

 # 1. Tietokannan luonti (PostgreSQL)
Asenna PostgreSQL:
```
sudo apt update
sudo apt install postgresql postgresql-contrib
```
Kirjaudu PostgreSQL:ään:

`sudo -u postgres psql`
Luo tietokanta ja käyttäjä:
```
CREATE DATABASE projektitietokanta;
CREATE USER eetuk WITH PASSWORD 'Q2werty';
ALTER ROLE eetuk SET client_encoding TO 'utf8';
ALTER ROLE eetuk SET default_transaction_isolation TO 'read committed';
ALTER ROLE eetuk SET timezone TO 'UTC';
GRANT ALL PRIVILEGES ON DATABASE projektitietokanta TO eetuk;
\q
```
# 📦 2. Repositorion kloonaus

Asenna git, jos ei ole:

`sudo apt install git`

kloonaus 
```
git clone https://github.com/EDU1233124/Django-Debian.wiki.git
cd projekti
```
# 🐍 3. Virtuaaliympäristön luonti

Asenna tarvittavat paketit:

`sudo apt install python3-venv python3-pip`

Luo virtuaaliympäristö:
```
python3 -m venv venv
source venv/bin/activate
```
Asenna riippuvuudet:
```
pip install -r requirements.txt
```
# 4. Migraatio (esim. Django)
```
python manage.py makemigrations
python manage.py migrate
```
# 5. Staattiset elementit
``python manage.py collectstatic``


Tämä kerää `static/`-kansion tiedostot tuotantoon.
# 6. Gunicorn-asennus

Asenna Gunicorn:

``pip install gunicorn``
Testaa käynnistys:

``gunicorn --bind 127.0.0.1:8000  PikaAsennus.wsgi:application``