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

```
<__main__.Darbuotojas object at 0x000001AD04A539E0>
<__main__.Darbuotojas object at 0x000001AD04A51490>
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
print(darbuotojas2.vardas)

print(darbuotojas1.ikainis)
print(darbuotojas2.ikainis)
```


```
Tomas
Laura
20
35
```
Pakeistos savybės:
```python
print(darbuotojas1.ikainis)
darbuotojas1.ikainis = 25
print(darbuotojas1.ikainis)
```


```
20
25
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

```
Tomas Jurgaitis dirba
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

```
Laura 35
```

```python
darbuotojas3 = Darbuotojas()
print(darbuotojas3.vardas, darbuotojas3.ikainis)
```

```
Vardenis 30
```

## Kaip sukurti metodą su skirtingu kiekiu argumentų:

```python
class Darbuotojas:
    def __init__(self, vardas, pavarde, ikainis):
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
darbuotojas1 = Darbuotojas("Tomas", "Jurgaitis", 20)

darbuotojas1.dirbti()
```

```
Tomas Jurgaitis dirba
```

```python
darbuotojas1.dirbti(kartai=5, anonimiskai=True)
```

```
Darbuotojas dirba
Darbuotojas dirba
Darbuotojas dirba
Darbuotojas dirba
Darbuotojas dirba
```

## Kaip pakeisti objekto spausdinimą (__repr__/__str__ metodas):

```python
class Darbuotojas:
    def __init__(self, vardas, pavarde, ikainis):
        self.vardas = vardas
        self.pavarde = pavarde
        self.ikainis = ikainis
```

```python
darbuotojas1 = Darbuotojas("Tomas", "Jurgaitis", 20)
print(darbuotojas1)
```

```
<__main__.Darbuotojas object at 0x000002DD6458D670>
```

```python
class Darbuotojas:
    def __init__(self, vardas, pavarde, ikainis):
        self.vardas = vardas
        self.pavarde = pavarde
        self.ikainis = ikainis

    def __repr__(self):
        return f"Darbuotojas {self.vardas} {self.pavarde} ({self.ikainis})"
```

```python
darbuotojas1 = Darbuotojas("Tomas", "Jurgaitis", 20)
print(darbuotojas1)
```

```
Darbuotojas Tomas Jurgaitis (20)
```

## Kaip objektus sudėti į masyvą ir iš jo išimti:

```python
class Darbuotojas:
    def __init__(self, vardas, pavarde, ikainis):
        self.vardas = vardas
        self.pavarde = pavarde
        self.ikainis = ikainis

    def __repr__(self):
        return f"Darbuotojas {self.vardas} {self.pavarde} ({self.ikainis})"

darbuotojai = [Darbuotojas("Tomas", "Jurgaitis", 20), Darbuotojas("Donatas", "Noreika", 10), Darbuotojas("Laura", "Doveikaitė", 35)]

for darbuotojas in darbuotojai:
    print(darbuotojas)
```

```
Darbuotojas Tomas Jurgaitis (20)
Darbuotojas Donatas Noreika (10)
Darbuotojas Laura Doveikaitė (35)
```
## Kad nereikėtų taip kartotis:

```python
class Darbuotojas:
    def __init__(self, vardas, pavarde, ikainis):
        self.vardas = vardas
        self.pavarde = pavarde
        self.ikainis = ikainis

    def __repr__(self):
        return f"Darbuotojas {self.vardas} {self.pavarde} ({self.ikainis})"


darbuotojai = []

while True:
    veiksmas = int(input("1 - peržiūrėti\n2 - įvesti\n0 - išeiti\n"))
    match veiksmas:
        case 1:
            print(darbuotojai)
        case 2:
            vardas = input("Vardas: ")
            pavarde = input("Pavardė: ")
            ikainis = int(input("Įkainis: "))
            darbuotojas = Darbuotojas(vardas, pavarde, ikainis)
            darbuotojai.append(darbuotojas)
        case 0:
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

* Sukurti klasę Banko Sąskaita, kuri turėtų savybes savininkas ir balansas
* Taip pat turėtų metodus, kurie leistų įdėti pinigų, išimti pinigų ir parodyti balansą
* Inicijuoti šios klasės objektą su norimomis savybėmis ir paleisti jo metodus
* Papildomai: įgyvendinti bendravimą su programos vartotoju, kad jis pats galėtų pridėti/išimti pinigų, pažiūrėti balansą
* Papildomai: panaudoti pickle biblioteką, kad programos informacija nedingtų išjungus programą

## 3 užduotis:
* Perdaryti 1 užduotį taip, kad spausdinant sakinio objektą, spausdintų ne objekto adresą, o įvestą tekstą (parašyti __str__/__repr__ metodą)
* Perdaryti 2 užduotį taip, kad spausdinant datos objektą, spausdintų ne objekto adresą, o sąskaitos informaciją (parašyti __str__/__repr__ metodą)

[Atsakymai](https://github.com/DonatasNoreika/plankousruktwo/wiki/Atsakymai_7)