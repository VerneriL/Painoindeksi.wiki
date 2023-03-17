# JavaScript Object Notation
JSON on menetelmä objektien ominaisuuksien tallentamiseen avain-arvo-pareina. JSON-objektit ovat teksti (merkkijonoja) ja ne voidaan tallentaa suoraan tekstitiedostoon joko yksittäisinä objekteina tai objekteista muodostuvana listana. JSON-tuki on Pythonin sisäänrakennettu kirjasto.

## Python sanakirjan tallennus JSON-muotoon

```python
jumppari = {'nimi': 'Erkki', 'Pituus': 171, 'Paino': 75.5}
json_jumppari = json.dumps(jumppari)
```

JSON-muotoon muuttaminen on perusteltua silloin, kun tiedot halutaan tallentaa tiedostoon. Tiedostoksi tallennettaessa käytetään metodia `JSON.dump(data, tiedosto)`, Jossa toisena parametrina on tiedosto, johon JSON-objekti (data) halutaan tallentaa. Tiedosto on valmisteltava ennen tallennusta kirjoittamista varten. Kirjoittamisen jälkeen tiedosto on muistettava sulkea, jotta sitä voidaan myöhemmin lukea uudelleen. Seuraavassa taulukossa on tiedoston käsittelyyn liittyvät tärkeimmät komennot:

| Komento tai parametri | Tarkoitus|
|--|--|
`open(tiedosto, mode)` | Avaa niemtyn tiedoston haluttuun tilaan (mode)
`file.close()` | Sulkee tiedoston file
`'r'` | Lukutila (read): tiedostoa voi vain lukea, mutta ei muokata
`'w'` | Kirjoitustila (write): tiedosto ylikirjoitetaan, vanhat tiedot häviävät
`'a'` | Lisäystila (append): tallennus tapahtuu teidoston loppuun, vanhat teidot säilyvät
`'x'` | Luontitila: luo uuden tiedoston, antaa virheen, jos ennestään olemassa

Edellisiin moodeihin voidaan vielä yhdistää `t`-tekstimuoto tai `b`-binäärimuoto. Tekstimuoto on oletus.

## Uuden tiedoston luominen
Perinteisestä tapaa noudattaen uusi tiedosto voidaan luoda seuraavasti:

```python
file_to_use = open('kuntoilijat.json', 'x')
file_to_use.close()
```

## Sanakirjan tallennus JSON-tiedostoksi
Perinteisellä tavalla toteutettu tallennus näyttää seuraavalta:

```python
file_to_use = open('kuntoilijat.json', 'w')
json.dump(jumppari, file_to_use)
file_to_use.close()
```

## JSON-tiedoston lukeminen takaisin sanakirjaksi

Perinteisellä tavalla toteutettuna lukuoperaatio on seuraava:

```python
with open('kuntoilijat.json', 'r') as file_to_use:
    data = json.load(file_to_use)
    print(data)
```

Seuraavassa esimerkissä on käytetty `with`-rakennetta, joka huolehtii automaattisesti tiedoston sulkemisesta ja muistin siistimisestä kirjoitusoperaation jälkeen:

```python
with open('kuntoilijat.json', 'a') as file_to_use:
    json.dump(jumppari_2, file_to_use)
```

## Useamman sanakirjan tallentaminen JSON-tiedostoksi
Sanakirjoista voi muodostaa listan. Listaa puolestaan voi käyttää pinona, josta saadaan ensimmäisenä sinne viimeeksi lisätty sanakirja. Luodaan rakenne esim. seuraavasti:

```python
jumppari_lista = []

jumppari = {'nimi': 'Erkki', 'Pituus': 171, 'Paino': 75.5}
jumppari_2 = {'nimi': 'Essi', 'Pituus': 165, 'Paino': 61.2}
jumppari_lista.append(jumppari)
jumppari_lista.append(jumppari_2)
print(jumppari_lista)

with open('kuntoilijat.json', 'w') as file_to_use:
    json.dump(jumppari_lista, file_to_use, indent=4)

with open('kuntoilijat.json', 'r') as file_to_use:
    read_data = json.load(file_to_use)
    last_data = read_data.pop()
    print(last_data)
```