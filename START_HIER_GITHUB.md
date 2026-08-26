# Start hier – vollständige Anwendung auf GitHub Pages veröffentlichen

Diese ZIP enthält die komplette Anwendung einschließlich Quellcode, fertigem `dist`-Ordner und GitHub-Actions-Workflow.

## Neues Repository

1. Bei GitHub ein neues, leeres Repository anlegen.
2. Die ZIP entpacken.
3. **Den Inhalt des entpackten Hauptordners** in das Repository hochladen – nicht den Hauptordner als zusätzliche Unterebene.
4. Die Änderungen mit **Commit changes** speichern.
5. Unter **Settings → Pages → Build and deployment → Source** den Eintrag **GitHub Actions** auswählen.
6. Unter **Actions** warten, bis „GitHub Pages bereitstellen“ grün abgeschlossen ist.
7. Den dort angezeigten Link zur Website öffnen.

Der Workflow veröffentlicht den bereits fertigen Ordner `dist`. Auf GitHub muss daher kein `npm install` und kein Build ausgeführt werden.

## Vorhandenes Repository vollständig ersetzen

Den Inhalt dieser Version in das vorhandene Repository hochladen und gleichnamige Dateien ersetzen. Anschließend committen und unter **Actions** auf die erfolgreiche Veröffentlichung warten.

Nach einem Update die Website einmal hart neu laden:

- macOS: `Cmd + Umschalt + R`
- Windows/Linux: `Strg + F5`

## Datenschutz

Keine ausgefüllten Schülerlisten, Projekt-JSON-Dateien, PDF-Listen oder andere personenbezogene Daten in das Repository hochladen. Schülerdaten werden ausschließlich in der veröffentlichten Browseranwendung importiert und lokal verarbeitet.
