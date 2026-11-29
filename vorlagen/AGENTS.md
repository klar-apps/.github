# klar <name> · Projektanweisungen für Coding-Assistenten

<!-- Vorlage aus klar-apps/.github. <name>, <paket-id> und die Abschnitte «Fachliches» ersetzen, dann diesen Kommentar löschen. -->

## Einstieg

- Lies die [README](README.md) für Startbefehle, Projektaufbau, Gerätetests und offene Projektetappen. Die Funktionen beschreibt [docs/BENUTZUNG.md](docs/BENUTZUNG.md), Versionen und Prüfprotokolle stehen in [CHANGELOG.md](CHANGELOG.md).
- Gemeinsame Regeln aller klar.-Apps stehen im [Leitfaden](https://github.com/klar-apps/.github/blob/main/NEUE-APP.md). Bei Widerspruch gilt diese Datei für dieses Repository.
- Die App liegt in `mobile/` und verwendet React Native, Expo, TypeScript und Expo Router (`mobile/src/app/`).
- Auf Windows im Verzeichnis `mobile/` mit `npm.cmd ci` installieren und mit `npm.cmd run web -- --localhost --port 8081` die PC-Ansicht starten. Vor einer Übergabe `npm.cmd run typecheck` und `npm.cmd test` ausführen. Android-Abläufe zusätzlich am Gerät prüfen, sobald ein Testgerät verfügbar ist.
- Offene Prüfungen in der README festhalten, erledigte Änderungen und Prüfergebnisse in `CHANGELOG.md`, neue oder geänderte Funktionen in `docs/BENUTZUNG.md`.

## Sprache und Oberfläche

- Die App bietet Deutsch und Englisch. Neue Texte über den Katalog unter `mobile/src/i18n/`, inklusive Fehlermeldungen und Beschriftungen für Screenreader. Gespeicherte Werte und IDs bleiben sprachunabhängig.
- Farben und Formen kommen aus [`klar-design`](https://github.com/klar-apps/klar-design) über `mobile/src/theme.ts`; keine Farbwerte direkt in Screens. Eine Farbe ändern heisst: PR in `klar-design`, neuer Tag, dann hier die Abhängigkeit heben und den Workflow **Android-Test-APK** auslösen.
- Text braucht mindestens 4.5:1 Kontrast, Rahmen von Eingabefeldern 3:1. Neue Screens bei 390 Pixeln und breit, hell und dunkel prüfen.

## Fachliches

<!-- Datenmodell, Berechnungen, Importformate dieser App. Vorbild: «Finanzdaten und Import» in klar-finance/AGENTS.md. -->
- Fachlogik in `mobile/src/domain/` und Persistenz in `mobile/src/storage/` halten, damit sie ohne Gerät testbar ist.
- Bei Änderungen am Datenmodell Migration und Wiederherstellung vorhandener Sicherungen berücksichtigen. Eingefrorene Sicherungen in `mobile/tests/fixtures/` nie neu erzeugen; ein neues Format bekommt eigene Fixtures.

## Datenschutz und externe Daten

- Mit synthetischen Testdaten arbeiten. Echte Dokumente, Sicherungen, Zugangsdaten und Signaturschlüssel gehören ausserhalb von Git und in keine Logs oder Testausgaben.
- Daten lokal und verschlüsselt halten.
- Keine Bibliotheken oder Dienste einbauen, die Nutzungs-, Diagnose- oder Gerätedaten an Dritte senden (Analytics, Crash-Reporting, Werbe-SDKs, Google ML Kit und Ähnliches), auch wenn die eigentlichen Daten auf dem Gerät bleiben.
- Netzwerkzugriffe nur auf ausdrücklichen Wunsch des Nutzers und nur auf öffentliche Quellen ohne Kennungen. Bei Abfragen mit persönlichen Angaben vorher Empfänger und Datenfelder zeigen und die Zustimmung einholen.

## Git und Auslieferung

- Quellcode, Tests und Projektanweisungen versionieren. Abhängigkeiten, Build-Ausgaben und die generierten Expo-Plattformordner bleiben lokal.
- Jeder PR muss die GitHub-Prüfung (`.github/workflows/ci.yml`: `npm ci`, Typprüfung, Tests) bestehen, bevor er gemergt wird.
- Ändert ein Branch `mobile/app.json`, Abhängigkeiten, `mobile/plugins/` oder `mobile/modules/` und ist kein lokaler Android-Build möglich, den Workflow **Android-Test-APK** für diesen Branch auslösen und das Ergebnis im PR festhalten.
- Paket-ID `<paket-id>` und Signatur nie ändern. Bei jeder Android-Auslieferung `android.versionCode` erhöhen.
- Der Android-Signaturschlüssel dieser App bleibt ausschliesslich auf dem PC des Projektinhabers und kommt auch als Secret nie auf GitHub. Signierte APKs entstehen ausschliesslich lokal.
- Einen Push, einen Merge, einen Tag, eine Veröffentlichung oder das Teilen mit Dritten nur nach ausdrücklichem Auftrag ausführen.
