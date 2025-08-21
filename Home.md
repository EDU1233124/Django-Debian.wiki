 # Django-sovelluksen tuotantoympäristö Debianille

Django-sovelluksen tuotanto ympäristö  poikkeaa sovellus kehityksen  aikaisesta ympäristöstä, jossa ei ole riittävää suojausta
vihamielistä käyttäjää, ajatellen . seuraavassa kuvassa on periaatekaavio tuotantoympäristössä käytettävistä
palvelimista ja palveluista:

![Tuotanto ympäristön periaatekaavio ] 
<img width="776" height="590" alt="Untitled Diagram drawio" src="https://github.com/user-attachments/assets/ccda8940-5130-4332-917a-0fcf2a160ebb" />

**NGINX** on web-palvelu, joka toimii edustapalvelimena ja näkyy sekä internet-käyttäjille,että lähiverkon ja 
langattoman verkon käyttäjilel. Djanggo-sovelluksen tietokanta on **postfreSQL**-tietokantapalvelu,jossa säilytetään
sovelluksen muuttuvia tietoja. **Gunicorn** on web palvelu, joka luo yhteyden django-sovellukseen. käyttäjät
muodostavat yhteyden NGINX-palvelimeen,joka ohjaa liikenteen Gunicornille. tarvittaessa edustajapalvelimella voidaan 
ottaa käyttöön HTTPS-protokolla. jolloin liikenne työasemien ja palvelimen välillä saadaan salattua. Gunicorn-Django-
PostgreSQL-liikenne voidaan jättää salaamatta, koska se tapahtuu ainoastaan koneen sisäisenä liikenteenä.