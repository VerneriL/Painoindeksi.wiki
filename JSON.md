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