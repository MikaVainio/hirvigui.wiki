# Alkutoimet
Kun repositorio on kloonattu tai luotu paikalliselle koneelle, luodaan virtuaaliympäristö, johon tarvittavat Python-kirjastot asennetaan.
Luo virtuaaliympäristö komennolla `python -m venv venv`. Aktivoi se `venv`-hakemistosta komennolla `.\Activate.ps1`. Päivitä tarvittaessa Python-pakettihallinta **pip** komennolla `python -m pip install --upgrade pip`. Tämän jälkee voidaan aloittaa käyttöliittymän suunnitteluun ja tietokantayhteyksien muodostamiseen tarvittavien kirjastojen asentaminen.

## PyQt:n asentaminen
Tässä esimerkissä graafisen käyttöliittymän koodaamiseen käytetään **PyQt5**:n työkaluja ja varsinaisen käyttöliittymän suunnitteluun **QtDesigner**-sovellusta. Esimerkin koodia voitaisiin käyttää myös **PyQt6**- tai **PySide**-sovelluksissa pienin muutoksin.
PyQT5 asennetaan komennolla `pip install PyQt5`.

## Psycopg:n asentaminen
Tietokantayhteydet muodostetaan **Psycopg2**-kirjaston avulla. Se asennetaan komennolla `pip install psycopg2`.

## Tietokannan valmistelu sovelluskehitykseen
Tietokantapalvelimen pääkäyttötunnusta voi käyttää sovelluksen testaamiseen, mutta tuotantojärjestelmissä ei koskaan käytetä pääkäyttän `postgres`-tunnusta, vaan sovellusta käytetään joko henkilökohtaisella tunnuksella tai sitten sovellusta varten tehdään oma käyttäjätunnus. Tunnuksen voi luoda vaikkapa **PGAdmin**-sovelluksessa. Seuraavassa skriptissä näkyy tunnuksen tiedot:

```sql
CREATE ROLE sovellus WITH
	LOGIN
	NOSUPERUSER
	NOCREATEDB
	NOCREATEROLE
	INHERIT
	NOREPLICATION
	CONNECTION LIMIT -1
	PASSWORD 'Q2werty';
COMMENT ON ROLE sovellus IS 'Esimerkki sovellusta varten luodusta käyttäjätunnuksesta';

```
