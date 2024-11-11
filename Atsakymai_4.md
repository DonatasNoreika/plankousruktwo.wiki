# Užduotis 1
```python
import datetime

print(datetime.datetime.today())

print(datetime.datetime.today() - datetime.timedelta(days=5))

print(datetime.datetime.today() + datetime.timedelta(hours=8))

print(datetime.datetime.today().strftime("%Y %m %d, %H:%M:%S"))
```

# Užduotis 2
```python
import datetime

ivesta_data = input('Įveskite datą: ')
data = datetime.datetime.strptime(ivesta_data, "%Y-%m-%d %H:%M:%S")

skirtumas = datetime.datetime.today() - data

print(round(skirtumas.days // 365.25), "metų")
print(round(skirtumas.days // 365.25 * 12), "mėnesių")
print(round(skirtumas.days // 7), "savaičių")
print(skirtumas.days, "dienų")
print(round(skirtumas.total_seconds() / 60 / 60), "valandų")
print(round(skirtumas.total_seconds() / 60), "minučių")
print(round(skirtumas.total_seconds()), "sekundžių")
```

# Užduotis 3
```python
import datetime

while True:
    try:
        metai = int(input('Įveskite metus: '))
        menuo = int(input('Įveskite mėnesį: '))
        diena = int(input('Įveskite dieną: '))
        data = datetime.datetime(metai, menuo, diena)
        break
    except ValueError as err:
        print("Klaidingai įvesta data.", err)

skirtumas = datetime.datetime.today() - data

print(round(skirtumas.days // 365.25), "metų")
print(round(skirtumas.days // 365.25 * 12), "mėnesių")
print(round(skirtumas.days // 7), "savaičių")
print(skirtumas.days, "dienų")
print(round(skirtumas.total_seconds() / 60 / 60), "valandų")
print(round(skirtumas.total_seconds() / 60), "minučių")
print(round(skirtumas.total_seconds()), "sekundžių")
```