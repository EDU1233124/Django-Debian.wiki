# Näissä ohjeissa kerrotaan miten asennetaan tarvittavat asiat vaihe vaiheelta
ennen kuin teet muuta lisää itsesi sudo käuttäjäksi `su -` ja `usermod -aG sudo eetuk`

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
# 4.  Django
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

# 7. Palveluiden automaattinen käynnistys (systemd-palvelu)

Luo systemd-palvelutiedosto:

``sudo nano /etc/systemd/system/gunicorn.service``
Lisää nanon avulla seuraava sisältö
```
[Unit]
Description=Gunicorn-palvelu
After=network.target

[Service]
User=eetuk
Group=www-data
WorkingDirectory=/home/eetuk/projekti
Environment="PATH=/home/eetuk/projekti/venv/bin"
ExecStart=/home/eetuk/projekti/venv/bin/gunicorn --workers 3 --bind 127.0.0.1:8000 projektinimi.wsgi:application

[Install]
WantedBy=multi-user.target
```
Käynnistä ne seuraavilla komennoilla/komennolla
```
sudo systemctl daemon-reexec
sudo systemctl daemon-reload
sudo systemctl start gunicorn
sudo systemctl enable gunicorn
```
# 8. NGINX-konfiguraatio

Asenna NGINX:

``sudo apt install nginx``


Luo uusi konfiguraatiotiedosto:

``sudo nano /etc/nginx/sites-available/projekti``
jos sinulla on oma servu voit lisätä sen ``oma.domain.com`` tilalle
```
server {
    listen 80;
    server_name oma.domain.com;

    location = /favicon.ico { access_log off; log_not_found off; }
    location /static/ {
        root /home/eetuk/projekti;
    }

    location / {
        include proxy_params;
        proxy_pass http://127.0.0.1:8000;
    }
}
```
Koeta aktivoida
```
sudo ln -s /etc/nginx/sites-available/projekti /etc/nginx/sites-enabled
sudo nginx -t
sudo systemctl restart nginx
```