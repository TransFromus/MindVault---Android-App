# mindvault-web

Website der Android-App MindVault: alles in `index.html`.
Impressum und Datenschutzerklärung sind Pop-ups (`#impressum`, `#datenschutz`, auf Englisch
`#privacy-policy`). Ohne Cookies und ohne Inhalte von fremden Servern. Eigene Skripte gibt
es für Sprachumschaltung, Pop-ups, Fortschrittsbalken und den Start der Animationen.

## Animationen

- Das Aussehen steht im CSS, das Skript am Ende der Datei legt nur fest, wann etwas startet.
- Das CSS beschreibt immer den fertigen Zustand, die `@keyframes` nur den Weg dorthin. Ohne
  JavaScript und bei der Systemeinstellung „Bewegung reduzieren“ ist die Seite deshalb vollständig.
- Die Verzögerung eines Elements steht direkt am Element: `style="--t:300"` (Millisekunden).
- Nur `transform` und `opacity` bewegen, sonst ruckelt es beim Scrollen.

## Abschnitt „Erweiterung“

- Name, Funktionen und Preis stammen aus der App. Die englischen Texte stehen im HTML, die
  deutschen in der Tabelle `DE` im Skript. Ändert sich der Preis, `x-price` an beiden Stellen anpassen.
- Sobald man in der App kaufen kann, „Coming soon“ und „Demnächst“ (`x-soon`) ersetzen oder löschen.
- Filmtitel und Plakate sind erfunden. Die Plakate liegen als kleine WebP-Bilder in der Datei, weil
  sie als Vektorgrafik beim ersten Anzeigen geruckelt haben.

## Vor der Veröffentlichung der App ersetzen

| Platzhalter | Bedeutung | Datei |
|---|---|---|
| `[NAME]` | Vor- und Nachname oder Firma (bei Firma auch Rechtsform und Vertretung) | `index.html` |
| `[ANSCHRIFT]` | ladungsfähige Anschrift, kein Postfach | `index.html` |
| `[E-MAIL]` | Kontaktadresse | `index.html` |
| `[TELEFON]` | Telefonnummer oder anderer schneller Kontaktweg | `index.html` |
| `[UST-IDNR]` | nur falls vorhanden, sonst den ganzen Abschnitt löschen | `index.html` |
| `[STAND]` | Datum der Datenschutzerklärung | `index.html` |

In `index.html` kommen die Platzhalter je einmal auf Deutsch und auf Englisch vor.
Nach dem Ersetzen auch das `<span class="fill">` um den Wert entfernen.

Alle übrigen Platzhalter finden:

```bash
grep -n 'class="fill"' index.html
```

Die Texte sind eine Vorlage und keine Rechtsberatung. Bei Handelsregistereintrag,
erlaubnispflichtiger Tätigkeit, Wirtschafts-Identifikationsnummer oder redaktionellen
Inhalten fehlen Angaben im Impressum.
