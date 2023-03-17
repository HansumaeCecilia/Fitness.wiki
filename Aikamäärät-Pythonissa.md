## Päivämäärät ja kellonajat

Python ei suoraan sisällä päivämäärä-kellonaika tietotyyppejä. Ne saa käyttöön Pyhtonin perusasennukseen kuuluvan kirjaston kautta.

```python
# Esimerkkejä päivämäärien, tiedostojen ja JSON-tiedostojen käytöstä

import datetime

# Päiväyksen muodostaminen

year = 2023
month = 3
day = 17

date = datetime.datetime(year, month, day)
print(date)

# Ajantasaisen päiväyksen ja kellonajan muodostaminen

just_now = datetime.datetime.now()
print(just_now)
```