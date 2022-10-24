# Alkutoimet
Kun repositorio on kloonattu tai luotu paikalliselle koneelle, luodaan virtuaaliympäristö, johon tarvittavat Python-kirjastot asennetaan.
Luo virtuaaliympäristö komennolla `python -m venv venv`. Aktivoi se `venv`-hakemistosta komennolla `.\Activate.ps1`. Päivitä tarvittaessa Python-pakettihallinta **pip** komennolla `python -m pip install --upgrade pip`. Tämän jälkee voidaan aloittaa käyttöliittymän suunnitteluun ja tietokantayhteyksien muodostamiseen tarvittavien kirjastojen asentaminen.

## PyQt:n asentaminen
Tässä esimerkissä graafisen käyttöliittymän koodaamiseen käytetään **PyQt5**:n työkaluja ja varsinaisen käyttöliittymän suunnitteluun **QtDesigner**-sovellusta. Esimerkin koodia voitaisiin käyttää myös **PyQt6**- tai **PySide**-sovelluksissa pienin muutoksin.
PyQT5 asennetaan komennolla `pip install PyQt5`.

## Psycopg:n asentaminen
Tietokantayhteydet muodostetaan **Psycopg2**-kirjaston avulla. Se asennetaan komennolla `pip install psycopg2`.
