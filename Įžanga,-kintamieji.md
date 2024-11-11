# Kompiuterio paruošimas darbui su Python:

Reikės įsidiegti:
* Python 3.x (nesvarbu kuri, geriausia - naujausia) – [www.python.org](https://www.python.org/downloads/)

**Dėmesio!** Diegdami "Python", būtinai pažymėkite varnelę "Add Python 3.x to path"

* PyCharm Community (programa, kurioje rašysime kodą, galima naudoti ir kitą, pvz. VS Code) – https://www.jetbrains.com/pycharm/download/

**Dėmesio!** Parsisiųskite būtent Community versiją (jos nuoroda žemiau), o ne Professional (ši mokama, 30 dienų bandomoji).

pirmoji programa:

```python
print("Hello world!")

```

# Kintamieji

## Sveikieji skaičiai – Integer (int):
```python

a = 5
print(a)

# 5

a = 7
print(a)

# 7

a = 10
print(a)

# 10

a = a - 4
print(a)

# 6
```

## Skaičiai su kableliu – float:

```python
a = 8.56
b = 5
c = a + b
print(c)

# 13.56
```

```python
a = float(5)
print(a)

# 5.00
```

## Veiksmai su kintamaisiais:

```python
a = 5 + 2
print(a)
 
# 7

b = 5 - 2
print(b)
 
# 3

c = 5 * 2
print(c)
 
# 10

b = 5 / 2
print(b)
 
# 2.5
```

## Kintamųjų pavadinimų sudarymo taisyklės
Kintamųjų pavadinimai turi prasidėti raide arba pabraukimu, pvz:
- _vardas
- vardas

Likusioji kintamojo dalis gali būti sudaryta iš raidžių, skaičių ir pabraukimų:
- pirmas1
- antras_skaicius
- _e5786

Pavadinimuose svarbios didžiosios ir mažosios raidės:
 - *Vardas* ir *vardas* būtų skirtingi kintamieji.

Kintamaisiais negali būti python raktiniai žodžiai:

'False', 'None', 'True', 'and', 'as', 'assert', 'async', 'await', 'break', 'class', 'continue', 'def', 'del', 'elif', 'else', 'except', 'finally', 'for', 'from', 'global', 'if', 'import', 'in', 'is', 'lambda', 'nonlocal', 'not', 'or', 'pass', 'raise', 'return', 'try', 'while', 'with', 'yield'

Python kalboje sudurtinius kintamųjų pavadinimus priimta sudarinėti taip:

- first_block, vandens_temperatura

## Paprastesnis veiksmų atlikimas:

```python
a = 5
a += 2
print(a)

# 7

b = 12
b /= 3
print(b)

# 4.0
```

## Kėlimas laipsniu:

```python
a = 2 ** 2
print(a)

# 4

b = 5 ** 3
print(b)

# 125
```

## Sveikojo dalmens (floor division) ir liekanos (modulus) operatoriai:

```python
a = 32 / 6
print(a)

# 5.333333333333333

b = 32 // 6
print(b)

# 5

c = 32 % 6
print(c)

# 2
```

## Simbolių eilutės (String) tipas:

```python
zodis1 = "Labas "
print(zodis1)

# Labas

zodis2 = str("vakaras")
print(zodis2)

# vakaras

print(zodis1 + zodis2)

# Labas vakaras
```

## Nauja eilutė:

```python
print("Labas \nvakaras")

# Labas
# vakaras
```

## Veiksmai su simbolių eilėmis (String):

![](https://github.com/DonatasNoreika/python1lygis/blob/master/image.png)

```python
zodis = "Code Academy"

print(zodis[5])

# A

print(zodis[-2])

# m

print(zodis[5:12])

# Academy

print(zodis[5:])

# Academy

print(zodis[:4])

# Code

print(zodis[5:12:1])

# Academy

print(zodis[5::2])

# Aaey

print(zodis[::-1])

# ymedacA edoC

print(zodis.split())

# ['Code', 'Academy']

print(zodis.upper())

# CODE ACADEMY

print(zodis.replace('c', 'k'))

# Code Akademy

print(zodis.replace('Code', 'Music'))

# Music Academy
```

## Kaip patikrinti kintamojo tipą (funkcija type):

```python
sarasas = ["Vienas", "Du", "Trys"]
skaicius = 123
kablelis = 5.56
zodynas = {"Mantas": 20}
loginis = True
```

```python
print(type(sarasas))
print(type(skaicius))
print(type(kablelis))
print(type(zodynas))
print(type(loginis))

# <class 'list'>
# <class 'int'>
# <class 'float'>
# <class 'dict'>
# <class 'bool'>
```

***
# Užduotys
## 1 užduotis
Įsidiegti paskaitos pradžioje aprašytus Python ir PyCharm.

## 2 užduotis
Parašyti programą, kuri su eilute "Zen of Python" darytų šiuos
veiksmus:
* Atspausdintų paskutinį antro žodžio simbolį
* Atspausdintų pirmą trečio žodžio simbolį
* Atspausdintų tik pirmą žodį
* Atspausdintų tik paskutinį žodį
* Atspausdintų visą frazę atbulai
* Atskirtų žodžius ir juos atspausdintų
* Žodį "Python" pakeistų į "Programming" ir atspausdintų naują sakinį

Patarimas: naudoti string karpymo įrankius, funkcijas split(), replace()
## 3 užduotis
Programoje išbandyti daugiau string funkcijų:
* upper()
* casefold()
* capitalize()
* count()
* find()
* ir t.t.

Visas jas galite rasti čia:
https://www.w3schools.com/python/python_ref_string.asp

[Atsakymai](https://github.com/DonatasNoreika/plankousruktwo/wiki/atsakymai_1)
