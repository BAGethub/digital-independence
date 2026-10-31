# Memory Engine – Datenschutz & lokale Datenspeicherung

Bei **Memory Engine** werden Datenschutz und lokale Datenspeicherung nach folgenden Grundsätzen gehandhabt.

> **Kurz gesagt:** „Lokal“ bedeutet, dass Ihre Notizdateien auf Ihrem Computer liegen – es bedeutet **nicht**, dass alle Funktionen vollständig offline arbeiten.

## 1. Lokale Speicherung der Notizen

- **Speicherort und Format:** Ihre Notizen und Arbeitskontexte werden direkt auf Ihrem Computer in gewöhnlichen **Markdown-Dateien (`.md`)** gespeichert.
- **Lokales Dashboard:** Das Dashboard läuft als lokale Benutzeroberfläche auf Ihrem Gerät.
- **Dateneigentum:** Sämtliche Notizdateien bleiben Ihr Eigentum. Auch wenn Sie die Nutzung beenden oder die Software deinstallieren, verbleiben Ihre erstellten Notizen auf Ihrem Rechner.
- **Kein automatischer Upload zum Entwickler:** Der Verkäufer/Entwickler von Memory Engine erhält durch die Installation oder Nutzung keine Kopie Ihrer lokalen Notizen.

## 2. Wann Daten übertragen werden (Grenzen von „lokal“)

| Anlass | Ziel | Was übertragen wird |
|--------|------|---------------------|
| KI-Funktionen (Sitzungen zusammenfassen, Fakten verifizieren, Speicher abfragen) | Der von Ihnen gewählte KI-Anbieter (z. B. Anthropic oder OpenAI) | Der für die konkrete Aufgabe erforderliche Inhalt |
| Lizenzaktivierung und regelmäßige Re-Verifizierung | Lizenzserver | Abgeleitete Geräte-ID und Softwareversion – **nicht** der Inhalt Ihrer Notizen |
| Update-Prüfung | Update-Dienst | Anfrage nach verfügbaren Aktualisierungen |

- **KI-Verarbeitung (AI Provider):** Wenn Sie intelligente Funktionen nutzen, wird der für die Aufgabe nötige Inhalt an den ausgewählten KI-Anbieter übertragen. Die Datenverarbeitung richtet sich nach den Nutzungs- und Datenschutzbestimmungen Ihres dortigen Kontos.
- **Lizenzaktivierung und Re-Verifizierung:** Zur Aktivierung und regelmäßigen Lizenzprüfung stellt das System eine Verbindung zum Lizenzserver her.
- **Updates:** Das System verbindet sich mit dem Update-Dienst, um verfügbare Aktualisierungen zu prüfen.

## 3. Umgang mit vertraulichen Daten und Sicherheit

- **Maskierung von Geheimnissen:** Memory Engine enthält Mechanismen, um vertrauliche Daten (wie Geheimnisse) vor der Übertragung an das KI-Modell zu maskieren. Dennoch sollten Sie keine vertraulichen Informationen leichtfertig in Chats eingeben.
- **Keine Passwörter oder Lizenzschlüssel in Chats:** Passwörter, API-Schlüssel oder Lizenzschlüssel dürfen **nicht** in KI-Chat-Sitzungen eingegeben werden. Der Lizenzschlüssel wird ausschließlich manuell in den Einstellungen des Dashboards unter *Settings > License* eingetragen.
- **Ordner- und Kundentrennung:** Sie können unterschiedliche Arbeitsbereiche definieren, um Notizen verschiedener Projekte oder Kunden voneinander zu trennen. Dies stellt jedoch **keine automatische Verschlüsselung** dar. Personen mit Lesezugriff auf Ihren Computer können die lokalen Markdown-Dateien im Rahmen der üblichen Betriebssystem-Rechte einsehen.

## Siehe auch

- [KI-Features & KI-Backend](../../kurs/03-filesharing-und-groupware/05-ki-features.md) – Cloud-KI vs. lokale Modelle mit Ollama
- [Geheimnisse schützen](../server-hardening/04-geheimnisse-schuetzen.md) – Umgang mit Passwörtern und API-Schlüsseln
- [Benutzer, Gruppen und Berechtigungen](../linux_basics/03-users-groups-permissions.md) – wer welche Dateien lesen darf
- Glossar: [Datensouveränität](../glossar.md#datensouveränität), [Datenschutz](../glossar.md#datenschutz), [LLM](../glossar.md#llm-large-language-model)
