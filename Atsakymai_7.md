# Užduotis 1 (+3)
```python
class Sakinys:
    def __init__(self, tekstas: str):
        self.tekstas = tekstas

    def atbulai(self):
        return self.tekstas[::-1]

    def mazosiomis(self):
        return self.tekstas.lower()

    def didziosiomis(self):
        return self.tekstas.upper()

    def gauti_zodi(self, eiles_nr: int):
        return self.tekstas.split()[eiles_nr - 1]

    def skaiciuoti(self, ieskomas):
        return self.tekstas.count(ieskomas)

    def pakeisti(self, senas, naujas):
        return self.tekstas.replace(senas, naujas)

    def info(self):
        zodziai = len(self.tekstas.split())
        mazosios = sum(x.islower() for x in self.tekstas)
        didziosios = sum(x.isupper() for x in self.tekstas)
        skaiciai = sum(x.isdigit() for x in self.tekstas)
        print(f"Žodžių: {zodziai}, skaičių: {skaiciai}, didžiųjų: {didziosios}, mažųjų: {mazosios}")
        return zodziai, skaiciai, didziosios, mazosios

    def __str__(self):
        return self.tekstas


sakinys1 = Sakinys("Laba diena 101")

print(sakinys1.atbulai())
print(sakinys1.mazosiomis())
print(sakinys1.didziosiomis())
print(sakinys1.gauti_zodi(2))
print(sakinys1.skaiciuoti("a"))
print(sakinys1.pakeisti("diena", "naktis"))
sakinys1.info()

print(sakinys1)
```

# Užduotis 2 (+3)
```python
import datetime

class Sukaktis:
    def __init__(self, data_str: str):
        """
        Objektas saugo sukaktį
        :param data_str: data tokiu formatu "%Y-%m-%d %H:%M:%S"
        """
        self.data = datetime.datetime.strptime(data_str, "%Y-%m-%d %H:%M:%S")

    def kiek_praejo(self):
        skirtumas = datetime.datetime.today() - self.data
        print(f"Nuo {self.data} praėjo:")
        print(round(skirtumas.days // 365.25), "metų")
        print(round(skirtumas.days // 365.25 * 12), "mėnesių")
        print(round(skirtumas.days // 7), "savaičių")
        print(skirtumas.days, "dienų")
        print(round(skirtumas.total_seconds() / 60 / 60), "valandų")
        print(round(skirtumas.total_seconds() / 60), "minučių")
        print(round(skirtumas.total_seconds()), "sekundžių")

    def ar_keliamieji(self):
        return self.data.year % 400 == 0 or (self.data.year % 100 != 0 and self.data.year % 4 == 0)

    def atimti_dienu(self, dienos):
        return self.data - datetime.timedelta(days=dienos)

    def prideti_dienu(self, dienos):
        return self.data + datetime.timedelta(days=dienos)

    def __str__(self):
        return self.data.__str__()


sukaktis1 = Sukaktis("2000-01-01 12:12:12")

sukaktis1.kiek_praejo()
print(sukaktis1.ar_keliamieji())
print(sukaktis1.atimti_dienu(3))
print(sukaktis1.prideti_dienu(18))
print(sukaktis1)
```