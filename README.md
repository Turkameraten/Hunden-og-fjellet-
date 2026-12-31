# Hunden og Fjellet

Et 2D-hoppespill med terrieren Tasky. Hopp eller rull inn i katter og kråker, samle bein og fullfør banene.

Spillet er én frittstående HTML-fil (`index.html`). Bilder, lyd og skrift er innebygd, så det virker uten nett etter at siden er lastet.

## Spille

Åpne siden i nettleseren, eller besøk GitHub Pages-adressen når den er satt opp (se under).

**Kontroller**

| Handling | Tastatur | Spillkontroller | Berøring |
| --- | --- | --- | --- |
| Løp | piltaster | venstre spak | ◀ ▶ |
| Hopp | (se spillet) | ✕ | Hopp |
| Rull | (se spillet) | □ | Rull |
| Pause | | Options | |

Fall fra tretoppen koster et delliv. To treff koster et liv og sender deg til siste sjekkpunkt. Alle beina på en bane, eller ordet TASKY, gir et ekstraliv.

**Minispill i spillet:** Hundetreneren, Dråpen, Kvistknekken, skyvepuslespillet og beintennis. Arkade-modus har egen toppliste, lagret lokalt i nettleseren.

## Kjør lokalt

Ingen byggesteg trengs. Åpne `index.html` direkte i nettleseren, eller start en enkel lokal server:

```bash
python3 -m http.server 8000
```

Gå så til `http://localhost:8000`.

## Publiser med GitHub Pages

1. Opprett et nytt repository på GitHub, for eksempel `hunden-og-fjellet`.
2. Last opp innholdet i denne mappen og push til branchen `main`:
   ```bash
   git init
   git add .
   git commit -m "Første versjon"
   git branch -M main
   git remote add origin https://github.com/<brukernavn>/hunden-og-fjellet.git
   git push -u origin main
   ```
3. Gå til **Settings → Pages** i repositoryet og sett **Build and deployment → Source** til **GitHub Actions**.
4. Workflowen `.github/workflows/pages.yml` publiserer siden ved hver push til `main`. Adressen står under **Actions** etter at kjøringen er ferdig, og er normalt `https://<brukernavn>.github.io/hunden-og-fjellet/`.

## Struktur

```
.
├── index.html                    Hele spillet (HTML, CSS, JavaScript og bilder)
├── README.md                     Denne filen
├── .gitignore
├── .nojekyll                     Hindrer at GitHub Pages behandler mappen med Jekyll
└── .github/workflows/pages.yml   Publiserer til GitHub Pages
```

Spillkoden ligger i `index.html`. Filen er stor (ca. 16 MB) fordi bildene er innebygd som base64. Hvis du vil redigere grafikk eller lyd, kan det være lurt å flytte dem over i egne filer først.

## Lisens

Ikke valgt ennå. Legg til en `LICENSE`-fil når du har bestemt deg (for eksempel via **Add file → Create new file → LICENSE** på GitHub).
