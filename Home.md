Welcome to the fieldmon wiki!

* Kleinere Bugs
  * Webdav-URL: Config-Option fehlt: Port ergänzen.
  * Z.T. Suchen und aktualisieren fehlerhaft implementiert.
  * Z.T. kleine Probleme beim Flashen der ESP32 (Major / Minor setzen; Retry-Mechanism)

* Refactorings
  * Test-Möglichkeit für fieldmon ohne MQTT-Broker
  * Automatisierte Tests ???
  * Projekte in einem Repo organisieren (Angular: Fieldmon, Python: StoneAggregator, StoneSimulator, Flashtool, Docker: env)
  * Was macht der MQTT-Adapter? (Aufteilung Funktionalität fachliche Services <-> Adapter)

* Features
  * Such nach Steinen im Graph
  * Nur eine Force pro Stein
  * UX und UI nach Absprache mit Darstellern optimieren.
  * Filtern der Geräte (Signalstärke, Bekannt (d.h. Name), usw.)
  * Suche nach offline Geräten.
  * PWA / Installation
  * zlib-compressed MQTT
  * Error-Log / kaputtes JSON
  * Deutsche Texte, Lokalisierung

* Fehlende Screens:
  * Smartphone-Registrierung.
  * Benutzer-Verwaltung (aktuell nicht wichtig)

* Ideensammlung
  * ESP32-Installation mit WebUSB