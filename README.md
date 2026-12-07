# Sääsovellus Pythonilla

Pythonilla toteutettu sääsovellus, joka hyödyntää **FMI Open Data -rajapintaa** säätietojen hakemiseen. Sovellus tallentaa haetut tiedot SQL-tietokantaan ja tarjoaa web-käyttöliittymän niiden tarkasteluun.

Projektin yhteydessä kerättyä säädataa hyödynnettiin myös erillisessä **Power BI -raportissa**, jossa tietoja visualisoitiin ja analysoitiin interaktiivisten näkymien avulla.

## Teknologiat

- **Python** – säädatan haku ja käsittely
- **FMI Open Data API** – säätietojen lähde
- **SQL** – säätietojen tallennus
- **Power BI** – datan visualisointi ja raportointi
- **Web-käyttöliittymä** – tallennettujen säätietojen tarkastelu

## Toiminta

### Säädatan haku

Sovellus käyttää FMI Open Data -rajapintaa hakeakseen säätietoja eri havaintoasemilta.

### Datan tallennus

Haetut säätiedot tallennetaan SQL-tietokantaan, josta niitä voidaan hakea ja käsitellä myöhempää käyttöä varten.

### Web-käyttöliittymä

Sovellus tarjoaa yksinkertaisen web-käyttöliittymän, jossa käyttäjä voi tarkastella tietokantaan tallennettuja säätietoja taulukkomuodossa.

## Power BI -visualisointi

Projektissa kerättyä ja SQL-tietokantaan tallennettua säädataa hyödynnettiin myös erillisessä Power BI -raportissa.

Power BI:llä toteutettu interaktiivinen raportti mahdollistaa säädatan visuaalisen tarkastelun ja analysoinnin. Raportti muodostaa projektin erillisen visualisointiosuuden, eikä Power BI -toteutus sisälly GitHub-repositorion Python-sovellukseen.

### Raportin kuvakaappaukset

Lisää tähän omat kuvakaappauksesi Power BI -raportista.

![Power BI -raportin yleisnäkymä](images/powerbi-dashboard.png)

![Power BI -raportin tarkempi näkymä](images/powerbi-details.png)

### Sovelluksen käyttöliittymä

Lisää tähän halutessasi kuvakaappaus Python-sovelluksen web-käyttöliittymästä.

![Sääsovelluksen web-käyttöliittymä](images/weather-app.png)

## Asennus ja käyttöönotto

### 1. Kloonaa repository

```bash
git clone REPOSITORY_URL
cd REPOSITORY_NAME
```

### 2. Asenna tarvittavat kirjastot

```bash
pip install -r requirements.txt
```

### 3. Määritä tietokantayhteys

Aseta SQL-tietokantaan liittyvät yhteystiedot projektin `config.py`-tiedostoon.

### 4. Käynnistä sovellus

```bash
python main_app.py
```

### 5. Avaa sovellus selaimessa

Siirry osoitteeseen:

http://localhost:5000

Sovelluksen web-käyttöliittymässä voit tarkastella tallennettuja säätietoja.

## Projektin tarkoitus

Projektin tavoitteena oli harjoitella ja soveltaa Python-ohjelmointia, ulkoisten REST API -rajapintojen hyödyntämistä, SQL-tietokantojen käyttöä sekä datan käsittelyä ja visualisointia.

Projekti yhdistää datan keräämisen, tallentamisen, käsittelyn ja raportoinnin yhdeksi kokonaisuudeksi.

## Huomautus

Sovellus on toteutettu opetuskäyttöön. FMI Open Data -palvelun käyttöä koskevia ehtoja tulee noudattaa.
