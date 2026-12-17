# Pedagogisk mappe

[Åpne den pedagogiske mappen](https://mblystad.github.io/)

Dette er den nettbaserte versjonen av *Utviklingen av en underviser*, Magnus Helgheim Blystads pedagogiske mappe. Innholdet er på norsk.

## Åpne en lokal kopi

```sh
git clone https://github.com/mblystad/mblystad.github.io.git
cd mblystad.github.io
```

Åpne `index.html` i nettleseren. Siden har ingen byggetrinn eller pakker som må installeres. Stilark, funksjoner og illustrasjoner ligger i HTML-filen. Eksterne kildelenker krever nett.

Hvis du vil kjøre siden over HTTP, start en lokal server fra mappen:

```sh
python -m http.server --bind 127.0.0.1 8000
```

Åpne <http://127.0.0.1:8000/>. Sjekk at innholdslenkene går til riktig kapittel, at kapitlene kan åpnes, og at illustrasjonene vises.
