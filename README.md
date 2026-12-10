# MikWrite-V5

✒️ MikWrite (iPadOS)
MikWrite ist eine native iPad-App (SwiftUI + PencilKit), die getippten Text in echte, organisch wirkende Vektor-Handschrift verwandelt – komplett offline, ohne externe Server und ohne Abos.
Neben einer eigenen Schreibschrift-Engine mit dynamischen Ligaturen bietet MikWrite einen vollwertigen Workflow mit Goodnotes (Vorlagenblatt-Import + nativer ⁠.goodnotes⁠-Export) sowie ein integriertes Lizenzschlüssel-Modell nach dem ersten erstellten Dokument.
✨ Features
￼ Eigene Handschrift & Varianten-Mixer: Zeichne dein eigenes Alphabet (Klein-/Großbuchstaben, Umlaute, Zahlen, Satzzeichen) direkt auf dem iPad auf einem 4-Linien-Raster ein. Speichere beliebig viele Varianten pro Zeichen – MikWrite wechselt automatisch zwischen ihnen, damit identische Wörter niemals künstlich gleich aussehen.
￼ Schreibschrift-Engine (Ligaturen): Verbindet Buchstaben innerhalb eines Wortes automatisch über kubische Bézier-Kurven mit realistischem Aufstrich-Druckverlauf und einstellbarer Kursiv-Neigung.
￼ Realismus-Steuerung: Regler für Unordentlichkeit (Grundlinien-Welle, Mikro-Rotation, Größen- und Abstandsvariation), Verbindungs-Schwung und Seed-Neumischung.
￼ Goodnotes-Vorlagenblatt (PDF-Import): Exportiere ein 2-seitiges A4-Vorlagenblatt mit Passermarken, fülle es in Goodnotes aus und importiere das PDF zurück. MikWrite filtert Hilfslinien heraus, vektorisiert deine Buchstaben per Skelettierung und übernimmt sie in dein Profil.
￼ Echte ⁠PKDrawing⁠-Ausgabe & Nachbearbeitung: Jede generierte Seite besteht aus nativen PencilKit-Strichen (⁠PKStroke⁠), sodass du einzelne Buchstaben direkt auf dem A4-Blatt mit dem Apple Pencil oder Finger radieren, markieren oder ergänzen kannst.
￼ Vielseitige Exporte:
￼ ⁠.goodnotes⁠ (nativ): Exportiert fertige Dokumente im binären Goodnotes-Format (inkl. bearbeitbarer Vektor-Striche und Papierhintergrund).
￼ Bearbeitbares Ink-PDF: ISO-32000-PDF-Annotationen zum Weiterbearbeiten in PDF-Editoren.
￼ Standard-PDF & PNG: Hochauflösende 300-DPI-Mehrseiten-Exporte.
￼ 5 Papiervorlagen & 4 Stiftarten: Liniert, Kariert, Gepunktet, Cornell und Blanko kombiniert mit Füller, Kugelschreiber, Bleistift oder Filzstift.
￼ Test-Sperre & Lizenzschlüssel-Freischaltung: Nach dem ersten erstellten Text werden alle Bearbeitungs-, Studio- und Export-Funktionen gesperrt und lassen sich per Lizenzschlüssel (⁠MIK-XXXX-XXXX-XXXX⁠) dauerhaft freischalten.
📱 Voraussetzungen
￼ Gerät: iPad mit iPadOS 17.0 oder neuer
￼ Eingabe: Apple Pencil (empfohlen) oder Finger-Bedienung
￼ Benötigte App: Swift Playgrounds (kostenlos von Apple im App Store)
🚀 Tutorial: MikWrite komplett auf dem iPad installieren & starten
Du benötigst keinen Mac und keine kostenpflichtige Entwickler-Mitgliedschaft. Alles läuft direkt auf deinem iPad:
Schritt 1: Swift Playgrounds installieren
1. Öffne den App Store auf deinem iPad.
2. Suche nach „Swift Playgrounds“ (von Apple) und lade die kostenlose App herunter.
3. Öffne Swift Playgrounds einmal kurz, damit alle Komponenten eingerichtet sind.
Schritt 2: Projekt von GitHub herunterladen
1. Öffne dieses GitHub-Repository in Safari auf deinem iPad.
2. Tippe oben auf den grünen Button ⁠<> Code⁠ und wähle ⁠Download ZIP⁠.
3. Bestätige den Download. Die Datei landet im Ordner Downloads deiner iPad-Dateien-App.
Schritt 3: ZIP-Datei entpacken
1. Öffne die Apple-App Dateien und gehe zu Downloads.
2. Tippe einmal auf die heruntergeladene ZIP-Datei – das iPad entpackt automatisch einen neuen Ordner.
3. Öffne den entpackten Ordner. Darin siehst du das App-Paket ⁠MikWrite.swiftpm⁠ (erkennbar am Swift-Playgrounds-Symbol).
Schritt 4: Projekt in Swift Playgrounds öffnen & ausführen
1. Tippe in der Dateien-App direkt auf ⁠MikWrite.swiftpm⁠.
(Falls sich ein Vorschaufenster öffnet, tippe oben rechts auf das Teilen-Symbol und wähle „In Swift Playgrounds öffnen“).
2. Swift Playgrounds lädt nun alle Quellcode-Dateien.
3. Tippe oben rechts (oder in der Seitenleiste) auf den blauen/weißen ⁠▶⁠-Button (Ausführen).
4. Nach wenigen Sekunden Kompilierezeit startet MikWrite im Vollbildmodus auf deinem iPad!
Schritt 5: Eigene Änderungen am Swift-Code vornehmen (optional)
In Swift Playgrounds kannst du den gesamten Code jederzeit einsehen und anpassen:
￼ Tippe oben links auf das Seitenleisten-Symbol, um zwischen den einzelnen ⁠.swift⁠-Dateien zu wechseln.
￼ Nach jeder Änderung genügt ein erneuter Tipp auf ⁠▶⁠, um deine Anpassung sofort live zu testen.
📖 Kurzanleitung zur Nutzung von MikWrite
1. Starter-Test: Nach dem ersten Start ist bereits ein Starter-Zeichensatz aktiv – tippe links deinen Text ein und beobachte live die Umwandlung auf dem A4-Blatt.
2. Eigene Handschrift anlegen: Öffne Buchstaben trainieren, um einzelne Zeichen direkt in der App einzuzeichnen, oder nutze Vorlagenblatt, um alle 80 Zeichen bequem in Goodnotes auszufüllen und als PDF zurückzulesen.
3. Schreibschrift anpassen: Aktiviere in der Seitenleiste Schreibschrift (Verbunden) und passe Verbindungs-Schwung, Neigung und Unordentlichkeit an.
4. Exportieren & Freischalten: Wähle oben rechts zwischen ⁠.goodnotes⁠, bearbeitbarem PDF, Standard-PDF oder PNG. Nach dem Abschließen des ersten Textes kann die App über einen gültigen Lizenzschlüssel wieder entsperrt werden.
📂 Projektstruktur
📄 Lizenz
Dieses Projekt steht unter der MIT-Lizenz – siehe LICENSE für Details.
