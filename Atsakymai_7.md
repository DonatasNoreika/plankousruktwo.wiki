# Užduotis 1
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

# Užduotis 2
```python
class BankoSaskaita:
    def __init__(self, savininkas):
        self.savininkas = savininkas
        self.balansas = 0

    def prideti_pajamu(self, suma):
        self.balansas += suma

    def prideti_islaidu(self, suma):
        self.balansas -= suma

saskaita = BankoSaskaita("Domantas")

while True:
    choice = int(input("1 - pridėti, 2 - išimti, 3 - balansas, 0 - išeiti: "))
    match choice:
        case 1:
            suma = abs(int(input("Suma: ")))
            saskaita.prideti_pajamu(suma)
        case 2:
            suma = abs(int(input("Suma: ")))
            saskaita.prideti_islaidu(suma)
        case 3:
            print(saskaita.balansas)
        case 0:
            break
```

## Su pickle:

```python
import pickle

class BankoSaskaita:
    def __init__(self, savininkas):
        self.savininkas = savininkas
        self.balansas = self.nuskaityti_is_failo()

    def prideti_pinigu(self, suma):
        self.balansas += abs(suma)
        self.irasyti_i_faila()

    def isimti_pinigu(self, suma):
        self.balansas -= abs(suma)
        self.irasyti_i_faila()

    def nuskaityti_is_failo(self):
        try:
            with open("balansas.pkl", 'rb') as file:
                balansas = pickle.load(file)
        except FileNotFoundError:
            balansas = 0
        return balansas

    def irasyti_i_faila(self):
        with open("balansas.pkl", 'wb') as file:
            pickle.dump(self.balansas, file)


saskaita = BankoSaskaita("Vardenis")

while True:
    veiksmas = int(input("1 - balansas, 2 - pridėti, 3 - išimti, 0 - išeiti: "))
    match veiksmas:
        case 1:
            print(saskaita.balansas)
        case 2:
            suma = int(input("Pajamų suma: "))
            saskaita.prideti_pinigu(suma)
        case 3:
            suma = int(input("Išlaidų suma: "))
            saskaita.isimti_pinigu(suma)
        case 0:
            break
```