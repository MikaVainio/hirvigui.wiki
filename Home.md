# Alkutoimet
Kun repositorio on kloonattu tai luotu paikalliselle koneelle, luodaan virtuaaliympäristö, johon tarvittavat Python-kirjastot asennetaan.
Luo virtuaaliympäristö komennolla `python -m venv venv`. Aktivoi se `\venv\Scripts`-hakemistosta komennolla `.\Activate.ps1`. Päivitä tarvittaessa Python-pakettihallinta **pip** komennolla `python -m pip install --upgrade pip`. Tämän jälkeen voidaan aloittaa käyttöliittymän suunnitteluun ja tietokantayhteyksien muodostamiseen tarvittavien kirjastojen asentaminen.

> :bulb: Virtuaaliympäristön aktivointi vaatii PowerShell-skriptien suoritusoikeuden. Se aktivoidaan työasemaan tai virtuaalikoneeseen pääkäyttäjänä PowerShell-ikkunasta komennolla: `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned`.

## PyQt:n asentaminen
Tässä esimerkissä graafisen käyttöliittymän koodaamiseen käytetään **PyQt5**:n työkaluja ja varsinaisen käyttöliittymän suunnitteluun **QtDesigner**-sovellusta. Esimerkin koodia voitaisiin käyttää myös **PyQt6**- tai **PySide**-sovelluksissa pienin muutoksin.
PyQt5 asennetaan komennolla `pip install PyQt5`.

## Psycopg:n asentaminen
Tietokantayhteydet muodostetaan **Psycopg2**-kirjaston avulla. Se asennetaan komennolla `pip install psycopg2`.

## Tietokannan valmistelu sovelluskehitykseen
Tietokantapalvelimen pääkäyttötunnusta voi käyttää sovelluksen testaamiseen, mutta tuotantojärjestelmissä ei koskaan käytetä pääkäyttäjän `postgres`-tunnusta, vaan sovellusta käytetään joko henkilökohtaisella tunnuksella tai sitten sovellusta varten tehdään oma käyttäjätunnus. Tunnuksen voi luoda vaikkapa **PGAdmin**-sovelluksessa. Seuraavassa SQL-skriptissä näkyy tunnuksen tiedot:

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
Tietokanta-ajurien toiminnan testaamista varten voi luoda pienen tietokannan ennen kuin lähdetään luomaan koodia varsinaiseen tuotantotietokantaan.
Seuraavassa SQL-skriptissä on tietokannan luomisessa käytetyt komennot:

```sql
CREATE DATABASE psycotesti
    WITH 
    OWNER = sovellus
    ENCODING = 'WIN1252'
    LC_COLLATE = 'Finnish_Finland.1252'
    LC_CTYPE = 'Finnish_Finland.1252'
    TABLESPACE = pg_default
    CONNECTION LIMIT = -1;
```
Tietokannan omistajaksi, jolla on tietokantaan kaikki oikeudet, on asetettu edellisessä vaiheessa luotu `sovellus`-käyttäjä.

> :warning: Merkistökoodauksen (`ENCODING`) arvona esimerkissä on `WIN1252`. Se on tehty koneella, jossa on suomenkielinen Windows. Koulun virtuaalikoneissa taas on kieliversion on `EN-US`. Tämä saattaa aiheuttaa skandinaavisten aakkosten häviämisen datasta. Tästä syystä repositoriossa on tietokannoista yleensä 2 erilaista varmuuskopiota: toisessa merkistökoodaus `ENCODING = 'WIN1252'` ja toisessa `ENCODING = 'UTF8'`
Varsinaisten testien suorittamista varten tietokantaan on luotu `person`-taulu, jonka rakenne ilmenee seuraavasta SQL-skriptistä.

```sql
CREATE TABLE public.person
(
    id integer NOT NULL DEFAULT nextval('person_id_seq'::regclass),
    etunimi character varying(20) COLLATE pg_catalog."default" NOT NULL,
    sukunimi character varying(20) COLLATE pg_catalog."default" NOT NULL,
    tehopisteet integer,
    CONSTRAINT person_pkey PRIMARY KEY (id)
)
WITH (
    OIDS = FALSE
)
TABLESPACE pg_default;

ALTER TABLE public.person
    OWNER to sovellus;
COMMENT ON TABLE public.person
    IS 'Esimerkkitaulu psycopg2-ajurien testaamiseen';
```