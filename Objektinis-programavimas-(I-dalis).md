# Objektinis programavimas (I dalis)

Objektinis programavimas – programavimo būdas, naudojant objektus ir jų sąveikas

Objektas – į vieną vienetą (klasę) sutalpintos susijusios savybės ir funkcionalumas (kintamieji, funkcijos ir t.t.)

## Kaip sukuriama objekto klasė:
```python
class Darbuotojas:
    pass

darbuotojas1 = Darbuotojas()
darbuotojas2 = Darbuotojas()

print(darbuotojas1)
print(darbuotojas2)
```

Objekto klasė duomenų nesaugo. Ji yra lyg instrukcija, pagal kurią
sukuriamas objektas (kuris saugo objekto duomenis).

__init__ metodas (konstruktorius) yra automatiškai įvykdomas kuriant
objektą. Jame gali būti inicijuojamos savybės (objekto kintamieji),
paleidžiami metodai (funkcijos) ir t. t.

Objekto kintamieji vadinami savybėmis (Property), o funkcijos –
metodais (Methods)

## Kaip sukuriami objektai:

Objekto klasė:
```python
class Darbuotojas:
    def __init__(self, vardas, pavarde, ikainis):
        self.vardas = vardas
        self.pavarde = pavarde
        self.ikainis = ikainis
```

Sukurti (inicijuoti) objektai:
```python
darbuotojas1 = Darbuotojas("Tomas", "Jurgaitis", 20)
darbuotojas2 = Darbuotojas("Laura", "Doveikaitė", 35)
```

Iškviesti objektai:
```python
print(darbuotojas1.vardas)
print(darbuotojas1.vardas)

print(darbuotojas1.ikainis)
print(darbuotojas2.ikainis)
```

Pakeistos savybės:
```python
print(darbuotojas1.ikainis)
darbuotojas1.ikainis = 25
print(darbuotojas1.ikainis)
```

Kaip sukuriamas metodas (objekto funkcija):

```python
class Darbuotojas:
    def __init__(self, vardas, pavarde, ikainis):
        self.vardas = vardas
        self.pavarde = pavarde
        self.ikainis = ikainis

    def dirbti(self):
        print(f"{self.vardas} {self.pavarde} dirba")
```

```python
darbuotojas1 = Darbuotojas("Tomas", "Jurgaitis", 20)

darbuotojas1.dirbti()
```

## Kaip sukurti objektą su skirtingu kiekiu savybių:

```python
class Darbuotojas:
    def __init__(self, vardas="Vardenis", pavarde="Pavardenis", ikainis=30):
        self.vardas = vardas
        self.pavarde = pavarde
        self.ikainis = ikainis
```

```python
darbuotojas2 = Darbuotojas("Laura", "Doveikaitė", 35)
print(darbuotojas2.vardas, darbuotojas2.ikainis)
```

```python
darbuotojas3 = Darbuotojas()
print(darbuotojas3.vardas, darbuotojas3.ikainis)
```

## Kaip sukurti metodą su skirtingu kiekiu argumentų:

```python
class Darbuotojas:
    def __init__(self, vardas="Vardenis", pavarde="Pavardenis", ikainis=30):
        self.vardas = vardas
        self.pavarde = pavarde
        self.ikainis = ikainis

    def dirbti(self, kartai=1, anonimiskai=False):
        for x in range(kartai):
            if anonimiskai:
                print("Darbuotojas dirba")
            else:
                print(f"{self.vardas} {self.pavarde} dirba")
```

```python
darbuotojas1 = Darbuotojas("Tomas", "Jurgaitis")

darbuotojas1.dirbti()
```

```python
darbuotojas1.dirbti(kartai=5, anonimiskai=True)
````

## Kaip pakeisti objekto spausdinimą (__str__ metodas):

```python
class Darbuotojas:
    def __init__(self, vardas="Vardenis", pavarde="Pavardenis", ikainis=30):
        self.vardas = vardas
        self.pavarde = pavarde
        self.ikainis = ikainis
```

```python
darbuotojas1 = Darbuotojas("Tomas", "Jurgaitis")
print(darbuotojas1)
```

```python
class Darbuotojas:
    def __init__(self, vardas="Vardenis", pavarde="Pavardenis", ikainis=30):
        self.vardas = vardas
        self.pavarde = pavarde
        self.ikainis = ikainis

    def __repr__(self):
        return f"Darbuotojas {self.vardas} {self.pavarde} ({self.ikainis})"
```

```python
darbuotojas1 = Darbuotojas("Tomas", "Jurgaitis")
print(darbuotojas1)
```

## Kaip objektus sudėti į masyvą ir iš jo išimti:

```python
class Darbuotojas:
    def __init__(self, vardas: str, pavarde: str, ikainis: int = 30):
        self.vardas = vardas
        self.pavarde = pavarde
        self.ikainis = ikainis

    def __repr__(self):
        return f"Darbuotojas {self.vardas} {self.pavarde} ({self.ikainis})"

darbuotojai = [Darbuotojas("Donatas", "Noreika"), Darbuotojas("Laura", "Doveikaitė", 35)]

for darbuotojas in darbuotojai:
    print(darbuotojas)
```
## Kad nereikėtų taip kartotis:

```python
class Kate:
    def __init__(self, vardas, amzius, spalva="juoda"):
        # Savybės:
        self.vardas = vardas
        self.amzius = amzius
        self.spalva = spalva

    # Metodas:
    def miaukseti(self, miauksejimas="Miau", kartai=1):
        print(miauksejimas * kartai)

    def __str__(self):
        return f"Katė vardu {self.vardas}"

    def __repr__(self):
        return f"Katė vardu {self.vardas}"


kates = []

while True:
    pasirinkimas = int(input("Pasirinkite:\n1 - įvesti katę\n2 - peržiūrėti visas kates\n3 - išeiti iš programos\n"))
    if pasirinkimas == 1:
        vardas = input("Įveskite katės vardą")
        amzius = int(input("Įveskite katės amžių"))
        spalva = input("Įveskite katės spalvą")
        kate = Kate(vardas, amzius, spalva)
        kates.append(kate)
    if pasirinkimas == 2:
        for kate in kates:
            print(kate)
    if pasirinkimas == 3:
        print("Viso gero")
        break
```

# Užduotys

## 1 užduotis:

Parašyti klasę Sakinys, kuri turi savybę tekstas ir metodus, kurie:
* Gražina tekstą atbulai
* Gražina tekstą mažosiomis raidėmis
* Gražina tekstą didžiosiomis raidėmis
* Gražina žodį pagal nurodytą eilės numerį
* Gražina, kiek tekste yra nurodytų simbolių arba žodžių
* Gražina tekstą su pakeistu nurodytu žodžiu arba simboliu
* Atspausdina, kiek sakinyje yra žodžių, skaičių, didžiųjų ir mažųjų raidžių

Susikurti kelis klasės objektus ir išbandyti visus metodus

## 2 užduotis:

Sukurti klasę Sukaktis, kuri turėtų savybę data (galima atskirai įvesti metus, mėnesius ir kt.) ir metodus, kurie:
* Atspausdina, kiek nuo įvestos sukakties praėjo metų, savaičių, dienų, valandų, minučių, sekundžių
* Gražina, ar nurodytos sukakties metai buvo keliamieji
* Atima iš nurodytos datos nurodytą kiekį dienų ir gražina naują datą
* Prideda prie nurodytos datos nurodytą kiekį dienų ir gražina naują datą

## 3 užduotis:
* Perdaryti 1 užduotį taip, kad spausdinant sakinio objektą, spausdintų ne objekto adresą, o įvestą tekstą (parašyti __str__/__repr__ metodą)
* Perdaryti 2 užduotį taip, kad spausdinant datos objektą, spausdintų ne objekto adresą, o įvestą datą (parašyti __str__/__repr__ metodą)

[Atsakymai](https://github.com/DonatasNoreika/plankousruktwo/wiki/Atsakymai_7)