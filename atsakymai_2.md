# Užduotis 1

```python
a = float(input("Įveskite a: "))
b = float(input("Įveskite b: "))

if a < b:
    print("a mažesnis už b")

if a > b:
    print("a didesnis už b")

if a == b:
    print("a lygus b")
```

# Užduotis 2
```python
a = float(input("Įveskite a: "))
b = float(input("Įveskite b: "))

veiksmas = input("Veiksmas (+, -, /, *): ")

if veiksmas == "+":
    print(a + b)

if veiksmas == "-":
    print(a - b)

if veiksmas == "/":
    print(a / b)

if veiksmas == "*":
    print(a * b)
```

# Užduotis 3
```python
metai = int(input("Įveskite metus: "))

if metai % 400 == 0 or (metai % 4 == 0 and metai % 100 != 0):
    print("Keliamieji")
else:
    print("NEkeliamieji")
```