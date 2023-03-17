## JavaScript Object Notation

JSON on menetelmä objektien ominaisuuksien tallentamiseen avain-arvopareina. JSON-objektit ovat tekstimuotoisia (merkkijonoja) ja ne voidaan tallentaa suoraan tekstitiedostoon joko yksittäisinä tai objekteista muodostuvina listana. JSON-tuki on Pythonin sisäänrakennettu kirjasto.

## Python-sanakirjan tallennus JSON-muotoon

```python
# Määritellään Python-sanakirja
jumppari = {'nimi': 'Erkki', 'Pituus': 171, 'Paino': 75.5}

# Luodaan JSON-merkkijono (objekti)
json_jumppari = json.dumps(jumppari)
print(jumppari)
```

JSON-muotoon muuttaminen on perusteltua silloin, kun tiedot halutaan tallentaa tiedostoon. Tiedostoksi tallennettaessa käytetään metodia `json.dump(data, tiedosto)`, jossa toisena parametrina on tiedosto, johon JSON-objekti (data) halutaan tallentaa. Tiedosto on valmisteltava ennen tallennusta kirjoittamista varten. Kirjoittamisen jälkeen tiedosto on muistettava sulkea, jotta sitä voidaan myöhemmin lukea uudelleen. Seuraavassa taulukossa on tiedoston käsittelyyn liittyvät tärkeimmät komennot:

| Komento tai parametri | Tarkoitus |
|---|---|
`open(file, mode)` | Avaa nimetyn tiedoston (file) haluttuun tilaan (mode)
`file.close()` | Sulkee tiedoston (file)
`'r'` | Lukutila (mode = read): tiedostoa voi vain lukea, ei muokata
`'w'` | Kirjoitustila (write): tiedosto ylikirjoitetaan, vanhat tiedot häviää
`'a'` | Lisäystila (append): tallennus tapahtuu tiedoston loppuun, vanhat tiedot säilyvät
`'x'` | Luontitila (create): luo uuden tiedoston, antaa virheen, jos ennestään olemassa

Edellisiin moodeihin voidaan vielä yhdistää `t`-tekstimuoto tai `b`-binäärimuoto. Tekstimuoto on oletus.

## Uuden tiedoston luominen

Perinteistä tapaa noudattaen uusi tiedosto voidaan luoda seuraavasti:

```python
# Luodaan tiedosto
file_to_use = open('kuntoilijat.json', 'x')
file_to_use.close() # Muista aina sulkea tiedosto operaation jälkeen
```

## Sanakirjan tallennus JSON-tiedostoksi

Perinteisellä tavalla toteutettu tallennus näyttää seuraavalta:

```python
# Kirjoitetaan tiedostoon JSON-objekti
file_to_use = open('kuntoilijat.json','w')
json.dump(jumppari, file_to_use) # Muutetaan sanakirja JSON-muotoon ja tallennetaan
file_to_use.close() # Suljetaan tiedosto
```

## JSON-tiedoston lukeminen takaisin sanakirjaksi

Perinteisellä tavalla toteutettu lukuoperaatio on seuraava:

```python
# Luetaan JSON-objekti tiedostosta
file_to_use = open('kuntoilijat.json', 'r')
data = json.load(file_to_use)
file_to_use.close()
print(data)
```

## Tiedostoon lisääminen with-rakenteen avulla
Seuraavassa esimerkissä on käytetty with-rakennetta, joka huolehtii automaattisesti tiedoston sulkemisesta ja muistin siistimisestä kirjoitusoperaation jälkeen:

```python
# Lisätään toinen JSON-objekti tiedoston loppuun
with open('kuntoilijat.json', 'a') as file_to_use:
    json.dump(jumppari2, file_to_use)
```

## Useamman sanakirjan tallennus JSON-tiedostoksi
Sanakirjoista voi muodostaa listan. Listaa puolestaan voi käyttää pinona, josta saadaan ensimmäisen sinne viimeksi lisätty sanakirja.

```python
# Luodaan tyhjä lista pinon perustaksi
jumppari_lista = []

# Määritellään Python-sanakirja
jumppari = {'nimi': 'Erkki', 'Pituus': 171, 'Paino': 75.5}
jumppari2 = {'nimi': 'Essi', 'Pituus': 165, 'Paino': 61.2}

# Lisätään jumpparit listaan
jumppari_lista.append(jumppari)
jumppari_lista.append(jumppari2)

# Avataan tiedosto kirjoitustilaan ja tallennetaan lista
with open('kuntoilijat.json', 'w') as file_to_use:
    json.dump(jumppari_lista, file_to_use)

# Avataan tiedosto lukutilaan
with open('kuntoilijat.json', 'r') as file_to_use:
    read_data = json.load(file_to_use)
    last_data = read_data.pop()
    print(last_data)
```

:bulb Jos haluaa tehdä JSON-objektilistasta helposti luettavan, voi lisätä sarkauksen dump-komentoon: `json.dump(jumppari_lista, file_to_use, indent=4)`, jolloin saadaan 4 välilyönnin mittainen sisennys.

```json
[
    {
        "nimi": "Erkki",
        "Pituus": 171,
        "Paino": 75.5
    },
    {
        "nimi": "Aapo",
        "Pituus": 180,
        "Paino": 74.5
    }
]
```