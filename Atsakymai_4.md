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

alternatyva su papildoma biblioteka:

pip install pendulum

```python
import pendulum

while True:
    try:
        year = int(input("Metai: "))
        month = int(input("Mėnuo: "))
        day = int(input("Diena: "))
        hour = int(input("Valandos: "))
        minute = int(input("Minutės: "))
        second = int(input("Sekundės: "))
        data = pendulum.datetime(year, month, day, hour, minute, second)
        break
    except ValueError as err:
        print("Neteisingai įvesta data:", err)

diff = data.diff(pendulum.today())

print("Years:", diff.in_years())
print("Months:", diff.in_months())   # total months
print("Weeks:", diff.in_weeks())     # total weeks
print("Days:", diff.in_days())       # total days
print("Hours:", diff.in_hours())       # total hours
print("Minutes:", diff.in_minutes())       # total minutes
print("Seconds:", diff.in_seconds())       # total seconds

```