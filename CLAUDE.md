# Hinweise für Claude

**Erster Schritt bei jeder Änderung** (Regel des Nutzers vom 2.1.2027): die Prüfliste durchgehen – `docs/pruefliste.md` im Repo
peBs-ha-assistent. Sind alle festen Regeln in dieser Karte enthalten und richtig umgesetzt, und stimmen die Hilfetexte hinter dem
Fragezeichen noch? Was fehlt oder falsch ist, gleich mit ändern und ihm danach sagen. Schnellprüfung (zeigt nur Abweichungen):
`python werkzeuge/karten_pruefen.py <Repo-Ordner>` im Repo peBs-ha-assistent.

## Versionsnummern und Releases

- Umbenannt am 28.12.2026: Das Repo hieß bis dahin `peBs-Rahmenkarte-mit--berschrift`. GitHub leitet alte Adressen weiter; der Marketplace
  behält in Home Assistant Ordner, Domain und Karten-Adresse unverändert – dort heißt also nichts neu.
- Jede Änderung an `peBs-rahmen-card.js` bekommt eine neue Versionsnummer `x.y.z`: Fehlerbehebung → z, neue Funktion → y, große Umstellung → x.
- Die Nummer steht hier:
  - `peBs-rahmen-card.js` (`VERSION`)
- Nach dem Push auf `main` legt die Action „Release“ (`.github/workflows/release.yml`) Tag und GitHub-Release mit dieser Nummer an (ohne „v“, z. B. `1.4.0`). Die Commit-Texte seit dem letzten Release werden zu den Release-Notes, die Home Assistant im Update-Dialog zeigt – deshalb als Betreff „x.y.z: Was ist neu“ und darunter kurz auf Deutsch, was sich ändert.
- Ohne neue Nummer gibt es kein Release, und der Marketplace in Home Assistant bietet kein Update an; die Action schlägt dann fehl. Tags und Releases nicht von Hand anlegen oder verschieben.
- In Home Assistant installieren: warten, bis GitHub das Release in der Liste zeigt (`gh api repos/bryce2071/peBs-ha-rahmenkarte-mit-ueberschrift/releases --jq '.[0].tag_name'` ergibt `x.y.z`, ohne gültiges `gh` geht auch `git ls-remote --tags https://github.com/bryce2071/peBs-ha-rahmenkarte-mit-ueberschrift`; das dauert manchmal einige Minuten, vorher sieht es der Marketplace nicht), dann im Marketplace `update_information` und `download` für dieses Repo, danach die App bzw. den Browser neu laden.

## Wie die Karte arbeitet

- Der Kopf ist eine Kopie von `.kopf` / `.titelzeile` / `.titel` aus der Familienaufgaben-Karte (`custom_components/familienaufgaben/frontend/familienaufgaben-karte.js` im Repo `peBs-ha-familienaufgaben`): Polster 12 px oben, 16 px links, Zeile mindestens 36 px hoch (dort bestimmt der 36-px-Zahnradknopf die Höhe), Icon 24 px in `--primary-color`, Lücke 8 px, Titel 20 px / 500, bis 480 px Breite 18 px. Unten 0 statt 4 px, weil hier keine Zahlen-Chips folgen. Ändert sich der Kopf dort, hier nachziehen.
- Seit 1.1.0 einstellbar: `titel_groesse` (px, 8–72, auch "22px") und `titel_staerke` (100–900 oder leicht/normal/mittel/halbfett/fett). `_kopfSetzen` schreibt sie nur bei Abweichung vom Standard (20 / 500) als Variablen an `.kopf`: `--pebs-rahmen-titel`, `--pebs-rahmen-titel-schmal` (× 0,9, gilt bis 480 px), `--pebs-rahmen-icon` (× 1,2) und `--pebs-rahmen-staerke`. Das CSS fällt ohne sie auf 20 px / 18 px / 24 px / 500 zurück, also genau den Familienaufgaben-Kopf. Ungültige Werte gelten als Standard.
- Der Editor schreibt Standardwerte nicht ins YAML und speichert Zahlen (nicht Text). Die Stärken-Auswahl bietet 300/400/500/700; eine andere Stärke aus dem YAML (z. B. 600) hängt `_schema` als zusätzliche Option an.
- Die innere Karte entsteht über `window.loadCardHelpers().createCardElement(karte)`. Neu gebaut wird sie nur, wenn sich `karte` ändert, nicht bei Überschrift oder Icon. `hass`, `preview` und `editMode` reicht die Karte durch, `ll-rebuild` baut neu.
- Den Rahmen der inneren Karte nehmen `--ha-card-border-width: 0px` und `--ha-card-box-shadow: none` weg. `--ha-card-border-radius` bleibt bewusst unangetastet: Calendar Card Pro rundet damit ihre Termine.
- `getGridOptions` übernimmt die Werte der inneren Karte und gibt festen Zeilenzahlen eine Zeile für den Kopf dazu.
- Der Editor nutzt `ha-form` (Überschrift, Icon, darunter Schriftgröße und -stärke in einer `grid`-Zeile mit leerem `name`, die Daten bleiben flach) und für die innere Karte Home Assistants internes `hui-card-element-editor` (wie der Stapel- und der Bedingungs-Editor). Fehlt dieses Element, zeigt er nach 4 s einen Hinweis auf den Code-Editor. `GUImode-changed` der inneren Karte wird abgefangen, sonst schaltet der Dialog seinen eigenen Code-Knopf um.
- `test/test_karte.js` spielt Kopf, Schriftgröße/-stärke, innere Karte, Rasteroptionen und Editor mit Attrappen durch: `node test/test_karte.js peBs-rahmen-card.js` (läuft auch in der Action „Prüfen“).

## Veröffentlichung: Lizenz, Haftungsausschluss, keine echten Daten

Das Repo ist öffentlich. Seit 6.12.2026 gilt (so für alle peBs-Repos festgelegt):

- Lizenz MIT (Datei `LICENSE`). Die README endet mit dem Abschnitt „Haftungsausschluss“ (privates Hobbyprojekt,
  kostenlos und ohne Gewähr, Nutzung auf eigene Gefahr, darunter eine englische Zeile) – beim Überarbeiten der
  README stehen lassen.
- Tests, Beispiele und Kommentare nur mit erfundenen Namen und Orten (z. B. „Musterstadt“): keine echten Namen,
  Adressen, Koordinaten, Kennzeichen, Vertrags- oder Versichertennummern, Zugangsdaten oder Messwerte.

## Volle Breite

Regel des Nutzers (30.12.2026) für alle peBs-Karten: Die Karte nutzt immer die ganze Breite, passend zum Gerät. Keine feste
Höchstbreite (`max-width` in Pixeln) und kein `margin: 0 auto` am äußeren Rahmen (`:host`, `ha-card`, äußerster Behälter); begrenzt
werden dürfen nur Teile im Inneren. Steht eine Karte allein auf einer Ansicht, gehört sie in eine Ansicht vom Typ `panel`.
