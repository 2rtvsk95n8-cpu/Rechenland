# Rechenland in den App Store bringen

Die App wird **kostenlos** angeboten, ohne Werbung und ohne In-App-Käufe. Gebaut wird sie **in der Cloud** auf einem Mac von GitHub, weil auf macOS 12 kein aktuelles Xcode mehr läuft. Seit dem 28. April 2026 nimmt Apple nur noch Apps an, die mit Xcode 26 oder neuer gebaut sind. Dein MacBook brauchst du nur noch als Browser.

Der Bauablauf liegt im Zweig `main` unter `.github/workflows/ios-app.yml`. Er holt dieses App-Projekt aus dem Zweig `app-store`, baut es mit Xcode 27 und lädt es zu App Store Connect hoch.

---

## 1. Vorbereitung (einmalig)

1. **Impressum ausfüllen.** Auf der Website stehen noch Platzhalter. Apple verlangt eine erreichbare Datenschutzseite mit echten Angaben.
2. **Apple-Entwicklerprogramm:** auf developer.apple.com/programs/enroll als **Einzelperson** anmelden, 99 € pro Jahr. Die Freischaltung dauert ein bis zwei Tage.
3. **Team-ID notieren:** developer.apple.com/account → **Mitgliedschaftsdetails**, 10 Zeichen.

## 2. App-Kennung registrieren und App anlegen

1. developer.apple.com/account → **Zertifikate, IDs & Profile → Identifiers → „+“ → App IDs → App**
   - Description: **Rechenland**
   - Bundle ID: **Explicit**, `de.rechenland.klasse1`
   - Dann „Continue“ und „Register“
2. appstoreconnect.apple.com → **Apps → „+“ → Neue App**
   - Plattform **iOS**
   - Name **Rechenland – Mathe Klasse 1**
   - Sprache **Deutsch**
   - Bundle-ID **de.rechenland.klasse1**
   - SKU **rechenland-001**

## 3. API-Schlüssel erstellen und in GitHub hinterlegen

1. App Store Connect → **Benutzer und Zugriff → Integrationen → App Store Connect-API**. Beim ersten Mal „Zugriff anfordern“.
2. **Teamschlüssel → „+“**: Name **GitHub Rechenland**, Zugriff **Admin**, dann „Generieren“.
3. **Aussteller-ID** und **Schlüssel-ID** notieren. Die Datei `AuthKey_….p8` herunterladen, das geht nur einmal.
4. GitHub → Repository **Rechenland → Settings → Secrets and variables → Actions → New repository secret**. Diese vier Einträge anlegen:

| Name | Inhalt |
|---|---|
| `APPLE_TEAM_ID` | Team-ID |
| `ASC_KEY_ID` | Schlüssel-ID |
| `ASC_ISSUER_ID` | Aussteller-ID |
| `ASC_PRIVATE_KEY` | ganzer Inhalt der .p8-Datei, inklusive BEGIN- und END-Zeile |

## 4. App in der Cloud bauen lassen

1. GitHub → **Actions → „iOS-App bauen und hochladen“ → „Run workflow“**, Version **1.0**.
2. Nach 10 bis 20 Minuten zeigt ein grüner Haken, dass die App hochgeladen ist. Nach weiteren 15 bis 30 Minuten kommt eine E-Mail von Apple.

## 5. Auf dem iPad testen (TestFlight)

1. App Store Connect → App → **TestFlight → Interne Tests**: Gruppe anlegen, dich hinzufügen, Build hinzufügen.
2. Auf dem iPad die App **TestFlight** laden, mit derselben Apple-ID anmelden und Rechenland installieren.

## 6. Store-Angaben und Einreichen

- Alle Texte stehen in `store/store-texte.md`, die Screenshots in `store/screenshots`.
- Händlerstatus (Digital Services Act): **Kein Händler**
- App-Datenschutz: **keine Daten erfasst**
- Bei Version 1.0 den Build wählen, dann **„Zur Prüfung hinzufügen“ → „Zur Prüfung einreichen“** klicken.

## 7. Updates

Claude ändert das Projekt. Danach startest du den Lauf in Actions mit höherer Version (z. B. 1.1), legst in App Store Connect eine neue Version an, wählst den Build und reichst ein.

## Wenn etwas hakt

| Meldung | Lösung |
|---|---|
| „Diese geheimen Einstellungen fehlen“ | Namen genau wie oben schreiben |
| Signierfehler („No profiles“, „No signing certificate“) | API-Schlüssel mit Rolle **Admin**, Team-ID prüfen |
| „No suitable application records were found“ | App in App Store Connect mit genau dieser Bundle-ID anlegen |
| Rotes X im Lauf | Claude Bescheid sagen |
