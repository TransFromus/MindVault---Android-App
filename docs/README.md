# mindvault-web

Website der Android-App MindVault: alles in `index.html`.
Impressum und Datenschutzerklärung sind Pop-ups (`#impressum`, `#datenschutz`, auf Englisch
`#privacy-policy`). Ohne Cookies und ohne Inhalte von fremden Servern. Die Landingpage
hat ein kleines Skript für die Sprachumschaltung.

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
