# Užduotis 1
```python
import datetime

tekstas = """The Zen of Python, by Tim Peters

Beautiful is better than ugly.
Explicit is better than implicit.
Simple is better than complex.
Complex is better than complicated.
Flat is better than nested.
Sparse is better than dense.
Readability counts.
Special cases aren't special enough to break the rules.
Although practicality beats purity.
Errors should never pass silently.
Unless explicitly silenced.
In the face of ambiguity, refuse the temptation to guess.
There should be one-- and preferably only one --obvious way to do it.
Although that way may not be obvious at first unless you're Dutch.
Now is better than never.
Although never is often better than *right* now.
If the implementation is hard to explain, it's a bad idea.
If the implementation is easy to explain, it may be a good idea.
Namespaces are one honking great idea -- let's do more of those!"""

with open("tekstas.txt", 'w') as file:
    file.write(tekstas)

with open("tekstas.txt", 'r') as file:
    print(file.read())

with open("tekstas.txt", 'a') as file:
    file.write("\n" + str(datetime.datetime.today()))

naujas_tekstas = ""

with open("tekstas.txt", 'r') as file:
    for nr, eilute in enumerate(file, start=1):
        naujas_tekstas += f"{nr}. {eilute}"

with open("tekstas.txt", 'w') as file:
    file.write(naujas_tekstas)

with open("tekstas.txt", 'r') as file:
    senas_tekstas = file.read()

with open("tekstas.txt", 'w', encoding="UTF-8") as file:
    file.write(senas_tekstas.replace("Beautiful is better than ugly.", "Gražu yra geriau nei bjauru."))

with open("tekstas.txt", 'r', encoding="UTF-8") as file:
    print(file.read()[::-1])

with open("tekstas.txt", 'r', encoding="utf-8") as failas:
    print("".join(reversed(failas.read())))

with open("tekstas.txt", 'r', encoding="UTF-8") as r_file:
    with open("naujas_tekstas.txt", 'w', encoding="UTF-8") as w_file:
        w_file.write(r_file.read().upper())

with open("tekstas.txt", 'r', encoding="UTF-8") as file:
    senas_tekstas = file.read()
    didziosios = 0
    mazosios = 0
    skaiciai = 0
    for simbolis in senas_tekstas:
        if simbolis.isupper():
            didziosios += 1
        if simbolis.islower():
            mazosios += 1
        if simbolis.isdigit():
            skaiciai += 1
    zodziai = len(senas_tekstas.split())
    print(didziosios, mazosios, skaiciai, zodziai)
```

# Užduotis 2
```python
visas_tekstas = ""

while True:
    tekstas = input("Įveskite tekstą: ")
    if not tekstas:
        break
    visas_tekstas += tekstas + "\n"

failo_pavadinimas = input("Įveskite failo pavadinimą: ")

with open(f"{failo_pavadinimas}.txt", 'w', encoding="UTF-8") as file:
    file.write(visas_tekstas)
```

# Užduotis 3
```python
import pickle

try:
    with open("zurnalas.pkl", "rb") as file:
        zurnalas = pickle.load(file)
except FileNotFoundError:
    zurnalas = []

while True:
    veiksmas = int(input("1 - peržiūrėti\n2 - įvesti\n3 - balansas\n0 - išeiti\n"))
    if veiksmas == 1:
        print(zurnalas)
    if veiksmas == 2:
        suma = float(input("Įveskite pajamas/išlaidas (su - ženklu): "))
        zurnalas.append(suma)
        with open("zurnalas.pkl", 'wb') as file:
            pickle.dump(zurnalas, file)
    if veiksmas == 3:
        print("Balansas:", sum(zurnalas))
    if veiksmas == 0:
        print("Viso gero")
        break

```