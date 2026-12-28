# mindvault-web

Website der Android-App MindVault: Landingpage (`index.html`), Impressum und
Datenschutzerklärung. Ohne Cookies und ohne Inhalte von fremden Servern. Die Landingpage
hat ein kleines Skript für die Sprachumschaltung.

## Vor der Veröffentlichung der App ersetzen

| Platzhalter | Bedeutung | Datei |
|---|---|---|
| `[NAME]` | Vor- und Nachname oder Firma (bei Firma auch Rechtsform und Vertretung) | `impressum.html`, `datenschutz.html` |
| `[ANSCHRIFT]` | ladungsfähige Anschrift, kein Postfach | `impressum.html`, `datenschutz.html` |
| `[E-MAIL]` | Kontaktadresse | `impressum.html`, `datenschutz.html` |
| `[TELEFON]` | Telefonnummer oder anderer schneller Kontaktweg | `impressum.html` |
| `[UST-IDNR]` | nur falls vorhanden, sonst den ganzen Abschnitt löschen | `impressum.html` |
| `[STAND]` | Datum der Datenschutzerklärung | `datenschutz.html` |

In `datenschutz.html` kommen die Platzhalter je einmal auf Deutsch und auf Englisch vor.
Nach dem Ersetzen auch das `<span class="fill">` um den Wert entfernen.

Alle übrigen Platzhalter finden:

```bash
grep -n 'class="fill"' *.html
```

Die Texte sind eine Vorlage und keine Rechtsberatung. Bei Handelsregistereintrag,
erlaubnispflichtiger Tätigkeit, Wirtschafts-Identifikationsnummer oder redaktionellen
Inhalten fehlen Angaben im Impressum.
