# Užduotis 1
```python
suma = 0

while True:
    skaicius = float(input("Įveskite skaičių: "))
    if not skaicius > 0:
        break
    suma += skaicius

print(suma)
```

# Užduotis 2
```python
zodziai = []

while True:
    zodis = input("Įveskite žodį: ")
    if not zodis:
        break
    zodziai.append(zodis)

counter = 1

for zodis in zodziai:
    print(counter, zodis, len(zodis))
    counter += 1
```

# Užduotis 3
```python
import random

skaiciai = []

for x in range(3):
    skaicius = random.randint(1, 6)
    skaiciai.append(skaicius)

print(skaiciai)
if 5 in skaiciai:
    print("Pralaimėjai")
else:
    print("Laimėjai")
```