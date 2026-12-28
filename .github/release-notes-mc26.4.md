# WRN-API für Minecraft 26.4

Diese Ausgabe aktualisiert WRN-API 1.0 für Minecraft 26.4 und Java 25.

- Spigot-API und Plugin-Deskriptor auf 26.4 aktualisiert. Ältere Server, zum Beispiel 26.3, laden diese Ausgabe nicht; dort die Ausgabe `mc26.3` weiterverwenden.
- Der Entwicklermodus erkennt jetzt auch 26.4-/26.4.x-Plugins, zum Beispiel LifeCore 2.2.0. Die Ausgabe `mc26.3` stuft diese Plugins als nicht unterstützt ein. 26.3-/26.3.x- und 1.21-/1.21.x-Versionen bleiben erlaubt. Ähnliche Versionspräfixe wie 26.40 werden abgelehnt.
- Java 25 wird zum Bauen und Ausführen benötigt.

## Installation

Server stoppen und vorhandene Plugin-Daten sichern. Die alte WRN-API-JAR im Ordner `plugins/` durch `wrn-api-1.0.jar` ersetzen und den Server neu starten. LifeCore ab 2.1.1 benötigt diese aktuelle WRN-API zusätzlich zu seiner eigenen JAR.

`SHA256SUMS` enthält die Prüfsumme genau dieser Release-JAR. Der Release-Tag `mc26.4` kennzeichnet die Minecraft-Kompatibilität; die interne Plugin-Version bleibt 1.0.

## Prüfung

Der Release-Workflow baut den getaggten Quellstand mit Java 25 und führt `mvn clean verify` einschließlich fünf Regressionstests zur Versionsprüfung aus. Er veröffentlicht die daraus erzeugte JAR. Ein manueller Server-/Mehrspielertest wurde nicht durchgeführt.
