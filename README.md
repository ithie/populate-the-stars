# Populate the Stars – Promo-Seite

Statische Seite zum Spiel ([../sol](../sol)). Kein Build, keine Cookies, kein Tracking. CSS, JavaScript und Schrift stehen inline im HTML, separat liegen nur Bilder.

Live: <https://www.populate-the-stars.com/> – Deploy per GitHub Actions bei jedem Push auf `main` ([deploy.yml](.github/workflows/deploy.yml)).

Weihnachtsmodus (wie auf der Label-Seite): `class="xmas"` am `<html>` von `index.html` schaltet Schneefall, Gruß, Schneekappen auf den Screenshots und die Mütze auf dem Label-Logo ein, in `legal.html` die Mütze auf dem Label-Logo. Nach der Saison die Klasse in beiden Dateien entfernen.

| Datei | Inhalt |
| --- | --- |
| `index.html` | Promo-Seite |
| `legal.html` | Impressum + Datenschutz, `?lang=de` · `en` · `fr` · `es` · `pt` · `pt-BR` (sonst Browsersprache) |
| `assets/` | Icon, App-Store-Badge, `og-image.jpg` (1200 × 630, Vorschau für Social Media) |
| `play/` | Das Spiel im Browser (`index.html`), erzeugt im Spiel-Ordner mit `npm run deploy:web` – nicht von Hand ändern |
| `screenshots/` | Originale für die Lightbox (aus `sol/screenshots/out-iphone/en`, 6,3″, verkleinert auf 1080 × 2348), `small/` Vorschauen: `sips --resampleWidth 400 -s format jpeg -s formatOptions 82 01-solar-system.jpg --out small/01-solar-system.jpg` |

## Generierte Teile

Aus dem Spiel erzeugt, nicht von Hand ändern. Im Spiel-Ordner:

```sh
npm run export:legal   # Rechtstexte → legal.html (legal-texts:begin/end)
npm run deploy:web     # das Spiel im Browser → play/index.html
```
