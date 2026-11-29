# grav-plugin-agff-datenexplorer

**Zweck:** bettet den Datenexplorer Graswachstum (Ausgabe von agff-app-grassgrowth) ohne iframe in Grav ein und stellt Kurzlinks
bereit. Auf graswachstum.ch/werkzeuge/datenexplorer. Repo öffentlich, Lizenz MIT. Es gelten die Regeln für Grav-Projekte in
`~/git/CLAUDE.md`.

**Einstiegspunkte**
- `datenexplorer.php` Plugin, Marke `[datenexplorer]`, Kurzlink-Routen; `classes/Kurzlinks.php`
- `assets/datenexplorer.js`, `.css` Lader, Drehen, Neuladen nach 12 h
- `datenexplorer.yaml` (`quelle`, `einbettung`, `kurz_origins`, `kurz_ziele`); `languages.yaml`

**Befehle** (kein Build, keine Tests im Repo)
- `~/git/agff-familie/werkzeuge/plugins_holen.sh datenexplorer`, dann in agff-familie committen → dev automatisch
- live: `~/git/agff-familie/werkzeuge/deploy.sh` nur nach Martins Ja

**Abhängigkeiten:** liest `Datenexplorer_einbettung.json`, `Datenexplorer_kurz.json` und `lib/` von apps.graswachstum.ch/growth/
(braucht CORS); Kurzlinks in `../datenexplorer-daten/kurzlinks.json` auf dem Server.

**Fallstricke**
- `quelle` ist im Standard leer und steht in `user/config` der Website (nicht in git)
- `kurz_ziele` muss zur Adresse der Seite passen (früher /growth, heute /werkzeuge/datenexplorer)
- Setzt `window.GW_DATENEXPLORER_BASIS` und `GW_DATENEXPLORER_EINGEBETTET`: die R-App hängt davon ab
- Öffentliches Repo: keine Zugangs- oder Personendaten
