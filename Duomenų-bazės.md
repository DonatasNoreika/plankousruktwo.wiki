## Kas yra duomenų bazė

* Duomenų bazė – organizuotas duomenų rinkinys (lentelėse)
* Duomenų bazė yra failas, o ne programa
* Reliacinė duomenų bazėje lentelės susijusios tarpusavyje ryšiais
* Su duomenų baze komunikuojama užklausomis (taip kuriamos lentelės, stulpeliai, jų tipai, keičiami, trinami duomenys)

## Duomenų bazių pavyzdžiai

* Oracle
* MySQL
* Microsoft SQL Server
* PostgreSQL
* Microsoft Access
* **SQLite**


**Darbui su SQLite duomenų baze (be python) naudosime programą** [DB Browser for SQLite](https://sqlitebrowser.org/)

# Svarbiausios DB (SQL) užklausos

* **SELECT** sakinys naudojamas įrašams iš vienos ar daugiau lentelių atrinkti.
* **FROM** sakinyje nurodomos lentelės, iš kurių reikia išrinkti eilutes (sąryšiai gali būti nurodomi skirtingais JOIN variantais).
* **WHERE** sakinyje nurodoma sąlyga, kurią turi tenkinti grąžinamos eilutės.
* **GROUP BY** sąlygoje nurodoma, kad reikia grupuoti tam tikras eilutes. Grupuojant eilutes, dažniausiai naudojamos agregatinės funkcijos maksimalioms, vidutinėms ir panašioms reikšmėms išrinkti iš grupuotų eilučių.

* **ORDER BY** sakiniu nurodoma viena ar daugiau rikiavimo sąlygų.
* **HAVING** sakinyje nurodomas kriterijus, taikomas grupuojamoms eilutėms;
* **HAVING** raktinis žodis gali būti naudojamas tik tais atvejais, jeigu užklausoje yra GROUP BY sakinys.

* **INSERT** vartojamas naujų įrašų įterpimui į lentelę.
* **DELETE** leidžia ištrinti įrašus iš lentelės.
* **UPDATE** naudojamas pakeisti vieno ar daugiau įrašų reikšmes.
* **DISTINCT** - skirtingų reikšmių išrinkimas.
* **DROP TABLE** pašalina visą lentelę.

## Kaip sukurti lentelę
```sql
CREATE TABLE darbuotojai (vardas text, pavarde text, atlyginimas integer)
```

## Kaip įdėti įrašą (eilutę) į lentelę:
```sql
INSERT INTO darbuotojai (vardas, pavarde, atlyginimas) VALUES (naujasvardas, naujapavarde, naujasatlyginimas)
```

## Kaip peržiūrėti įrašus lentelėje:
```sql
SELECT * FROM darbuotojai
```
arba
```sql
SELECT * FROM darbuotojai WHERE pavarde = ieskomapavarde
```

## Kaip pakeisti įrašą lentelėje:
```sql
UPDATE darbuotojai SET atlyginimas = naujasatlyginimas WHERE pavarde = ieskomapavarde
```

## Kaip ištrinti lentelės įrašą:
```sql
DELETE from darbuotojai WHERE vardas = ieskomasvardas AND pavarde = ieskomapavarde
```

# Darbas su duomenų baze per Python

```python
import sqlite3

conn = sqlite3.connect("duomenu_baze.db")
c = conn.cursor()

with conn:
    c.execute("""CREATE TABLE IF NOT EXISTS
    darbuotojai (
    vardas text,
    pavarde text,
    atlyginimas integer
    )""")
```

## Būdas be with:
```python
import sqlite3

conn = sqlite3.connect("duomenu_baze.db")
c = conn.cursor()

c.execute("""CREATE TABLE darbuotojai (
            vardas text,
            pavarde text,
            atlyginimas integer
            )""")

conn.commit()
conn.close()
```

## Kaip dirbti su laikina duomenų baze:
```python
import sqlite3

conn = sqlite3.connect(":memory:")
c = conn.cursor()

with conn:
    c.execute("""CREATE TABLE IF NOT EXISTS
    asmenys (
    vardas text,
    pavarde text,
    amzius integer
    )""")
```

## Kaip įdėti įrašą (eilutę) į lentelę:
```sql
import sqlite3

conn = sqlite3.connect("duomenu_baze.db")
c = conn.cursor()

with conn:
    c.execute("INSERT INTO darbuotojai VALUES ('Domantas', 'Rutkauskas', 1500)")

    c.execute("INSERT INTO darbuotojai VALUES ('Rimas', 'Radzevičius', 1000)")
```

## Kaip ieškoti įrašų lentelėje:
```sql
import sqlite3

conn = sqlite3.connect("duomenu_baze.db")
c = conn.cursor()

with conn:
    c.execute("SELECT * From darbuotojai WHERE pavarde='Rutkauskas'")
    print(c.fetchall())
```

## Kaip pakeisti įrašą lentelėje:
```sql
import sqlite3

conn = sqlite3.connect("duomenu_baze.db")
c = conn.cursor()

with conn:
    c.execute("UPDATE darbuotojai SET atlyginimas=3000 WHERE pavarde='Radzevičius'")

    with conn:
        c.execute("SELECT * From darbuotojai")
        print(c.fetchall())
```

## Kaip ištrinti įrašą (eilutę) lentelėje:
```python
import sqlite3

conn = sqlite3.connect("duomenu_baze.db")
c = conn.cursor()

with conn:
    c.execute("DELETE from darbuotojai WHERE pavarde='Rutkauskas'")

with conn:
    c.execute("SELECT * From darbuotojai")
    print(c.fetchall())
```

## Pilnos programos su DB pavyzdys:
```python
import sqlite3

conn = sqlite3.connect("darbuotojai.db")
c = conn.cursor()

with conn:
    c.execute("""CREATE TABLE IF NOT EXISTS
        darbuotojai (
        vardas text,
        pavarde text,
        atlyginimas integer
        )""")

while True:
    veiksmas = int(input("1 - peržiūrėti, 2 - įvesti, 0 - išeiti: "))
    match veiksmas:
        case 1:
            with conn:
                c.execute("SELECT * FROM darbuotojai")
                print(c.fetchall())

        case 2:
            vardas = input("Vardas: ")
            pavarde = input("Pavardė: ")
            atlyginimas = int(input("Atlyginimas: "))
            with conn:
                c.execute(f'INSERT INTO darbuotojai VALUES ("{vardas}", "{pavarde}", {atlyginimas})')
        case 0:
            break

```

# Užduotys
## 1 užduotis
* Sukurti programą, kuri:
* Sukurtų duomenų bazę
* Sukurtų lentelę paskaitos su stulpeliais pavadinimas, destytojas ir trukme
* Sukurtų tris paskaitas: ('Vadyba', 'Domantas', 40), ('Python', 'Donatas', 80) ir ('Java', 'Tomas', 80)
* Atspausdintų tik tas paskaitas, kurių trukmė didesnė už 50
* Atnaujintų paskaitos „Python“ pavadinimą į „Python programavimas“
* Ištrintų paskaitą, kurios dėstytojas – „Tomas“
* Atspausdintų visas paskaitas (visą lentelę)

## 2 užduotis
Parašyti programą, kuri:
* Sukurtų duomenų bazę, kurioje būtų lentelė su automobilio marke, modeliu, spalva, pagaminimo metais, ir kaina.
* Leistų vartotojui įvesti automobilį su visais parametrais.
* Leistų vartotojui peržiūrėti visus įvestus automobilius.
* Papildomai: ieškoti įrašų pagal visus stulpelius. Vartotojas gali pasirinkti kuriuos parametrus paieškoje praleisti. Metus ir kainą vartotojas turėtų nurodinėti nuo -iki.

[Atsakymai](https://github.com/DonatasNoreika/plankousruktwo/wiki/Atsakymai_10)