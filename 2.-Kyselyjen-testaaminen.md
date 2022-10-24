# Kysely ja tulosjoukot
Testaamista varten `person`-tauluun on syötetty PGAdmin-liitymästä seuraavat tiedot:

![image](https://user-images.githubusercontent.com/24242044/197494098-164a14db-ddaf-4152-91ad-4dcc47bc3deb.png)

Kyselyissä hyödynnetään ns. **kursoria**. Se toimii viittauksena SQL-kyselyn tulosjoukkoon, josta voidaan lukea yksittäinen rivi, useita rivejä tai kaikki rivit. Kursori ylläpitää tietoa käsitellyistä (luetuista) riveistä. Sen avulla on mahdollista lukea suuria tietomääriä sisältäviä tauluja sopivan kokoisissa osissa. Seuraavissa koodiesimerkeissä on kuvattu yleisimmät **fetch**-metodien käyttötapaukset

## Useita rivejä sisältävä tulosjoukko
Seuraavassa esimerkissä luetaan kaikki `person`-taulun rivit ja sarakkeet käyttämällä kursorin `fetchall`-metodia

```sql
# FOR TESTING DATA FETCHING FROM A TABLE

# LIBRARIES AND MODULES
import psycopg2

# DB CONNECTION PARAMETERS

# Try to establish a connection to the server
try:
    dbconnection = psycopg2.connect(database="psycotesti", user="sovellus", password="Q2werty",
                                    host="localhost", port="5432")


    # Create a cursor to execute commands on the connection
    cursor =dbconnection.cursor()

    # Execute a command to get all rows and columns from the person table
    cursor.execute("SELECT * FROM person")

    # Get records from the cursor expectig several rows
    records = cursor.fetchall()
    print(records)

# Handle possible errors using the psycopg2 Error class
except (Exception, psycopg2.Error) as error:
    print("Virhe muodostettaess yhteyttä tietokantaan", error)

# Close the connection if estabilished
finally:
    
    if (dbconnection):

        # Close the cursor
        cursor.close()

        # Close the connection
        dbconnection.close()
        print("Yhteys tietokantaan suljettiin")
```

Kyselyn tulosjoukko näyttää tulostettuna seuraavalta:

`[(1, 'Tuomas', 'Suutari', 100), (2, 'Mari', 'Lounavaara', 90), (3, 'Mika', 'Vainio', 20)]`

Tulosjoukko on lista, jonka jäseninä on monikko (tuple).

Jos halutaan rajoittaa tulosjoukon kokoa, voidaan käyttää `fetchmany()`-metodia. Sen argumentiksi annetaan haluttu tietuemäärä.

```sql
# Get records from the cursor limiting number of rows to 2 at the time
records = cursor.fetchmany(2)
print("Ensimmäiset 2 tietuetta", records)
records = cursor.fetchmany(2)
print("Seuraavat 2 tietuetta", records)
```
Kyselyn tulosjoukko näyttää seuraavalta:
```
Ensimmäiset 2 tietuetta [(1, 'Tuomas', 'Suutari', 100), (2, 'Mari', 'Lounavaara', 90)]
Seuraavat 2 tietuetta [(3, 'Mika', 'Vainio', 20)]
```
Jos halutaan lukea taulua rivi riviltä, voidaan käyttää `fetchone()`-metodia:
```sql
# Execute a command to get rows from the person table row by row 
cursor.execute("SELECT * FROM person")
record1 = cursor.fetchone()
print("Ensimmäinen rivi", record1)
record2 = cursor.fetchone()
print("Toinen rivi", record2)
```
Tulosjoukon tuloste näyttää seuraavalta:
```
Ensimmäinen rivi (1, 'Tuomas', 'Suutari', 100)
Toinen rivi (2, 'Mari', 'Lounavaara', 90)
```