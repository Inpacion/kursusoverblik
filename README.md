# Kursusoverblik for Dyrlæger

En enkel og overskuelig webapp, der samler kurser, kongresser og efteruddannelser for dyrlæger (og senere veterinærsygeplejersker).  
Formålet er at give ét samlet sted, hvor man hurtigt kan finde relevante events uden at skulle besøge hver udbyders hjemmeside.

---

## 🎯 MVP – Scope
- **Filtre**: Målgruppe, Type, Felt, Sprog, Land/region, Antal dage (min/max), Pris (max).
- **Funktioner**:
  - Listevisning af events (20 per side).
  - Sortering (nærmeste dato / pris lav→høj).
  - Fold-ud-kort med flere detaljer og link til udbyder.
  - Pagination (20 pr. side).
  - URL-parametre afspejler state (kan deles).
- **Indhold pr. eventkort**:
  - Titel, dato(er), sted/region, udbyder, pris (DKK).
  - Badges: Online / Ny / Gratis / Early bird.
  - Kort beskrivelse + CTA-link til udbyder.

---

## 📂 Struktur
kursusoverblik/
├── index.html
├── assets/
│ ├── styles.css
│ └── logo.svg
├── src/
│ ├── app.js
│ ├── render.js
│ ├── filters.js
│ └── pagination.js
├── data/
│ └── events.json
└── README.md


---

## 📊 Datamodel (MVP)
Hvert event i `data/events.json` har følgende felter:
```json
{
  "id": "1",
  "title": "Ortopædi – TPLO workshop",
  "provider": "VetEducation",
  "url": "https://veteducation.com/tplo",
  "start_date": "2025-10-01",
  "end_date": "2025-10-02",
  "type": "kursus",
  "field": ["ortopædi"],
  "audience": ["dyrlæge"],
  "language": "dansk",
  "format": "fysisk",
  "country": "Danmark",
  "region": "Hovedstaden",
  "city": "København",
  "price_dkk": 4500,
  "currency": "DKK",
  "description_short": "Intensiv workshop i TPLO kirurgi med hands-on øvelser.",
  "flags": {
    "is_new": true,
    "is_free": false,
    "early_bird_until": "2025-09-01"
  }
}

✅ Definition of Done

Min. 100 seed-events indlæst og vises korrekt.

Filtre kombineres korrekt (AND på tværs, OR indenfor samme filter).

Sortering virker stabilt.

Pagination 20/side.

URL afspejler state (kan deles).

Fold-ud-kort fungerer uden reload (ét åbent ad gangen).

Ansvarsfraskrivelse + kontaktsektion i footer.

Deployet offentligt med preview-link.

Lighthouse-score >90 i Performance, Accessibility, Best Practices og SEO.

🔎 QA-tjekliste

 Liste viser korrekt antal events pr. side

 Tom-tilstand viser besked: “Ingen resultater – fjern et filter”

 Filtre virker og kan nulstilles

 Fold-ud åbner/lukker ét kort ad gangen

 URL-parametre matcher state

 CTA-link åbner i nyt faneblad med rel=noopener

 Responsive layout fungerer på mobil og desktop

 Fokusmarkeringer synlige for tastaturbrugere

 Footer indeholder ansvarsfraskrivelse, kontakt og “Tilføj kursus”-vejledning

🚀 Deploy

Hosting: Vercel
 (statisk projekt).

Framework: none (ren HTML/CSS/JS).

Build command: ingen.

Output dir: /.

## ⚖️ Ansvarsfraskrivelse

Alle data er offentligt tilgængelige. Priser og datoer kan ændre sig – tjek altid hos udbyderens side for nyeste information.