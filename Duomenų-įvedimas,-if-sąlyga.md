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

# IF sąlyga:

Jeigu (IF) [sąlyga], tuomet [veiksmas]

```python
skaicius = float(input("Įveskite skaičių: "))

if skaicius > 0:
    print("Skaičius teigiamas")

if skaicius <= 0:
    print("Skaičius mažesnis arba lygus 0")

print("Programa baigta")
```

## Sąlyga ELSE (jei ne, tuomet):
```python
skaicius = float(input("Įveskite skaičių: "))

if skaicius > 0:
    print("Skaičius teigiamas")
else:
    print("Skaičius neigiamas arba lygus 0")

print("Programa baigta")
```

## Sąlyga ELIF (jei sąlyga netenkinama ir jei):
```python
skaicius = float(input("Įveskite skaičių: "))

if skaicius > 0:
    print("Skaičius teigiamas")
elif skaicius < 0:
    print("Skaičius neigiamas")
else:
    print("Skaičius lygus 0")

print("Programa baigta")
```

## IF'as IF'e:
```python
skaicius = float(input("Įveskite skaičių: "))

if skaicius % 2 == 0:
    print("Skaičius lyginis")
    if skaicius > 0:
        print("Skaičius teigiamas")
    else:
        print("Skaičius neigiamas arba 0")
else:
    print("Skaičius nelyginis")
print("Programa baigta")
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
Sukurti programą, kuri:
* Leistų vartotojui įvesti metus, kaip sveiką skaičių
* Atspausdintų „Keliamieji metai“, jei taip yra
* Atspausdintų „Nekeliamieji metai“, jei taip yra

[Atsakymai](https://github.com/DonatasNoreika/plankousruktwo/wiki/atsakymai_2)