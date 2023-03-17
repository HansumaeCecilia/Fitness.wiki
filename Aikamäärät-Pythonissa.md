## Päivämäärät ja kellonajat

Python ei suoraan sisällä päivämäärä-kellonaika tietotyyppejä. Ne saa käyttöön Pyhtonin perusasennukseen kuuluvan kirjaston kautta.

```python
# Esimerkkejä päivämäärien, tiedostojen ja JSON-tiedostojen käytöstä

import datetime
`` 

```python
## Päiväyksen muodostaminen

year = 2023
month = 3
day = 17

date = datetime.datetime(year, month, day)
print(date)
```

```python
## Ajantasaisen päiväyksen ja kellonajan muodostaminen

just_now = datetime.datetime.now()
print(just_now)
```

```python
## Aikaero päiväyksien välillä (ajantasaisen ajan mukaan)

difference = just_now - date
print(difference)
```

```python
## Aikaero päiväyksien välillä (erikseen valitut päivämäärät)

def datediff(d1, d2):
    d1 = datetime.datetime.strptime(d1, "%Y-%m-%d")
    d2 = datetime.datetime.strptime(d2, "%Y-%m-%d")
    difference = abs((d2 - d1).days)
    return difference

ero = datediff('2023-03-17', '2023-01-20')
print(ero)

def timediff(t1, t2):
    t1 = datetime.datetime.strptime(t1, "%H:%M:%S")
    t2 = datetime.datetime.strptime(t2, "%H:%M:%S")
    seconds = abs((t2 - t1).seconds) # Vain sekunnit ja mikrosekunnit on tuettu timedeltassa
    hours = seconds / 3600
    return hours

kesto = timediff('10:00:00', '14:30:00')
print(kesto)
```

Päivämäärien muotoilussa ja käsittelyssä käytettävät muotoilumerkit [löytyvät täältä](https://www.w3schools.com/python/python_datetime.asp)