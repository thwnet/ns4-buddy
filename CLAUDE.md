# CLAUDE.md – Website NS4 Buddy

**Jede Sitzung (lokal auf dem Mac oder in der Cloud) trägt neues, dauerhaftes Wissen hier in CLAUDE.md nach**, im selben PR wie die Arbeit. Lokale Claude-Code-Sitzungen sehen kein Projektgedächtnis, nur diese Datei.

Antworten auf Deutsch, Schweizer Schreibung (ss statt ß).

## Zweck

Produktseite der App NS4 Buddy (iPad, iPhone und Android-Tablets, für Nord Stage 4 und 3 und Nord Electro 7 und 6) mit Datenschutzerklärung. Live: https://thwnet.github.io/ns4-buddy/

Achtung Namen: Dieses Repo `thwnet/ns4-buddy` ist die Website. Auf dem Mac liegt es unter `~/dev/music-apps/ns4-buddy-website`. Der Mac-Ordner `~/dev/music-apps/ns4-buddy` ist dagegen die iPad-App (`thwnet/iPad-NS4`).

## Aufbau

- `index.html`: die ganze Seite, statisch, ohne Build, ohne Framework. CSS und JS stehen inline. Das Logo ist `bilder/icon.png` (seit 27.12.2026 das aktuelle App-Icon `NS4Buddy/Assets.xcassets/AppIcon.appiconset/ns4-buddy-icon-n.png` aus dem App-Repo, auf 256 px verkleinert; vorher stand ein älteres Icon als Base64 in `index.html`). Das Kopfbild `bilder/hero.jpg` (1920 × 1080, seit 27.12.2026, Wunsch Thomas: «wie im Store beim Suchen», Claim «Simplify your rig. Simplify your gig.» mit «Your Nords and your synth apps, all on one tablet or phone.») steht ganz oben im Artikel und ersetzt das alte Base64-Titelbild «Setlists, Programs & more». Quelle zum Neu-Rendern im privaten Marketing-Repo unter `marketing/website/kopfbild/`.
- `datenschutz.html`: Datenschutz, je Sprache ein Abschnitt mit Anker `#en`, `#de`, `#it`, `#es`. Seit 27.12.2026 im Stil von `index.html` (Kopf mit Logo, Hell/Dunkel, Sprachen als Knöpfe, Text in einer Karte, Wunsch Thomas). Die Sprache wählt weiter der Anker (`:target`), `scroll-margin-top` hält die Seite oben, damit der Kopf sichtbar bleibt.
- Startseite seit 27.12.2026 (Wunsch Thomas «alle Features cool auflisten»): Abschnitt `#devices` (Läuft auf: iPad, iPhone, Android-Tablet, Android-Handy, dazu die vier Nord-Modelle) nach den Store-Knöpfen, Abschnitt `#features` (Karten mit Titel, Satz, Plattform-Pillen, Abzeichen «Beta» und «Soon») vor den Screenshots. «Soon» steht bei Funktionen, die erst mit dem nächsten Update kommen. Seit 28.12.2026 (Release 1.9.4) steht nirgends mehr «Soon», die Legende nennt nur «Beta»; die CSS-Klasse `.badge.soon` bleibt für später. Kommt wieder ein «Soon» dazu, auch die Legende «Soon: in the next update» in allen vier Sprachen zurückholen. Die Loopstation-Karte nennt seit 1.9.4 MIDI Clock, Fussschalter und Synth-Spalten (nur iPad). Sound-Apps (Audio Units) gibt es nur auf iPad und iPhone; der NS4 Buddy Synth läuft auch auf Android.
- `bilder/`: Screenshots, Store-Badges. Die iPad-Bilder sind quer (1024 × 768). `synth.jpg` (seit 27.12.2026, Wahl Thomas) ist der Synth vom iPad im Schema Leder rot (`~/Desktop/ns4-buddy-temp/ipad-synth-1.jpeg`, 22.12.2026, Tab hiess damals noch «Sounds»), auf 1024 × 768 verkleinert.
- `.nojekyll`: GitHub Pages liefert die Dateien unverändert aus.

## Sprachen und Darstellung

- Vier Sprachen: Englisch (Standard), Deutsch, Italienisch, Spanisch. Jedes übersetzte Element trägt `data-de`, `data-en`, `data-it`, `data-es`, der Textinhalt ist der englische. Neue Texte immer in allen vier Sprachen.
- Für `aria-label` gibt es `data-label-<sprache>`.
- Sprache in `localStorage` `ns4-lang`, Hell/Dunkel in `ns4-theme` (Standard dunkel).
- Das Video (YouTube, youtube-nocookie) lädt erst nach dem Tipp.

## Abschnitte unter den Screenshots

- FAQ (`#faq`): `<details>`/`<summary>`, öffnet beim Tipp, ohne JS. Die Antworten stützen sich auf `datenschutz.html` (Kauf nach 60 Tagen, kein Konto, Daten auf dem Gerät, Sicherung, Export). Ändert sich dort etwas, die FAQ mitziehen. Antworten bleiben reiner Text, weil die Sprachumschaltung `textContent` setzt.
- Die FAQ wächst aus Supportfällen. Die Antworttexte dazu liegen im Repo der iPad-App unter `antworten/` (nicht öffentlich). Seit 25. Dezember 2026 aus Supportfällen: Nord wechselt das Programm nicht (MIDI-Menü, beim Stage 4 ist Ctrl ab Werk Off), PDFs aus iCloud Drive, Box, Dropbox oder Google Drive (iPadOS fragt beim ersten Tipp auf Box, ob es aktiviert werden soll; Test Thomas), zwei Synths auf dem Electro (der Electro hat nur eine Synth-Sektion, darum mit den Klängen vom iPad oder iPhone), Vergleich mit BandHelper (ersetzt es nicht vollständig, Formulierung Thomas), Tastatur geht beim Songnamen zu (behoben in 1.9.1), dunkle Notenblätter (Kundenwunsch, Einstellung unter PDF). Seit 29. Dezember 2026 (Frage Martin Schydlo): ein Kauf gilt für iPad und iPhone mit derselben Apple-ID (Käufe wiederherstellen), bei Google Play für alle Android-Geräte; wer zwischen Apple und Android wechselt, kauft im anderen Store noch einmal (Hinweis Thomas).
- Vor einer Antwort mit Versionsnummer die Version im Store prüfen: `curl -s "https://itunes.apple.com/lookup?id=6820292814&country=us"` liefert `version` und `releaseNotes`.
- «Follow SGTM» (`#follow`): YouTube `https://www.youtube.com/@SGTMapps`, Instagram `https://www.instagram.com/sgtm.apps/`, TikTok `https://www.tiktok.com/@txwnet` und die Dachmarken-Website `https://sgtm-apps.com/` (seit 27. Dezember 2026, Wunsch Thomas; dieselben Kanäle wie auf sgtm-apps.com). Im Fuss beider Seiten steht ein Link «SGTM apps». Facebook ist vorerst bewusst weggelassen (Stand 15. Dezember 2026). Das Symbol steht als SVG im Link, der übersetzbare Text in einem `<span>`.

## Live-Plätze ergänzen (`live-slots.html`)

- Schnelle Hilfe für Kunden mit NS4 Buddy bis 1.8.1 (Meldung Richard Nelson, 21. Dezember 2026): Der HTML-Export des Nord Sound Managers enthält nur die Partition `Program`, keine Live-Plätze. Die Seite hängt vor `</table>` Zeilen `Live` / leer / `n` / `Live n` an, mit so vielen Zellen wie die Kopfzeile (Stage 4: 8, Stage 3 und Electro 7: 5, Electro 6: 4). Das Modell wird aus dem Dateinamen erraten. Hat die Datei schon Live-Zeilen, ändert sie nichts.
- Läuft nur im Browser (FileReader, Blob-Download), nichts geht an einen Server. So steht es auch in `datenschutz.html` unter «Diese Website».
- Gleiches Design wie `index.html` (Kopf mit Logo, Sprache, Hell/Dunkel, rote Knöpfe, Fusszeile). Das Logo liegt dafür auch als `bilder/icon.png`, in `index.html` bleibt es Base64. Das Skript steht in einer Funktion, weil ein globales `var status` mit `window.status` kollidiert.
- Verlinkt aus der FAQ. Ab App-Version 1.8.2 ergänzt die App die Live-Plätze selbst; die Seite kann dann bleiben oder später weg.

## Use Cases und Marketing

- Beides liegt im privaten Repo `thwnet/ns4-buddy-plan-all-platforms`, auf dem Mac `~/dev/music-apps/ns4-buddy-plan-all-platforms`: `USE_CASES.md` und `marketing/` (Einstieg `marketing/README.md`).
- Vor neuen Texten auf der Seite dort lesen. Die Seite stützt sich auf diese Use Cases und Claims.
- Kein Marketingmaterial in dieses Repo legen: Es ist öffentlich und geht über GitHub Pages live.

## Deploy

GitHub Pages aus `main`, Stammordner. Ein Merge in `main` ist nach etwa einer Minute live. Kein Build-Schritt. Lokal prüfen: `index.html` im Browser öffnen oder `python3 -m http.server`.

## Bezug zu den Apps

- Die Datenschutz-URL `https://thwnet.github.io/ns4-buddy/datenschutz.html` ist die Datenschutz-Adresse für App Store und Play Store. Dateiname und Anker nicht ändern.
- Die Android-App verlinkt die Seite in der Hilfe (`HelpScreen.kt`, `WEBSITE`), die iPad-App hat seit 1.6.6 ebenfalls einen Link zur Produktseite in der Hilfe.
- Store-Links: App Store `id6820292814`, Google Play `com.twa03.ns4buddy`.
- Die Seite steht auf dem Stand von iOS 1.9.4 (Release 28. Dezember 2026) und Android 0.1.15. Der Tab «Klänge» heisst seit 1.9.3 «Rack», die FAQ nennt ihn so. Die Klänge mit dem NS4 Buddy Synth gibt es auch auf Android (Hinweis Thomas, 28.12.2026), nur die Sound-Apps (Audio Units) nicht. Seit 1.9.4 steht in `datenschutz.html` ein Absatz zur Bluetooth-Berechtigung (Fussschalter über Bluetooth-MIDI); die Vorlage dafür liegt im App-Repo unter `site/datenschutz.html`. Bei jedem Release dort nachsehen, ob sich `site/datenschutz.html` geändert hat, und hierher übernehmen, mit neuem Datum in allen vier Sprachen. Android läuft auf Tablets und Handys (Entscheid Thomas 27.12.2026, die Seite nennt beide; die Android-App wurde bei den Play-Tests auf zwei Handys geprüft). Die Loopstation gibt es nur für den Nord Stage 4 und 3, auf iPad und Android-Tablets.
- Inhalt folgt den Apps: Neue Funktionen der iPad-App (`thwnet/iPad-NS4`, `docs/ENTWICKLUNG.md`) oder der Android-App (`thwnet/NS4-Buddy-Android`) hier nachführen, wenn sie für Nutzer sichtbar sind oder Daten betreffen (Datenschutz).

## Arbeitsweise

- Gearbeitet wird gegen `main`. Änderungen über einen PR gegen `main`.
- Bei einer PR-Nummer immer den Branch dazuschreiben (z.B. «PR 2, Branch loopstation-screenshot»).
- Commit-Texte kurz, ein Satz, was die Seite jetzt sagt oder zeigt.
