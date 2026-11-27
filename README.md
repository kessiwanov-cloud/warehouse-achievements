# Achievement Archive
1. Neues öffentliches GitHub-Repository `warehouse-achievements` erstellen.
2. Alle Dateien und Ordner aus diesem Paket in dessen Hauptverzeichnis hochladen.
3. Settings → Pages → Deploy from a branch → main / (root) → Save.
4. Die dort angezeigte URL in Discord verlinken.

Spielernamen und Bildpfade in players.json ändern, IDs beibehalten. Das Platzhalteremblem durch das Original ersetzen und image in achievements.json anpassen.

Freischaltung: In unlocks.json einen Eintrag ergänzen, z. B. (nur Beispiel, nicht tatsächlich eingetragen):
[{"playerId":"player-1","achievementId":"neon-christmas-2026","date":"2026-11-29"}]
Optional character hinzufügen. Keine doppelten Einträge für dieselbe Spieler-/Erfolgskombination. Die Spielleitung prüft Zeitraum und Voraussetzungen manuell. Geheime Voraussetzungen niemals vorzeitig in öffentliche JSON-Dateien schreiben. Die Webseite hat keine Anmeldung; alle veröffentlichten Daten sind öffentlich. Lokal über `python -m http.server 8000` im Ordner starten und http://localhost:8000 öffnen. Doppelklick auf HTML funktioniert wegen JSON-Fetch möglicherweise nicht.
