# Užduotis 1
```python
# import datetime
#
# print(datetime.datetime.today())
# print(datetime.date.today())
# print(datetime.datetime.today().time())

# from datetime import date
#
# print(date.today())

from datetime import date as data

print(data.today())
```

# Užduotis 2
faile models/kursas.py:
```python
from dataclasses import dataclass

@dataclass
class Kursas:
    pavadinimas: str
    destytojas: str
    trukme: int

    def destyti(self):
        print("Vyksta mokymas!")
```

faile models/python_kursas.py:
```python
from models.kursas import Kursas


class PythonKursas(Kursas):
    def destyti(self):
        print("Vyksta programavimas!")
  
```

faile main.py:
```python
from models.kursas import Kursas
from models.python_kursas import PythonKursas

kursas1 = Kursas("Fizika", "Romas", 100)
kursas2 = PythonKursas("Python pagrindai", "Donatas", 50)

kursas1.destyti()
kursas2.destyti()
```