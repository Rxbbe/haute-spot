# Haute Spot website

```
haute-spot/
  index.html            Hoofdpagina
  videos.html           Pagina met foto's en video's
  assets/
    css/styles.css      Gedeelde opmaak
    js/script.js        Animaties en contactformulier (hoofdpagina)
    js/videos-page.js   Toont de foto's en video's
    data/videos.js      Lijst met foto's en video's (hier voeg je ze toe)
    img/logo.png        Logo uit de PDF (momenteel niet in gebruik)
```

Foto's en video's toevoegen: open `assets/data/videos.js` en voeg een regel toe. De uitleg staat bovenaan het bestand.

## Online zetten op Vercel

Het is een statische site, dus er is geen build nodig.

1. Zet de map `haute-spot` in een Git-repository (of gebruik `npx vercel` in deze map).
2. Maak in Vercel een nieuw project aan. Framework Preset: **Other**. Build Command en Output Directory leeg laten, Root Directory: de map met `index.html`.
3. Na het deployen krijg je een adres als `https://jouw-project.vercel.app`.

`vercel.json` zet tijdelijk `noindex` aan, zodat Google het vercel.app-adres niet indexeert.
Verwijder het `X-Robots-Tag`-blok zodra hautespot.be live gaat.

Daarna ook aanpassen op het nieuwe adres:
- Logo in de mailtemplates: vervang `https://hautespot.be/assets/img/logo.png` door `https://jouw-project.vercel.app/assets/img/logo.png`.

## Contactformulier

Het formulier verstuurt via [FormSubmit](https://formsubmit.co), zonder account, captcha of mailprogramma.
Het ontvangende adres staat in `action` van `<form id="form">` in `index.html`.
FormSubmit vraagt per adres én per website één keer om activatie: bij de eerste aanvraag vanaf een nieuw domein (preview, vercel.app, later hautespot.be) of naar een nieuw e-mailadres komt er een mail met een knop "Activate Form". Klik erop, daarna komt alles door.
