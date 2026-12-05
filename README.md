# Polyweg indeling

Een meubelplanner op de plattegronden van het huis: begane grond, 1e verdieping en 2e verdieping, elk in een eigen tabblad.

**Openen:** https://casperdijkvan-lgtm.github.io/polyweg-indeling/

## Wat kun je ermee

- Meubels toevoegen met je eigen maten, als rechthoek, L-vorm (breedte, diepte en dikte van de benen) of rond (diameter).
- Slepen om te verplaatsen, de blauwe bolletjes om de maat te veranderen, het bolletje erboven om te draaien.
- Elk meubel hoort bij een type: **Marcel** (blauw), **Gordel** (groen) of **Molen** (oranje). Kies bovenaan voor wie nieuwe meubels zijn; wissel het type van een meubel in het paneel of in de actiebalk.
- Naam, maat en draaiing aanpassen in het paneel; dupliceren, verwijderen of naar een andere verdieping verplaatsen.
- Vergrendelen: met het slotje rechtsboven op de plattegrond zet je de meubels vast, zodat ze niet per ongeluk verschuiven (geldt alleen op je eigen apparaat).
- Meten: sleep een lijn over de plattegrond. Klopt de schaal niet precies, vul dan de echte maat in en de schaal past zich aan.
- Iedereen mag wijzigen, live: iedereen die de site open heeft werkt in dezelfde indeling en ziet wijzigingen meteen (via Firebase Realtime Database, zie `config.js` en `database.rules.json`). Zonder verbinding werkt de app lokaal in je browser.
- **Afbeelding opslaan** bewaart de huidige verdieping als PNG.

## Bestanden

- `index.html` — de hele app
- `plattegronden/` — de drie plattegronden (begane grond, 1e verdieping, 2e verdieping)

De maten op de plattegronden zijn indicatief.
