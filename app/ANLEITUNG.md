# Rechenland in den App Store bringen

Schritt-für-Schritt-Anleitung für dein MacBook. Die App wird **kostenlos** angeboten, ohne Werbung und ohne In-App-Käufe.

Plane für das erste Mal etwa **einen Nachmittag** ein. Dazu kommen ein bis zwei Tage Wartezeit für die Freischaltung bei Apple und ein bis drei Tage für die App-Prüfung.

---

## Teil 0: Vorher erledigen

1. **Impressum ausfüllen.** Auf der Website stehen im Impressum noch Platzhalter („Vorname Nachname“ …). Apple verlangt eine Datenschutz-Adresse, die erreichbar ist und echte Angaben enthält. Schick Claude Name, Anschrift und E-Mail-Adresse, dann werden Website und App in einem Schritt aktualisiert.
2. **Mac prüfen.** Du brauchst ein aktuelles macOS, auf dem **Xcode 27** läuft, und etwa **40 GB freien Speicher**. Das findest du unter  → Über diesen Mac. Lässt sich Xcode 27 auf deinem MacBook nicht installieren, sag Claude Bescheid. Dann wird das Projekt auf eine ältere Version umgestellt.

---

## Teil 1: Beim Apple-Entwicklerprogramm anmelden (einmalig)

1. Öffne **developer.apple.com/programs/enroll** in Safari.
2. Melde dich mit deiner **Apple-ID** an. Die Zwei-Faktor-Anmeldung muss eingeschaltet sein.
3. Wähle **„Einzelperson / Individual“**.
4. Gib deinen echten Namen und deine Anschrift ein und bezahle **99 € pro Jahr**.
5. Warte auf die Bestätigungs-E-Mail. Das dauert meist ein bis zwei Tage.

Gut zu wissen: Im App Store steht später dein Name als Anbieter.

---

## Teil 2: Programme installieren (einmalig)

1. **Xcode:** Öffne den **Mac App Store**, suche „Xcode“ und installiere es. Das sind mehrere Gigabyte und kann dauern.
2. **Xcode einmal öffnen:** Bestätige die Lizenz. Wenn gefragt wird, welche Plattformen installiert werden sollen, wähle **iOS** aus.
3. **Mit Apple-ID verbinden:** In Xcode oben **Xcode → Einstellungen → Accounts → „+“ → Apple ID** wählen und mit derselben Apple-ID anmelden.
4. **Node.js:** Öffne **nodejs.org**, lade die **LTS-Version für macOS** herunter (Version 24 oder neuer) und installiere sie per Doppelklick.

---

## Teil 3: App-Projekt herunterladen

1. Öffne in Safari diese Adresse:
   **https://github.com/2rtvsk95n8-cpu/Rechenland/archive/refs/heads/app-store.zip**
2. Die ZIP-Datei landet in **Downloads** und wird meist automatisch entpackt. Es entsteht der Ordner **Rechenland-app-store**.
3. Darin liegt der Ordner **app**. Das ist dein App-Projekt.

---

## Teil 4: App-Projekt einrichten (Terminal)

1. Öffne das **Terminal** über Spotlight (⌘ + Leertaste, „Terminal“ eintippen, Enter).
2. Kopiere die folgenden Befehle **einzeln** hinein und drücke jeweils Enter. Warte, bis jeder Befehl fertig ist.

```
cd ~/Downloads/Rechenland-app-store/app
```
Damit wechselst du in den App-Ordner.

```
npm install
```
Lädt die Bausteine für die App-Hülle (ein bis zwei Minuten).

```
npx cap add ios
```
Erstellt das iPhone- und iPad-Projekt.

```
npx capacitor-assets generate --ios
```
Erzeugt App-Symbol und Startbild in allen Größen.

```
npx cap open ios
```
Öffnet das Projekt in Xcode.

Erscheint „command not found: npm“, schließ das Terminal ganz und öffne es neu.

---

## Teil 5: Projekt in Xcode einstellen

1. Klicke links ganz oben auf das blaue Symbol **App**. In der Mitte unter „TARGETS“ klickst du ebenfalls auf **App**.
2. Reiter **„Signing & Capabilities“**:
   - Haken bei **„Automatically manage signing“** setzen
   - Bei **Team** deinen Namen auswählen (nicht „Personal Team“)
   - **Bundle Identifier**: `de.rechenland.klasse1`
3. Reiter **„General“**:
   - **Display Name**: Rechenland
   - **Version**: 1.0, **Build**: 1
   - Unter **Supported Destinations** sollen nur **iPhone** und **iPad** stehen. Einträge für Mac oder Vision mit „–“ entfernen.

Meldet Xcode, der Bundle Identifier sei vergeben, trag stattdessen etwas Eigenes ein, z. B. `de.deinnachname.rechenland`. Schreib denselben Wert dann auch in die Datei `capacitor.config.json` bei „appId“ und führe im Terminal `npx cap sync ios` aus.

---

## Teil 6: Auf dem iPad testen

1. Verbinde das iPad per Kabel mit dem MacBook und tippe auf dem iPad auf **„Vertrauen“**.
2. Auf dem iPad: **Einstellungen → Datenschutz & Sicherheit → Entwicklermodus** einschalten. Das iPad startet neu, danach bestätigst du mit „Einschalten“.
3. In Xcode oben in der Mitte das **iPad als Ziel** auswählen und auf **▶︎** klicken.
4. Die App startet auf dem iPad. Prüfe kurz:
   - Startbild mit dem Schloss
   - Häuser öffnen und eine Runde spielen
   - Töne und Vorlesen
   - Geschenke, Schloss bauen und Saal

Der Spielstand in der App ist getrennt von dem auf der Website. Emma fängt in der App also neu an.

---

## Teil 7: App in App Store Connect anlegen

Öffne **appstoreconnect.apple.com** und melde dich an. Alle Texte zum Kopieren stehen in **`app/store/store-texte.md`**, die Bilder in **`app/store/screenshots`**.

1. **Apps → „+“ → Neue App**
   - Plattform: **iOS**
   - Name: **Rechenland – Mathe Klasse 1**
   - Primäre Sprache: **Deutsch**
   - Bundle-ID: **de.rechenland.klasse1** aus der Liste wählen
   - SKU: **rechenland-001**
   - Benutzerzugriff: **Vollständiger Zugriff**
2. **App-Informationen:** Untertitel, Kategorie **Bildung**, **Altersfreigabe** (Fragebogen: überall „Nein“/„Keine“), bei **„Für Kinder“** die Altersgruppe **6–8 Jahre**.
3. **Preise und Verfügbarkeit:** Preis **0,00 € (kostenlos)**, alle Länder oder nur Deutschland, Österreich und Schweiz.
4. **App-Datenschutz:**
   - Datenschutz-URL eintragen
   - Bei „Erfasst ihr Daten?“ **„Nein“** wählen und **veröffentlichen**
5. **Händlerstatus (EU):** unter **Business** bzw. **Geschäftliches → Konformität** die Frage zum Digital Services Act mit **„Kein Händler“** beantworten. Deine Adresse wird dann nicht im Store angezeigt.
6. **Version 1.0** (links unter „iOS-App“):
   - Screenshots hochladen: **iPhone 6,9 Zoll** (`iphone-…png`) und **iPad 13 Zoll** (`ipad-…png`)
   - Werbetext, Beschreibung, Schlüsselwörter, Support-URL und Copyright einfügen
   - **App-Prüfung:** „Anmeldung erforderlich“ **ausschalten**. Kontaktdaten für Apple eintragen, die sind nicht öffentlich. Die „Notizen“ aus der Textdatei einfügen.

---

## Teil 8: App hochladen

1. In Xcode oben als Ziel **„Any iOS Device (arm64)“** wählen.
2. Im Menü **Product → Archive** wählen und warten.
3. Es öffnet sich der **Organizer**. Dort **Distribute App → App Store Connect → Upload** wählen und alles mit „Next“ bestätigen.
4. Nach 15 bis 30 Minuten kommt eine E-Mail, dass der Build verarbeitet ist.

---

## Teil 9: Zur Prüfung einreichen

1. In App Store Connect bei **Version 1.0** unter **Build** auf **„+“** klicken und den hochgeladenen Build auswählen.
2. Frage zur **Verschlüsselung**: **„Keine der genannten Algorithmen“** bzw. **„Nein“** wählen. Die App nutzt keine eigene Verschlüsselung.
3. Oben rechts **„Zur Prüfung hinzufügen“** und dann **„Zur Prüfung einreichen“** klicken.
4. Die Prüfung dauert meist **ein bis drei Tage**. Danach bekommst du eine E-Mail.
5. Nach der Freigabe ist die App innerhalb von 24 Stunden im App Store.

Lehnt Apple die App ab, kopiere die Begründung zu Claude. Dann wird nachgebessert.

---

## Teil 10: Spätere Updates

1. Claude aktualisiert die Dateien im Ordner `app/www`. Lade das Projekt wie in Teil 3 neu herunter oder ersetze nur den Ordner `www`.
2. Im Terminal im App-Ordner ausführen:
   ```
   npx cap sync ios
   npx cap open ios
   ```
3. In Xcode unter „General“ die **Version** erhöhen (z. B. 1.1) und den **Build** um eins erhöhen.
4. Teil 8 und Teil 9 wiederholen. In App Store Connect legst du dafür vorher über „+“ eine neue Version an.

---

## Wenn etwas hakt

| Meldung | Lösung |
|---|---|
| „command not found: npm“ | Node.js installieren (Teil 2) und das Terminal neu öffnen |
| „The Capacitor CLI requires NodeJS >=24“ | Neuere Node.js-Version (LTS) von nodejs.org installieren |
| „No account for team“ / kein Team auswählbar | Xcode → Einstellungen → Accounts: Apple-ID hinzufügen; Freischaltung des Entwicklerprogramms abwarten |
| „Bundle identifier is not available“ | Eigenen Bundle Identifier wählen (siehe Teil 5) |
| iPad erscheint nicht in Xcode | Kabel prüfen, „Vertrauen“ bestätigen, Entwicklermodus einschalten |
| Xcode meldet, die Version sei zu alt | macOS und Xcode aktualisieren oder Claude Bescheid sagen |
| Ablehnung durch Apple | Begründung an Claude schicken |
