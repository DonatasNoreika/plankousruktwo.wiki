# Užduotis 1
```python

import sqlite3

conn = sqlite3.connect("paskaitos.db")
c = conn.cursor()

with conn:
    c.execute("""CREATE TABLE IF NOT EXISTS paskaita
    (pavadinimas text,
    destytojas text,
    trukme integer)""")


with conn:
    c.execute("INSERT INTO paskaita VALUES ('Vadyba', 'Domantas', 40)")
    c.execute("INSERT INTO paskaita VALUES ('Python', 'Donatas', 80)")
    c.execute("INSERT INTO paskaita VALUES ('Java', 'Tomas', 80)")

with conn:
    c.execute("SELECT * FROM paskaita WHERE trukme > 50")
    print(c.fetchall())

with conn:
    c.execute("UPDATE paskaita SET pavadinimas = 'Python programavimas' WHERE pavadinimas = 'Python'")

with conn:
    c.execute("DELETE FROM paskaita WHERE destytojas = 'Tomas'")

with conn:
    c.execute("SELECT * FROM paskaita")
    for paskaita in c.fetchall():
        print(f"Pavadinimas: {paskaita[0]}, dėstytojas: {paskaita[1]} ({paskaita[2]})")

```

# Užduotis 2
```python
import sqlite3

conn = sqlite3.connect("automobiliai.db")
c = conn.cursor()

with conn:
    c.execute("""CREATE TABLE IF NOT EXISTS automobilis
    (marke text,
    modelis text,
    spalva text,
    metai integer,
    kaina integer)
    """)

search_query = """
SELECT * FROM automobilis
WHERE marke LIKE ?
AND
modelis LIKE ?
AND
spalva LIKE ?
AND
metai BETWEEN ? AND ?
AND
kaina BETWEEN ? AND ?
"""

while True:
    veiksmas = int(input("1 - peržiūrėti\n2 - įvesti\n3 - ieškoti\n0 - išeiti\n"))
    match veiksmas:
        case 1:
            with conn:
                c.execute("SELECT * FROM automobilis")
                print(c.fetchall())
        case 2:
            print("Įveskite automobilį:")
            marke = input("Markė: ")
            modelis = input("Modelis: ")
            spalva = input("Spalva: ")
            metai = int(input("Metai: "))
            kaina = int(input("Kaina: "))
            with conn:
                # c.execute(f"INSERT INTO automobilis VALUES ('{marke}', '{modelis}', '{spalva}', {metai}, {kaina})")
                c.execute("INSERT INTO automobilis VALUES (?, ?, ?, ?, ?)", (marke, modelis, spalva, metai, kaina))
                print("Automobilis įrašytas!")
        case 3:
            marke = input("Markė: ")
            modelis = input("Modelis: ")
            spalva = input("Spalva: ")
            metai_nuo = input("Metai nuo: ")
            metai_iki = input("Metai iki: ")
            kaina_nuo = input("Kaina nuo: ")
            kaina_iki = input("Kaina iki: ")
            search_tuple = (
                marke + "%" if marke else "%",
                modelis + "%" if modelis else "%",
                spalva + "%" if spalva else "%",
                int(metai_nuo) if metai_nuo else 1000,
                int(metai_iki) if metai_iki else 3000,
                int(kaina_nuo) if kaina_nuo else 0,
                int(kaina_iki) if kaina_iki else 1000000,
            )
            with conn:
                c.execute(search_query, search_tuple)
                print(c.fetchall())
        case 0:
            print("Viso gero")
            break
        case _:
            print("Neteisingas pasirinkimas")
```