## String formavimas, įterpiant kintamuosius:

```python
a = 5

zodis = "Labas"
dar_vienas = "Šitas žodis"

print("a lygu: " + str(a) + ", žodis: " + zodis + ", dar vienas žodis – " + dar_vienas)
```

## Geresnis variantas:

```python
print(f'a lygu: {a}, žodis: {zodis}, dar vienas žodis - {dar_vienas}')
```

## Veiksmai su skirtingais tipais (konvertavimas):

```python
d = "Žodis "
e = 5
print(d+e)

# TypeError: can only concatenate str (not "int") to str

e = str(e)
print(d+e)

# Žodis 5

a = "250"
b = 4
print(a * b)

# ???
```

# Duomenų įvedimas į programą:

String įvedimas:
```python
a = input("Įveskite pirmą žodį ")
b = input("Įveskite antrą žodį ")
print("Jūsų sakinys: ", a + b)

# Įveskite pirmą žodį Python
# Įveskite antrą žodį programavimas
# Jūsų sakinys: Python programavimas
```

Integer, Float įvedimas:
```python
a = int(input("Įveskite pirmą skaičių "))
b = int(input("Įveskite antrą skaičių "))
print("Jūsų skaičių suma: ", a + b)

# Įveskite pirmą skaičių 5
# Įveskite antrą skaičių 6
# Jūsų skaičių suma: 11

h = float(input("Įveskite skaičių "))
print(h)
```

# Loginiai operatoriai:

![](https://github.com/DonatasNoreika/python1lygis/blob/master/operatoriai.jpg)

# If sąlyga:

Jeigu (IF) [sąlyga], tuomet [veiksmas]

```python
if 5 > 0:
    print("5 yra daugiau už 0")
# 5 yra daugiau už 0
if 5 < 0:
    print("5 yra daugiau už 0")
print("Programa baigta")

# Programa baigta
```

```python
skaicius = 25
if skaicius < 100:
    print("1: Skaičius yra mažesnis už 100")
if skaicius > 10:
    print("2: Skaičius yra didesnis už 10")
if skaicius < 10:
    print("3: Skaičius yra mažesnis už 10")

# 1: Skaičius yra mažesnis už 100
# 2: Skaičius yra didesnis už 10

skaicius = 60
if skaicius < 70:
    print("Skaičius yra mažesnis už 70")
    if skaicius > 15:
        print("Skaičius yra tarp 15 ir 70")

# Skaičius yra mažesnis už 70
# Skaičius yra tarp 15 ir 70

skaicius = 10

# Skaičius yra mažesnis už 70
```

## Sąlyga ELSE (jei ne, tuomet):

```python
skaicius = 56
if skaicius == 50:
    print("1: Skaičius yra lygus 50")
else:
    print("2: Skaičius nelygus 50")

# 2: Skaičius nelygus 50
```

## Sąlyga ELIF (jei sąlyga netenkinama ir jei):
```python
skaicius = 0

if skaicius > 0:
    print("Teigiamas skaičius")
elif skaicius == 0:
    print("Nulis")
else:
    print("Neigiamas skaičius")

# Nulis
```


## Match bloko pavyzdys (if alternatyva):

```python
veiksmas = int(input("1 - įvesti darbuotoją\n2 - peržiūrėti darbuotojus\n3 - išeiti iš programos:\n"))

# if veiksmas == 1:
#     print("Darbuotojas įvestas")
# if veiksmas == 2:
#     print("Darbuotojų sąrašas atspausdintas")
# if veiksmas == 3:
#     print("Viso gero")

match veiksmas:
    case 1:
        print("Darbuotojas įvestas")
    case 2:
        print("Darbuotojų sąrašas atspausdintas")
    case 3:
        print("Viso gero")
    case _:
        print("Neteisingas pasirinkimas")
```

# Kodo komentavimas:

Komentuota eilutė (PyCharm programoje – CTRL+/):
```python
# Ši eilutė nebus vykdoma
```

Komentuota pastraipa (Doctrings):

```python
"""
Sveiki, draugai,
Ši pastraipa nebus vykdoma.
"""
```

***
# Užduotys
## 1 užduotis
Parašyti programą, kuri:
* Leistų įvesti skaičius a ir b (int arba float)
* Išvestų į ekraną „a mažesnis už b“, jei taip yra
* Išvestų į ekraną „a lygu b“, jei taip yra
* Išvestų į ekraną „a didesnis už b“, jei taip yra

Patarimas: naudoti if, elif, else sąlygas

## 2 užduotis
Parašyti programą, kuri:
* Leistų įvesti pirmą skaičių
* Leistų įvesti antrą skaičių
* Paklaustų, kokį matematinį veiksmą reiktų atliktų
* Atspausdintų rezultatą: pasirinktų skaičių suma, daugybą ar pan.

Patarimas: naudoti input(), if, print

## 3 užduotis
Parašyti programą, kuri:
* Leistų įvesti skaičių
* Išvesti į ekraną „Skaičius yra lyginis“, jei taip yra
* Išvesti į ekraną „Skaičius yra nelyginis“, jei taip yra
* Išvesti į ekraną „Skaičius dalinasi iš 3“, jei skaičius dalinasi iš trijų

Patarimas: naudoti input(), if, print, %