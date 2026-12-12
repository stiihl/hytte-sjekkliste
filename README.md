# Hytte-sjekkliste

Mobilvennlig sjekkliste for ankomst og avreise på hytta. Gjestene åpner siden på telefonen og krysser av punkt for punkt.

## Slik virker den

- Én fil, `index.html`, uten rammeverk eller byggesteg.
- Ankomst og avreise har hver sin liste. Lenk direkte med `#ankomst` og `#avreise` (nyttig i QR-koder).
- Sommer og vinter har ulike punkter. Sesong velges øverst.
- Avkryssinger lagres i nettleseren til hver gjest (localStorage). Ingenting sendes noe sted.
- Punktene ligger i listen `ITEMS` øverst i scriptet i `index.html`.

## Endre innhold

- Nytt punkt: legg til en linje i `ITEMS` med unik `id`, `phase` (`ankomst`/`avreise`), `season` (`alle`/`sommer`/`vinter`), `group` og `text`.
- Bilde til et punkt: legg bildefilen i `bilder/` og sett `src` på punktet. Hold bildene små (ca. 800 px brede, under 150 kB).
- Kontaktinfo: fyll ut avsnittet «Hvis noe går galt» nederst i `index.html`.

## Publisering

Siden vises med GitHub Pages fra grenen `main`, mappen `/ (root)`.
Etter commit og push oppdateres siden etter noen minutter.

## Valg som er tatt

- Siden skal forbli én HTML-fil så lenge det går.
- Ikke legg sensitive opplysninger i repoet (adresse, kodelåskoder, nøkkelplassering). Repoet og siden er offentlige.
- Har vi flere hytter, får hver hytte egen kopi med egen lagringsnøkkel (`KEY` i scriptet), fordi alle sider på samme domene deler localStorage.
