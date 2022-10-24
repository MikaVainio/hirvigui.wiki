Ensimmäinen asia enne koodin kirjoittamista on tietokantayhteyden testaaminen. Itse yhteyden voi testata esim. seuraavalla Python-ohjelmalla:
```python
# FOR TESTING PSYCOPG2 CONNECTIONS TO LOCAL POSTGRESQL DATABASE

# LIBRARIES AND MODULES
import psycopg2

# DB CONNECTION PARAMETERS

dbconnection = psycopg2.connect(database="psycotesti", user="sovellus", password="Q2werty",
                                host="localhost", port="5432")

# Get connection information, it is a dictionary containing
conn_info = dbconnection.get_dsn_parameters()

# Create a cursor to execute commands on the connection
cursor =dbconnection.cursor()

# Execute a command to get postgresql version
cursor.execute("SELECT version();")

# Get a record from the cursor
record = cursor.fetchone()

# Print the connection information
for key in conn_info:
    print(key, conn_info[key])

# Print the version of the PostgreSQL server   
print("PostgreSQL versio on", record)

# Close the cursor
cursor.close()

# Close the connection
dbconnection.close()
```