# Užduotis 1
```python
class Automobilis:
    def __init__(self, metai, modelis, kuras):
        self.metai = metai
        self.modelis = modelis
        self.kuras = kuras
        print(self.metai, self.modelis, self.kuras)

    def vaziuoti(self):
        print("Važiuoja")

    def stoveti(self):
        print("Priparkuota")

    def papildyti(self):
        print("Degalai įpilti")


class Elektromobilis(Automobilis):
    def papildyti(self):
        print("Baterija įkrauta")

    def vaziuoti_autonomiskai(self):
        print("Važiuoja autonomiškai")


automobilis1 = Automobilis(2005, "Honda CRV", "benzinas")
automobilis2 = Elektromobilis(2023, "Tesla Model S", "elektra")

automobilis1.vaziuoti()
automobilis1.stoveti()
automobilis1.papildyti()

automobilis2.vaziuoti()
automobilis2.stoveti()
automobilis2.papildyti()
automobilis2.vaziuoti_autonomiskai()
```

# Užduotis 2
```python
import datetime

class Darbuotojas:
    def __init__(self, vardas, ikainis, dirba_nuo):
        self.vardas = vardas
        self.ikainis = ikainis
        self.dirba_nuo = datetime.datetime.strptime(dirba_nuo, "%Y-%m-%d")

    def _nudirbta_dienu(self):
        return (datetime.datetime.today() - self.dirba_nuo).days

    def paskaiciuoti_atlyginima(self):
        return self._nudirbta_dienu() * self.ikainis * 8


class NormalusDarbuotojas(Darbuotojas):
    def _nudirbta_dienu(self):
        return round(super()._nudirbta_dienu() / 7 * 5)


darbuotojas1 = Darbuotojas("Rokas", 30, "2000-01-01")
darbuotojas2 = NormalusDarbuotojas("Tomas", 30, "2000-01-01")

print(darbuotojas1.paskaiciuoti_atlyginima())
print(darbuotojas2.paskaiciuoti_atlyginima())
```