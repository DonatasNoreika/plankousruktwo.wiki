# Užduotys
```python
import datetime

def skaiciu_suma(a, b, c):
    return a + b + c

print(skaiciu_suma(5, 2, 3))
print(skaiciu_suma(8, 1, 4))


def saraso_suma(sarasas):
    return sum(sarasas)

masyvas = [5, 6, 7, 6, 2, 1]

print(saraso_suma(masyvas))

def didziausias_skaicius(*args):
    didziausias = args[0]
    for skaicius in args:
        if skaicius > didziausias:
            didziausias = skaicius
    print("Didžiausias:", didziausias)

def didziausias_skaicius(*args):
    print("Didžiausias:", max(args))


didziausias_skaicius(-45, -2, -6, -9, -6, -46, -22)


def atbulai(stringas: str) -> str:
    return stringas[::-1]

print(atbulai("Code Academy"))

def info(sakinys):
    zodziai = len(sakinys.split())
    mazosios = 0
    didziosios = 0
    skaiciai = 0
    for simbolis in sakinys:
        if simbolis.isdigit():
            skaiciai += 1
        if simbolis.isupper():
            didziosios += 1
        if simbolis.islower():
            mazosios += 1
    print(f"Žodžių: {zodziai}, skaičių: {skaiciai}, didžiųjų: {didziosios}, mažųjų: {mazosios}")

def info(sakinys):
    zodziai = len(sakinys.split())
    mazosios = sum(x.islower() for x in sakinys)
    didziosios = sum(x.isupper() for x in sakinys)
    skaiciai = sum(x.isdigit() for x in sakinys)
    # print(f"Žodžių: {zodziai}, skaičių: {skaiciai}, didžiųjų: {didziosios}, mažųjų: {mazosios}")
    return zodziai, skaiciai, didziosios, mazosios

print(info("Code Academy 101"))

def unikalus_sarasas(sarasas):
    unikalus_masyvas = []
    for elementas in sarasas:
        if not elementas in unikalus_masyvas:
            unikalus_masyvas.append(elementas)
    return unikalus_masyvas

def unikalus_sarasas(sarasas):
    return list(set(sarasas))

print(unikalus_sarasas([5, 3, 5, 2, 6, 7, "Tomas", True, "Domas", "Tomas", 7]))

def ar_pirminis(tikrinamas):
    if tikrinamas == 2:
        return True
    for skaicius in range(2, tikrinamas):
        if tikrinamas % skaicius == 0:
            return False
    return True

print(ar_pirminis(6))
print(ar_pirminis(11))
print(ar_pirminis(1))

def nuo_pabaigos(sakinys):
    return " ".join(sakinys.split()[::-1])

print(nuo_pabaigos("Python programavimo kalba naudinga pradedantiesiems"))

def ar_keliamieji(metai):
    return metai % 400 == 0 or (metai % 100 != 0 and metai % 4 == 0)

print(ar_keliamieji(2000))
print(ar_keliamieji(2200))
print(ar_keliamieji(1996))
print(ar_keliamieji(1993))

def kiek_praejo(data_str: str):
    data = datetime.datetime.strptime(data_str, "%Y-%m-%d")
    skirtumas = datetime.datetime.today() - data
    print(round(skirtumas.days // 365.25), "metų")
    print(round(skirtumas.days // 365.25 * 12), "mėnesių")
    print(round(skirtumas.days // 7), "savaičių")
    print(skirtumas.days, "dienų")
    print(round(skirtumas.total_seconds() / 60 / 60), "valandų")
    print(round(skirtumas.total_seconds() / 60), "minučių")
    print(round(skirtumas.total_seconds()), "sekundžių")

kiek_praejo("2000-01-01")
```