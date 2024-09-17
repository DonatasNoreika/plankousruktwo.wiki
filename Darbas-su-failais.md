# Tekstinių failų kūrimas ir nuskaitymas

Kaip sukurti tekstinį failą:
(jei failo nėra, bus sukurtas naujas, jei yra - bus įrašoma jame)

```python
with open("failas.txt", 'w') as failas:
    failas.write("Sveikas, pasauli!")
```
> Sveikas, pasauli!

arba (kitas būdas, kurio geriau nenaudoti):

```python
failas = open("failas.txt", 'w')
failas.write("Sveikas, pasauli!")
failas.close()
```

Kaip nuskaityti tekstą iš failo:

```python
with open("failas.txt", 'r') as failas:
    print(failas.read())

# Sveikas, pasauli!
```

Kaip į failą įrašyti lietuviškus rašmenis:
```python
with open("failas.txt", 'w') as failas:
    failas.write("Čia yra pirmas failo sakinys")

# UnicodeEncodeError: 'charmap' codec can't encode character '\u010c' in position 0: character maps to <undefined>
```

Sprendimas:
```python
with open("failas.txt", 'w', encoding="utf-8") as failas:
    failas.write("Čia yra pirmas failo sakinys")
```
> Čia yra pirmas failo sakinys

Kaip nuskaityti failą su lietuviškais rašmenimis:

```python
with open("failas.txt", 'r') as failas:
    print(failas.read())
```
> ÄŒia yra pirmas failo sakinys

```python
with open("failas.txt", 'r', encoding="utf-8") as failas:
    print(failas.read())
```
> Čia yra pirmas failo sakinys

Kaip pridėti, o ne perrašyti failo eilutę:

Problema:

```python
with open("failas.txt", 'w', encoding="utf-8") as failas:
    failas.write("Čia yra pirmas sakinys \n")

with open("failas.txt", 'w', encoding="utf-8") as failas:
    failas.write("Čia yra antras sakinys \n")
```
> Čia yra antras sakinys

Sprendimas:

```python
with open("failas.txt", 'a', encoding="utf-8") as failas:
    failas.write("Čia yra pirmas sakinys \n")

with open("failas.txt", 'a', encoding="utf-8") as failas:
    failas.write("Čia yra antras sakinys \n")
```
> Čia yra pirmas sakinys

> Čia yra antras sakinys

Kaip perrašyti tekstą norimoje vietoje:

```python
with open("failas.txt", 'w', encoding="utf-8") as failas:
    failas.write("Test")
    failas.write("Test")
```
> TestTest

```python
with open("failas.txt", 'w', encoding="utf-8") as failas:
    failas.write("Test")
    failas.seek(0)
    failas.write("BE")
```
> BEst

Kaip nuskaityti failą po vieną eilutę:

```
Čia yra pirmas sakinys
Čia yra antras sakinys
Čia yra trečias sakinys
Čia yra ketvirtas sakinys
Čia yra penktas sakinys
Čia yra šeštas sakinys
Čia yra septintas sakinys
Čia yra aštuntas sakinys
Čia yra devintas sakinys
Čia yra dešimtas sakinys
```

```python
with open("failas.txt", 'r', encoding="utf-8") as failas:
    print(failas.readline())
    print(failas.readline())
    print(failas.readline())

# Čia yra pirmas sakinys
# Čia yra antras sakinys
# Čia yra trečias sakinys
```

arba:

```python
with open("failas.txt", 'r', encoding="utf-8") as failas:
    print(failas.readlines())

# ['Čia yra pirmas sakinys \n', 'Čia yra antras sakinys \n', 'Čia
# yra trečias sakinys \n', 'Čia yra ketvirtas sakinys \n', 'Čia yra
# penktas sakinys \n', 'Čia yra šeštas sakinys \n', 'Čia yra septintas
# sakinys \n', 'Čia yra aštuntas sakinys \n', 'Čia yra devintas sakinys \
# n', 'Čia yra dešimtas sakinys \n']
```

Iteravimas per failo eilutes:

```python
with open("failas.txt", 'r', encoding="utf-8") as failas:
    for eilute in failas:
        print(eilute)

# Čia yra pirmas sakinys

# Čia yra antras sakinys

# Čia yra trečias sakinys

# Čia yra ketvirtas sakinys
```

kad nebūtų tarpų tarp eilučių:

```python
with open("failas.txt", 'r', encoding="utf-8") as failas:
    for eilute in failas:
        print(eilute, end="")

# Čia yra pirmas sakinys
# Čia yra antras sakinys
# Čia yra trečias sakinys
# Čia yra ketvirtas sakinys
# Čia yra penktas sakinys
# Čia yra šeštas sakinys
# Čia yra septintas sakinys
# .............
```

Kaip nuskaityti ribotą kiekį duomenų:

```python
with open("failas.txt", 'r', encoding="utf-8") as failas:
    print(failas.read(100))

# Čia yra pirmas sakinys
# Čia yra antras sakinys
# Čia yra trečias sakinys
# Čia yra ketvirtas sakinys

print(failas.read(100))

# Čia yra penktas sakinys
# Čia yra šeštas sakinys
# Čia yra septintas sakinys
# Čia yra aštuntas sakinys

print(failas.read(100))

# Čia yra devintas sakinys
# Čia yra dešimtas sakinys
```

Darbas su dviem failais (teksto kopijavimas iš vieno į kitą):
```python
with open("failas.txt", 'r') as r_failas:
    with open("failo_kopija.txt", 'w') as w_failas:
        for r_eilute in r_failas:
            w_failas.write("!" + r_eilute)
```
(gauname tekstinio failo kopiją)

# Kaip į failą išsaugoti kintamuosius/objektus
(modulis pickle)

## Išsaugome kintamąjį

Įrašymas:
```python
import pickle

a = 1024

with open("a.pkl", "wb") as pickle_out:
    pickle.dump(a, pickle_out)
```

Nuskaitymas:
```python
import pickle

with open("a.pkl", "rb") as pickle_in:
    naujas_a = pickle.load(pickle_in)

print(naujas_a)

# 1024
```

## Išsaugome masyvą:

Įrašymas:
```python
import pickle

zodynas = {1:"Pirmas", 2:"Antras", 3:"Trečias"}

with open("zodynas.pkl", "wb") as pickle_out:
    pickle.dump(zodynas, pickle_out)
```

Nuskaitymas:
```python
import pickle

with open("zodynas.pkl", "rb") as pickle_in:
    naujas_zodynas = pickle.load(pickle_in)

print(naujas_zodynas)

# {1: 'Pirmas', 2: 'Antras', 3: 'Trečias'}
```

Pavyzdys su vardų sąrašu:

```python
import pickle

while True:
    veiksmas = int(input("Pasirinkite: 1 - peržiūrėti, 2 - įrašyti, 3 - išeiti"))
    if veiksmas == 1:
        try:
            with open("zmones.pkl", 'rb') as file:
                print(pickle.load(file))
        except:
            print("Neįrašyta žmonių vardų")
    if veiksmas == 2:
        try:
            with open("zmones.pkl", 'rb') as file:
                zmones = pickle.load(file)
        except:
            zmones = []
        vardas = input("Įveskite naują vardą: ")
        zmones.append(vardas)
        with open("zmones.pkl", 'wb') as file:
            pickle.dump(zmones, file)
    if veiksmas == 3:
        print("Viso gero")
        break
```
# Užduotys

## 1 užduotis

Parašyti kodą, kuri:s
1. Sukurtų failą „Tekstas.txt“ su pilnu tekstu, gauto python kode paleidus „import this“.
2. Atspausdintų tekstą iš sukurto failo
3. Paskutinėje sukurto failo eilutėje pridėtų šiandienos datą ir laiką
4. Sunumeruotų teksto eilutes (kiekvienos pradžioje pridėtų skaičių).
5. Sukurtame faile eilutę "Beautiful is better than ugly." pakeistų į "Gražu yra geriau nei bjauru."
6. Atspausdintų visą failo tekstą atbulai
7. Atspausdintų, kiek failo tekste yra žodžių, skaičių, didžiųjų ir mažųjų raidžių
8. Nukopijuotų visą sukurto failą tekstą į naują failą, tik DIDŽIOSIOMIS RAIDĖMIS

Patarimai:
* Naudoti from datetime import datetime, datetime.today()
* Kintamajam priskirti sakinį, kuriuo bus operuojama, eilutėmis
* Kai kur galima panaudoti funkcijas iš praeitų pamokų

Galima panaudoti 4 užduotyje:

```python
sarasas = ["Vienas", "Du", "Trys"]

for numeris, zodis in enumerate(sarasas, 1):
    print(numeris, zodis)

# 1
# Vienas
# 2
# Du
# 3
# Trys
```

## 2 užduotis
Sukurti programą, kuri:
* Leistų vartotojui įvesti norimą eilučių kiekį
* Leistų vartotojui įrašyti norimą kuriamo failo pavadinimą
* Įrašytų įvestą tekstą atskiromis eilutėmis į failą

Patarimai:
* Sukurti while ciklą, kuris užsibaigtų tik įvedus vartotojui tuščią eilutę (nuspaudus ENTER)

## 3 užduotis
Sukurti minibiudžeto programą, kuri:
* Leistų vartotojui įvesti pajamas arba išlaidas (su "-" ženklu)
* Pajamas ir išlaidas saugotų sąraše, o sąrašą pickle faile (uždarius programą, įvesti duomenys nedingtų)
* Atvaizduotų jau įvestas pajamas ir išlaidas
* Atvaizduotų įvestų pajamų ir išlaidų balansą (sudėtų visas pajamas ir išlaidas)

Patarimas:
* import pickle