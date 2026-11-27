# slimmermetregelgeving.github.io

Onze publieke website, gebouwd met [Jekyll](https://jekyllrb.com) en het thema
[Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/).
Elke push naar `main` publiceert de site automatisch (zie `.github/workflows/pages.yml`).

## Een artikel schrijven

1. Maak in `_posts/` een bestand met de naam `JJJJ-MM-DD-korte-titel.md`.
   Het deel na de datum wordt de URL: `2026-12-01-regels-in-klare-taal.md` → `/regels-in-klare-taal/`.
   Gebruik kleine letters, cijfers en streepjes.
2. Begin het bestand met deze kop (front matter):

   ```yaml
   ---
   title: "Titel van het artikel"
   date: 2026-12-01
   author: Hayo
   categories:
     - "klare taal"
   tags:
     - "AI"
   header:
     teaser: /assets/images/2026-12-01-afbeelding.png
   ---
   ```

   - `author`: een sleutel uit `_data/authors.yml` (Slimmer, Reindert, Art, Hayo, Marco, Mariette, Rani).
   - `categories`: een of meer van: eigen materiaal, grip op data, innovatie en recht, klare taal,
     legops, opinie, responsible ai, selectie, signalering, wendbaar wetgeven (kleine letters).
   - `tags` en `header` zijn optioneel.
3. Schrijf de tekst eronder in [Markdown](https://www.markdownguide.org/basic-syntax/).
4. Afbeeldingen en pdf's zet je in `assets/images/`, met de datum ervoor.
   Je gebruikt ze zo: `![Omschrijving](/assets/images/2026-12-01-afbeelding.png)`.
5. Een YouTube-video plaats je met de embed-code van YouTube (`<iframe ...>`).
   Scripts, formulieren en `onclick`-achtige attributen worden door de controle geweigerd.

Nog niet klaar? Zet het bestand in `_drafts/` (zonder datum in de naam). Concepten worden niet gepubliceerd.

## Publiceren

**Via de GitHub-website (geen installatie nodig)**

1. Open de map `_posts` op GitHub → *Add file* → *Create new file* (of *Upload files* voor afbeeldingen).
2. Kies onderaan *Create a new branch … and start a pull request* → *Propose changes*.
3. In de pull request bouwt GitHub de site ter controle. Groen vinkje = in orde.
4. Een collega bekijkt het artikel en kiest *Merge*. Een paar minuten later staat het online.

**Via git op je eigen computer**

```bash
git switch -c artikel/korte-titel
# bestand toevoegen in _posts/ (en eventueel assets/images/)
git add _posts/2026-12-01-korte-titel.md
git commit -m "Artikel: korte titel"
git push -u origin artikel/korte-titel
# daarna een pull request openen op GitHub
```

## Lokaal bekijken

Vereist Ruby 3.3 (zie `.ruby-version`).

```bash
bundle install
bundle exec jekyll serve --drafts
```

De site staat dan op http://localhost:4000. Ook concepten uit `_drafts/` zijn zichtbaar.
