# Rollenbuch

Eine statische Seite, die deine MyWhoosh-Fahrten auswertet: Leistungsverlauf nach Zonen, Trainingsumfang, Leistungskurve, Fitness und Ermüdung. Kein Build, kein eigener Server.

## Einrichten mit automatischem Abruf

1. Neues Repository anlegen (Branch `main`) und `index.html`, `sync.mjs` und `README.md` hochladen.
2. **Settings > Pages**: bei „Source“ **GitHub Actions** wählen.
3. **Settings > Secrets and variables > Actions**: drei Repository Secrets anlegen.

   | Name | Inhalt |
   |---|---|
   | `MYWHOOSH_EMAIL` | deine MyWhoosh-E-Mail |
   | `MYWHOOSH_PASSWORT` | dein MyWhoosh-Passwort |
   | `SEITEN_PASSWORT` | ein neues, langes Passwort (mindestens 12 Zeichen), das die Fahrten verschlüsselt |

4. **Add file > Create new file**, als Namen `.github/workflows/abruf.yml` eintippen, den Inhalt von `abruf.yml` einfügen und speichern. Damit startet der erste Abruf.
5. Wenn der Lauf unter **Actions** grün ist, die Seite unter `https://DEIN-NAME.github.io/REPO-NAME/` öffnen und einmal pro Gerät das `SEITEN_PASSWORT` eingeben.

Danach läuft der Abruf täglich am späten Abend. Sofort abrufen: **Actions > Abruf > Run workflow**, danach die Seite neu laden. Pro Lauf kommen höchstens 300 Fahrten, der Rest folgt beim nächsten.

### Gut zu wissen

- Die Schnittstelle von MyWhoosh ist nicht offiziell dokumentiert und kann sich jederzeit ändern. Prüfe selbst, ob die Nutzungsbedingungen den Abruf erlauben. Der Import von Hand geht unabhängig davon.
- Die verschlüsselten Dateien sind öffentlich abrufbar. Ihr Schutz hängt an der Länge von `SEITEN_PASSWORT`. Anzahl und Zeitpunkt der Uploads bleiben sichtbar.
- Neues `SEITEN_PASSWORT`: Secret ändern und Workflow starten, dann wird alles neu geladen. Ältere Fassungen bleiben im Git-Verlauf.
- GitHub schaltet Zeitpläne in öffentlichen Repositories nach 60 Tagen ohne Aktivität ab. Unter **Actions** lassen sie sich wieder einschalten.

## Fahrten von Hand importieren

Fahrten in MyWhoosh unter „Activities“ herunterladen und auf die Seite ziehen. Gelesen werden FIT, GPX und TCX. Schon vorhandene Fahrten werden übersprungen. So importierte Fahrten liegen nur in deinem Browser.

In den Einstellungen gibt es eine Sicherung (`daten.json`). Sie ist **unverschlüsselt**: Legst du sie ins Repository, lädt die Seite sie automatisch, aber auch jeder andere kann sie abrufen.

## Wie gerechnet wird

- **FTP:** aus den Einstellungen, sonst 95 % der besten 20 Minuten. Gilt für alle Fahrten.
- **NP:** 30-Sekunden-Mittel, vierte Potenz. **IF** = NP / FTP. **TSS** = Stunden × IF² × 100.
- **Fitness / Ermüdung:** gewichteter TSS über 42 / 7 Tage. **Form:** Differenz der Werte vom Vortag.
- **Pausen** über 10 Sekunden werden herausgerechnet.
