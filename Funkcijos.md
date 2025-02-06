# Funkcijos

![](https://github.com/DonatasNoreika/python1lygis/blob/master/funkcijos_schema.png)

```python
def pasisveikinti():
    print("Sveikas, pasauli!")

pasisveikinti()
pasisveikinti()
pasisveikinti()

# Sveikas, pasauli!
# Sveikas, pasauli!
# Sveikas, pasauli!
```

## Funkcijos su argumentais:

```python
def pasisveikinti(vardas):
    print(f"Sveikas, {vardas}")

pasisveikinti("Tomas")
pasisveikinti("Jonas")
pasisveikinti("")

# Sveikas, Tomas
# Sveikas, Jonas
# Sveikas, 
```

```python
def kvadratas(skaicius):
    kvadratu = skaicius ** 2
    print(kvadratu)

kvadratas(2)
# 4
```

## Funkcijos su gražinama reikšme (return):

Funkcijos be return trūkumas:
```python
def kvadratu(skaicius):
    rezultatas = skaicius ** 2
    print(rezultatas)

kvadratu(3)
# 9

daugyba = kvadratu(3) * 2
print(daugyba)
# TypeError: unsupported operand type(s) for *: 'NoneType' and 'int'

print(kvadratu(3))
None
```

Su return:
```python
def kvadratu(skaicius):
    rezultatas = skaicius ** 2
    return rezultatas

daugyba = kvadratu(3) * 2
print(daugyba)
# 18
```

## Funkcijos su keliais argumentais:

```python
def skaiciu_suma(skaicius1, skaicius2, skaicius3):
    suma = skaicius1 + skaicius2
    daugyba = suma * skaicius3
    return daugyba

print(skaiciu_suma(2, 5, 20))
# 140
```

## Funkcijos su nebūtinais argumentais:

```python
def skaiciu_suma(skaicius1, skaicius2, skaicius3=1):
    rezultatas = (skaicius1 + skaicius2) * skaicius3
    return rezultatas


print(skaiciu_suma(2, 5, 4))
# 28

print(skaiciu_suma(2, 5))
# 7
```

```python
def skaiciu_suma(skaicius1=10, skaicius2=10, skaicius3=1):
    rezultatas = (skaicius1 + skaicius2) * skaicius3
    return rezultatas

print(skaiciu_suma())
print(skaiciu_suma(2))
print(skaiciu_suma(2, 5))
print(skaiciu_suma(2, 5, 4))

# 20
# 12
# 7
# 28
```

## Kaip priskirti konkretų argumentą (-us):

```python
def skaiciu_suma(skaicius1=10, skaicius2=10, skaicius3=1):
    rezultatas = (skaicius1 + skaicius2) * skaicius3
    return rezultatas

print(skaiciu_suma(skaicius3=3))
print(skaiciu_suma(skaicius1=20, skaicius3=3))

# 60
# 90
```

## Funkcijos su neribotais argumentais:

```python
def daug_kvadratu(*args):
    for skaicius in args:
        print(skaicius ** 2)


daug_kvadratu(4, 5, 7, 8, 9, 10)

# 16
# 25
# 49
# 64
# 81
# 100
```

```python
def spausdinti_reiksmes(**kwargs):
    for raktas, reiksme in kwargs.items():
        print(raktas, reiksme)


spausdinti_reiksmes(vardas="Tomas", pavarde="Rutkauskas", lytis="Vyras", amzius=29, daiktai=["Telefonas", "Ausinės", "Krepšys"])

# vardas Tomas
# pavarde Rutkauskas
# lytis Vyras
# amzius 29
# daiktai ['Telefonas', 'Ausinės', 'Krepšys']
```

## Funkcijos su įprastais ir neribotais argumentais:

```python
def spausdinti_reiksmes(vardas, pavarde, **kwargs):
    print(f"Vardas: {vardas}, Pavardė: {pavarde}")
    for raktas, reiksme in kwargs.items():
        print(raktas, reiksme)

spausdinti_reiksmes("Tomas", "Rutkauskas", lytis="Vyras", amzius=29, daiktai=["Telefonas", "Ausinės", "Krepšys"])

# Vardas: Tomas, Pavardė: Rutkauskas
# lytis Vyras
# amzius 29
# daiktai ['Telefonas', 'Ausinės', 'Krepšys']
```

```python
def spausdinti_reiksmes(skaicius1, skaicius2, *args):
    print("Skaičių suma: ", skaicius1 + skaicius2)
    for vienas in args:
        print(vienas)


spausdinti_reiksmes(5, 2, "Labas", 5.26)

# Skaičių suma:  7
# Labas
# 5.26
```

## Funkcijos komentavimas (Docstring)

```python
def funkcija(parametras1, parametras2):
    '''
    
    :param parametras1:
    :param parametras2:
    :return:
    '''
    return
```

```python
def funkcija(parametras1, parametras2):
    '''
    Ši funkcija visiškai nieko nedaro
    :param parametras1: Nereikalingas parametras
    :param parametras2: Dar vienas nereikalingas
    parametras
    :return: Nieko negražina
    '''
    return
```

# Užduotys
Sukurkite ir išsibandykite funkcijas, kurios:
1. Gražinti trijų paduotų skaičių sumą.
2. Gražintų paduoto sąrašo iš skaičių, sumą.
3. Atspausdintų didžiausią iš kelių paduotų skaičių (panaudojant *args).
4. Gražintų paduotą stringą atbulai.
5. Atspausdintų, kiek paduotame stringe yra žodžių, didžiųjų ir mažųjų raidžių, skaičių.
6. Gražintų sąrašą tik su nepasikartojančiais paduoto sąrašo elementais (pvz., jei masyve yra trys 5-tai, turi likti vienas 5-tas).
7. Gražintų, ar paduotas skaičius yra pirminis.
8. Išrikiuotų paduoto stringo žodžius nuo paskutinio iki pirmojo
9. Gražina, ar paduoti metai yra keliamieji, ar ne.
10. Atspausdina, kiek nuo paduotos sukakties praėjo metų, mėnesių, dienų, valandų, minučių, sekundžių.

[Atsakymai](https://github.com/DonatasNoreika/plankousruktwo/wiki/Atsakymai_6)