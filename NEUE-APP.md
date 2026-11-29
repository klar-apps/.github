# Eine neue klar.-App beginnen

Leitfaden für Coding-Assistenten (Claude, Codex) und den Projektinhaber. Er hält fest, was bei [Klar Finance](https://github.com/klar-apps/klar-finance) schon entschieden ist, damit jede neue App gleich startet. Im Zweifel gilt der aktuelle Stand von `klar-finance` als Vorbild.

## 1. Versprechen

Jede klar.-App verspricht: **Die Daten bleiben in den Händen der Nutzer.** Daraus folgt, ohne Ausnahme:

- Daten liegen lokal auf dem Gerät und verschlüsselt (Android: SQLCipher über `expo-sqlite`, Schlüssel in `expo-secure-store`; PC: verschlüsselter Browserspeicher). Sicherungen sind mit einem Passwort verschlüsselt.
- Keine Bibliotheken oder Dienste, die Nutzungs-, Diagnose- oder Gerätedaten an Dritte senden: keine Analytics, kein Crash-Reporting, keine Werbe-SDKs, kein Google ML Kit. Das gilt auch, wenn die eigentlichen Daten auf dem Gerät bleiben.
- Netzwerkzugriffe nur auf ausdrücklichen Wunsch des Nutzers und nur auf öffentliche Quellen ohne Kennungen. Bei Abfragen mit persönlichen Angaben vorher Empfänger und Datenfelder zeigen und die Zustimmung einholen.
- Im Repository nur synthetische Testdaten. Echte Dokumente, Sicherungen, Zugangsdaten und Signaturschlüssel gehören nie in Git, in Logs oder in Testausgaben.

## 2. Vor dem ersten Code: Entscheide des Projektinhabers

Diese Punkte klärt der Assistent mit dem Projektinhaber, bevor er Code schreibt:

| Entscheid | Vorgabe |
|---|---|
| Name | Anzeige `klar <name>` (klein, wie «klar finance»), Expo-`name` kurz. |
| Repository | `klar-apps/klar-<name>`. Der Projektinhaber legt es auf GitHub an (mit README, ohne .gitignore und Lizenz) und gibt der Sitzung Zugriff. |
| Paket-ID | `app.klar.<name>`, nur Kleinbuchstaben. Sie ist nach der ersten Installation **endgültig**. (Klar Finance heisst als bestehende Ausnahme `app.klar.personalfinance`.) |
| Signaturschlüssel | **Ein eigener Schlüssel pro App**, siehe Abschnitt 5. |
| Plattformen | Android und PC (Web). iOS später. |
| Erste Etappe | Kleinste nutzbare Fassung, schriftlich in der README unter «Offene Projektetappen». |

## 3. Technik

Gleich wie Klar Finance, damit Wissen und Bausteine zwischen den Apps wandern können:

- **Expo, React Native, TypeScript** im Unterordner `mobile/`, Einstieg `expo-router/entry`, Seiten über **Expo Router** (`mobile/src/app/`).
- **Tests mit `node --test`** (`npm test`) und Typprüfung mit `tsc --noEmit` (`npm run typecheck`). Fachlogik in `src/domain/` und Persistenz in `src/storage/` halten, damit sie ohne Gerät testbar ist.
- **Farben und Formen aus [`klar-design`](https://github.com/klar-apps/klar-design)**: Abhängigkeit `"klar-design": "github:klar-apps/klar-design#vX.Y.Z"` auf einen Tag, nie auf `main`. Eine eigene `theme.ts` reicht die Werte weiter. Die Oberfläche folgt «ruhiges Banking»: heller Grund, weisse rahmenlose Karten, Dunkelgrün als einzige starke Farbe, abgerundete Knöpfe. Textkontrast mindestens 4.5:1, Rahmen von Eingabefeldern 3:1.
- **Sprachen:** Deutsch und Englisch in der App, alle Texte über einen Katalog (`src/i18n/`), inklusive Fehlermeldungen und Screenreader-Beschriftungen. Gespeicherte Werte bleiben sprachunabhängig.
- **Geldbeträge** als Ganzzahl in der kleinsten Einheit (Rappen), Währung immer mitführen.
- **Sicherungen** von Anfang an mit Format-Version. Eingefrorene Test-Sicherungen in `tests/fixtures/` nie neu erzeugen; neue Formate bekommen neue Fixtures.
- **Leicht bleiben:** jede neue Abhängigkeit auf Datenabfluss prüfen (Abschnitt 1) und im PR begründen.

## 4. Repository einrichten

Dateien, die jede App vom ersten PR an hat:

| Datei | Inhalt |
|---|---|
| `AGENTS.md` | Aus [`vorlagen/AGENTS.md`](vorlagen/AGENTS.md), Platzhalter ersetzen. |
| `README.md` | Zweck, Funktionsumfang, Stand (letzte signierte APK), Starten, Prüfen, Android-APK bauen, Projektaufbau, Gerätetests als Checkliste, Offene Projektetappen, Datenschutz. |
| `CHANGELOG.md` | Neueste Version oben, `## X.Y.Z (in Arbeit)` bis zur Auslieferung, mit Prüfergebnissen. |
| `docs/BENUTZUNG.md` | Funktionen aus Sicht der Nutzer. |
| `.github/workflows/ci.yml` | Aus [`vorlagen/workflows/ci.yml`](vorlagen/workflows/ci.yml): `npm ci`, Typprüfung, Tests bei jedem PR und Push auf `main`. |
| `.github/workflows/android-build-check.yml` | Aus [`vorlagen/workflows/android-build-check.yml`](vorlagen/workflows/android-build-check.yml): unsignierte Test-APK, nur auf Abruf. |
| `.gitignore` | `node_modules/`, `mobile/android/`, `mobile/ios/`, `mobile/dist/`, `*.jks`, `*.keystore`, `.env*`, Sicherungen und echte Exporte. |

Die Expo-Plattformordner (`mobile/android/`, `mobile/ios/`) entstehen mit `expo prebuild` und bleiben lokal.

## 5. Android: Signatur und Auslieferung

- **Ein eigener Signaturschlüssel pro App.** Der Projektinhaber erzeugt ihn einmal auf seinem PC, zum Beispiel:
  `keytool -genkeypair -v -keystore klar-<name>.jks -alias klar-<name> -keyalg RSA -keysize 4096 -validity 10000`
  Er liegt **ausserhalb** jeder Arbeitskopie, mit Passwort im Passwortmanager und einer Offline-Sicherung. Geht er verloren, lassen sich keine Updates mehr installieren.
- **Der Schlüssel kommt nie auf GitHub**, auch nicht als Secret. Signierte APKs entstehen ausschliesslich lokal auf dem PC des Projektinhabers. Coding-Assistenten bauen und prüfen dort nur auf ausdrücklichen Auftrag.
- Jede Auslieferung erhöht `android.versionCode` in `app.json`. Paket-ID und Signatur bleiben gleich. Nach dem Build mit `apksigner verify --print-certs` das Zertifikat und mit `aapt dump badging` Paket-ID und Versionscode prüfen; Ergebnis im CHANGELOG.
- `android.allowBackup: false`, damit Android die Daten nicht an der App-Verschlüsselung vorbei sichert.
- Die unsignierte Test-APK auf GitHub ist nur eine Build-Prüfung für Assistenten ohne den PC; sie ist nicht als Update installierbar.

## 6. Zusammenarbeit

- **Ein Repository, ein Assistent zur gleichen Zeit.** Claude und Codex arbeiten parallel nur in verschiedenen Repositories.
- **Push, Merge, Tag und Veröffentlichung nur nach ausdrücklichem OK** des Projektinhabers. Jede Änderung als PR; gemergt wird erst bei grüner CI.
- Tags (etwa für `klar-design`) setzt der Projektinhaber.
- Offene Gerätetests in der README, erledigte Änderungen und Prüfergebnisse im CHANGELOG, neue Funktionen in `docs/BENUTZUNG.md`.
- Dokumentation und Commit-Beschreibungen auf Deutsch für die Schweiz (ohne ß). Commit-Titel dürfen englisch sein.

## 7. Checkliste für den ersten PR

- [ ] Entscheide aus Abschnitt 2 in der README festgehalten
- [ ] `AGENTS.md` aus der Vorlage, Platzhalter ersetzt
- [ ] Expo-Gerüst in `mobile/` mit Expo Router, `typecheck`- und `test`-Script, ein erster Test
- [ ] `klar-design` als Abhängigkeit auf den aktuellen Tag, Kontrasttest übernommen
- [ ] `app.json`: Paket-ID, `versionCode: 1`, `allowBackup: false`
- [ ] CI und Android-Test-APK aus den Vorlagen, CI grün, Test-APK einmal auf dem Branch ausgelöst
- [ ] Keine Abhängigkeit, die Daten an Dritte sendet
- [ ] In [`profile/README.md`](profile/README.md) dieses Repositories die neue App eintragen (eigener PR)
