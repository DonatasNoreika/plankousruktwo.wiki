# Importavimai

# Importavimas iš standartinės Python bibliotekos
```python
import random

pasirinkimai = ["Istorija", "Fizika", "Medicina", "Informatika"]
pasirinktas_kursas = random.choice(pasirinkimai)
print(pasirinktas_kursas)

# Istorija
```

```python
import math

saknis = math.sqrt(9)
print(saknis)

# 3
```

```python
from datetime import date
import calendar

print(date.today())
print(calendar.isleap(2017))
print(calendar.isleap(2020))

# 2019-03-29
# False
# True
```

```python
import os

print(os.getcwd())

# C:\Users\Donoras\CodeAcademy\projektas
```

## Visi standartinės Python bibliotekos moduliai:

[https://docs.python.org/3/library/](https://docs.python.org/3/library/)

# Projekto per kelis failus pavyzdys:

## faile models/automobilis.py:
```python
from dataclasses import dataclass

@dataclass
class Automobilis:
    marke: str
    modelis: str
    metai: int

```

## faile models/elektromobilis.py:
```python
from dataclasses import dataclass
from models.automobilis import Automobilis

@dataclass
class Elektromobilis(Automobilis):
    marke: str
    modelis: str
    metai: int
    talpa: int

```

## faile garazas.py:

```python
from models.elektromobilis import Automobilis, Elektromobilis


class Garazas:
    def __init__(self):
        self.automobiliai = []

    def prideti_auto(self):
        marke = input("Markė: ")
        modelis = input("Modelis: ")
        metai = int(input("Metai: "))
        auto = Automobilis(marke, modelis, metai)
        self.automobiliai.append(auto)

    def prideti_elektromobili(self):
        marke = input("Markė: ")
        modelis = input("Modelis: ")
        metai = int(input("Metai: "))
        talpa = int(input("Baterijos talpa: "))
        auto = Elektromobilis(marke, modelis, metai, talpa)
        self.automobiliai.append(auto)

    def atvaizduoti_auto(self):
        for auto in self.automobiliai:
            print(auto)
```

## faile app.py:
```python
from garazas import Garazas

garazas = Garazas()

if __name__ == "__main__":
    while True:
        veiksmas = int(input("1 - įvesti automobilį\n2 - įvesti elektromobilį\n3 - peržiūrėti\n0 - išeiti\n"))
        match veiksmas:
            case 1:
                garazas.prideti_auto()
            case 2:
                garazas.prideti_elektromobili()
            case 3:
                garazas.atvaizduoti_auto()
            case 0:
                break

```

# EXE failų kūrimas

## Pyinstaller diegimas Windows sistemoje

Diegimas Windows komandinėje eilutėje cmd (Win, c, m, d, ENTER):

```cmd
C:\Users\Donoras\Desktop\Projektas>pip install pyinstaller
```

## Padarome EXE failą iš programos su konsole

```python
print("Sveikas, pasauli!")
```

## Atidarome cmd arba PyCharm terminalą:

Paleidžiame terminale:
```cmd
pyinstaller --onefile sveiki.py
```

Problema: dukart spragtelėjus, langas iškart užsidaro

Sprendimas:
```python
print("Sveikas, pasauli!")
input("Norėdami uždaryti spauskite ENTER")
```

# Užduotys

## 1 užduotis
Python faile padaryti šiuos veiksmus (atskirai, ne iškart):
1. Importuoti modulį datetime. Atsispausdinti šiandienos datą ir laiką kartu, tik datą (date.today()) bei tik laiką (.now().time()).
2. Iš modulio datetime importuoti klasę date. Atsispausdinti šiandienos datą.
3. Iš modulio datetime importuoti klasę date kaip data (as data). Atsispausdinti šiandienos datą.

## 2 užduotis
* Sukurti naują projektą mokymas
* Projekto kataloge sukurti katalogą models
* Kataloge models sukurti failą kursas.py
* Faile kursas.py sukurti objekto klasę Kursas, kuri turėtų savybes pavadinimas, destytojas, trukme, taip pat metodą destyti(), kuris spausdintų „Vyksta mokymas!“
* Kataloge models sukurti antrą failą python_kursas.py
* Faile python_kursas.py sukurti objekto klasę PythonKursas, kuri paveldėtų viską iš klasės Kursas, bei perrašytų metodą destyti() taip, kad jis spausdintų „Vyksta programavimas!“

* Pagrindiniame projekto kataloge sukurti failą main.py
* Faile main.py importuoti Kursas modulį (failą)
* Faile main.py importuoti PythonKursas modulį (failą)
* Faile main.py inicijuoti Kursas objektą su norimomis savybėmis
* Faile main.py inicijuoti PythonKursas objektą su norimomis savybėmis
* Paleisti abiejų objektų metodą destyti()

## 3 užduotis (papildoma)
* Perdaryti biudžeto programą per kelis failus (naujame projekte)
* Sukurti paleidžiamą failą (exe) iš šios biudžeto programos.

[Atsakymai](https://github.com/DonatasNoreika/plankousruktwo/wiki/Atsakymai_9)