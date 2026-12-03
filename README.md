# Vedøy Server Manager

Et åpent frontend-utgangspunkt for et kontrollpanel der kunder kan se servere, VPS-abonnementer, tilganger og revisjonslogg.

![Vedøy Server Manager](https://vedoy-server-manager.vercel.app)

## Live demo

Demoen er publisert på [vedoy-server-manager.vercel.app](https://vedoy-server-manager.vercel.app).

## Kjør lokalt

Dette er en statisk webapp uten avhengigheter. Åpne `index.html` direkte i nettleseren, eller start en enkel lokal server:

```bash
npx serve .
```

## Publisering på Vercel

1. Importer repositoryet i Vercel.
2. Velg **Other** som rammeverk.
3. Bruk prosjektroten som rotmappe og la byggkommandoen stå tom.
4. Distribuer. Hver push til hovedgrenen publiserer produksjonsversjonen.

## Status

Dette er en UI-prototype med lokale demo-data. Den inneholder ikke kundekontoer, betalingsflyt, database, SSH-tilkobling eller faktisk VPS-provisjonering ennå.

## Lisens

Lisensiert under [Apache License 2.0](LICENSE).
