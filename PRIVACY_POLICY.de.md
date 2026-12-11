# Kaimori — Datenschutzerklärung

[English](./PRIVACY_POLICY.md) | [繁體中文](./PRIVACY_POLICY.zh-TW.md) | [日本語](./PRIVACY_POLICY.ja.md) | [한국어](./PRIVACY_POLICY.ko.md) | [Español](./PRIVACY_POLICY.es.md) | [Português (Brasil)](./PRIVACY_POLICY.pt-BR.md) | **Deutsch** | [Français](./PRIVACY_POLICY.fr.md)

**Zuletzt aktualisiert:** 2026-12-08

---

## Ihre Daten gehören nur Ihnen

**Kaimori** basiert auf einer **Local-First**-Architektur. Wir respektieren Ihre Privatsphäre und entwickeln unsere App nach den Grundsätzen der Datenminimierung, ohne Tracking und ohne Werbung.

### 1. Rein lokaler Modus (abgemeldet)
- Wenn Sie sich nicht anmelden, verbleiben alle Kategorien, Produktnamen, Marken, Fotos, Bewertungen, Notizen, Preisverläufe und Einkaufslisteneinträge (einschließlich Quellenhinweisen und Referenzlinks), die Sie in Kaimori anlegen, **ausschließlich auf Ihrem Gerät** und werden niemals an externe Server übertragen.

### 2. Optionale Anmeldung und Cloud-Synchronisierung (Kaimori Pro)
- **Kontoinformationen (Datenminimierung):** Wenn Sie sich mit Apple oder Google anmelden, speichern wir in Google Firebase ausschließlich Ihre Benutzerkennung (User ID) sowie Ihre optionale E-Mail-Adresse (Apple „E-Mail-Adresse verbergen“ wird unterstützt). Wir erheben und speichern **keinen** Klarnamen in unserer Datenbank.
- **Geräteübergreifende Cloud-Synchronisierung:** Wenn Sie angemeldet sind und **Kaimori Pro** abonnieren, werden Ihre Kategorien, Produkteinträge, Preisverläufe, Einkaufslisteneinträge (einschließlich Quellenhinweisen und Referenz-URLs) sowie komprimierte Vorschaubilder über verschlüsselte Verbindungen in Ihren isolierten Bereich bei Google Firebase (Cloud Firestore und Cloud Storage) synchronisiert – ausschließlich für Ihren eigenen geräteübergreifenden Zugriff und zur Datensicherung.
- **Abonnementprüfung:** Beim Abschluss oder Wiederherstellen eines Abonnements werden Transaktionsbelege des Stores serverseitig geprüft, um Ihre Kaimori-Pro-Berechtigung und Ihr monatliches KI-Guthaben zu bestätigen.

### 3. Optionale KI-Schnellerfassung und Freigabe-Import (Verpackungen, Kassenbons, Links und Screenshots)
- **Lokale Vorprüfung und Metadaten-Auslesung:** Wenn Sie ausdrücklich einen KI-Scan oder einen Freigabe-Import auslösen, werden Bilder zunächst offline auf Ihrem Gerät auf Bildschärfe und Kassenbon-Merkmale vorgeprüft. Bei geteilten Produktlinks werden öffentlich zugängliche Seitentitel und Beschreibungen direkt von Ihrem Gerät abgerufen (ohne serverseitiges Scraping).
- **Cloud-Erkennung ohne Modelltraining:** Erst nachdem Sie die KI-Erkennung ausdrücklich ausgelöst und die Vorprüfung bestanden haben, werden das komprimierte Bild und/oder geteilter Text, Seitentitel/-beschreibung sowie die Referenz-URL verschlüsselt an Google Cloud Vertex AI (Gemini) übermittelt, um Produktname, Marke, Kategorie, Preis, Quellenhinweis oder Kassenbon-Positionen auszulesen. **Ihre Bilder und geteilten Inhalte werden ausschließlich zur Rückgabe der Erkennungsergebnisse verwendet und niemals zum Training von KI-Modellen eingesetzt.**
- **KI-Guthabenbuch und Missbrauchsschutz:** Zur genauen Verwaltung Ihres KI-Guthabens und zur Verhinderung von Missbrauch führt der Server unter Ihrem Konto ein ausschließlich für Sie lesbares Guthabenprotokoll (wird bei Kontolöschung mitgelöscht) und bewahrt anonymisierte Systemprotokolle (ohne Produktdetails, Fotos oder personenbezogene Daten) für einen begrenzten Zeitraum (30 Tage) auf. Um den wiederholten Missbrauch des einmaligen kostenlosen Testkontingents zu verhindern, wird bei dessen Einlösung ein nicht umkehrbarer kryptografischer Hashwert (ohne wiederherstellbare personenbezogene Daten) gespeichert.

### 4. Kein Tracking, keine Werbe-SDKs, kein Datenverkauf
- Kaimori **verfolgt Sie nicht** über andere Apps oder Websites hinweg (Tracking = Nein) und **enthält keine** Werbe-SDKs oder Verhaltens-Tracking-Frameworks von Drittanbietern.
- Wir verkaufen oder vermieten Ihre personenbezogenen Daten oder Einkaufsaufzeichnungen niemals an Dritte.

### 5. Geräteberechtigungen
- **Kamera und Fotomediathek (optional):** Werden ausschließlich verwendet, wenn Sie Produktfotos aufnehmen oder auswählen oder einen KI-Verpackungs- bzw. Kassenbon-Scan starten.
- **Lokale Mitteilungen (optional):** Werden ausschließlich verwendet, wenn Sie die Option „Erinnerung für ausstehende Bewertung nach 3 Tagen“ aktivieren; die Planung erfolgt lokal ohne externen Push-Server.
- **Dateiexport und -import (optional):** Beim Exportieren oder Importieren von JSON-Sicherungen werden Dateien direkt über die System-Dateien-Oberfläche unter Ihrer Kontrolle verarbeitet.

### 6. Löschung von Konto und Daten
- Sie können Ihr Konto sowie alle in der Cloud gespeicherten Kategorien, Produkte, Preisaufzeichnungen, Einkaufslisteneinträge, Guthabenprotokolle und Fotos jederzeit direkt in der App unter **Menü & Einstellungen → Kontoverwaltung → Konto und Cloud-Daten löschen** dauerhaft entfernen und dabei wählen, ob Ihre lokalen Gerätedaten erhalten bleiben oder ebenfalls gelöscht werden sollen.

### 7. Kontakt
Bei Fragen zu dieser Datenschutzerklärung wenden Sie sich bitte über [Kaimori Support Issues](https://github.com/CypressKuo/kaimori-support/issues) an uns.
