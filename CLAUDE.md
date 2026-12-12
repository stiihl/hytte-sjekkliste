# Hytte-sjekkliste

Statisk nettside (én fil, `index.html`) med sjekkliste for ankomst og avreise på en hytte. Brukes på mobil av gjester.

## Regler

- Hold alt i `index.html`. Ikke innfør rammeverk, pakkebehandler eller byggesteg uten at jeg ber om det.
- All tekst på siden skal være på norsk (bokmål), kort og direkte.
- Mobil først. Store trykkflater, lesbar i lys og mørk modus.
- Bilder ligger i `bilder/`. Komprimer til ca. 800 px bredde og under 150 kB før de legges inn.
- Punktene ligger i `ITEMS`. Behold unike `id`-er. Å endre en `id` nullstiller avkryssingen for gjester.
- Avkryssinger lagres i localStorage under `KEY`. Bruk egen `KEY` per hytte.
- Repoet er offentlig. Skriv aldri inn adresse, koder, telefonnumre eller nøkkelplassering uten at jeg ber om det.

## Arbeidsmåte

- Test endringer ved å åpne `index.html` i nettleseren, helst i mobilvisning.
- Lag små commits med korte norske meldinger.
- Ikke push uten at jeg ber om det.
