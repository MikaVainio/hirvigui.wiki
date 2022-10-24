# Kysely ja tulosjoukot
Testaamista varten `person`-tauluun on syötetty PGAdmin-liitymästä seuraavat tiedot:

![image](https://user-images.githubusercontent.com/24242044/197494098-164a14db-ddaf-4152-91ad-4dcc47bc3deb.png)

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