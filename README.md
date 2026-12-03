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

## Kjør som container

For en egen server, for eksempel Gigahost, følger prosjektet også med en liten Nginx-container:

```bash
docker build -t vedoy-server-manager .
docker run -d --name vedoy-server-manager --restart unless-stopped -p 8080:80 vedoy-server-manager
```

Sett en HTTPS-reverse-proxy foran port `8080` og pek domenets DNS-post mot serverens offentlige IP-adresse.

## Status

Dette er en UI-prototype med lokale demo-data. Den inneholder ikke kundekontoer, betalingsflyt, database, SSH-tilkobling eller faktisk VPS-provisjonering ennå.

## Lisens

Lisensiert under [Apache License 2.0](LICENSE).
