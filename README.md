# Raspberry Pi – RFID/NFC Projekt

## Über das Projekt

Das war mein erstes eigenes Projekt mit einem Raspberry Pi. Ich wollte herausfinden, wie RFID-Chips funktionieren und ob ich die Informationen eines vorhandenen Chips auf einen anderen übertragen kann, damit dieser ebenfalls zum Öffnen einer Tür verwendet werden kann.

Als Grundlage habe ich einen Guide von Core Electronics verwendet und versucht, die einzelnen Schritte selbst nachzuvollziehen und umzusetzen.

**Verwendeter Guide:**

[PiicoDev RFID Module – Guide for Raspberry Pi](https://core-electronics.com.au/guides/piicodev-rfid-module-guide-for-raspberry-pi/)

## Verwendete Hardware

- Raspberry Pi 4 Model B
- PiicoDev RFID Module (NFC 13.56 MHz)
- PiicoDev Cable 50mm
- PiicoDev Adapter for Raspberry Pi
- MIFARE Classic 1K RFID-Tags
- microSD-Karte (zuvor für eine Nintendo Switch verwendet)
- SD-Kartenleser und -schreiber
- Offizielles Raspberry Pi Netzteil (USB-C)

  ## Bilder

### Hardware-Aufbau
![Platzhalter Hardware-Aufbau](bilder/platzhalter_hardware_aufbau.png)

## Verwendete Software

- Raspberry Pi OS
- Raspberry Pi Imager
- Raspberry Pi Connect
- Python und Thonny IDE
- PiicoDev-Bibliotheken

## Umsetzung

Zuerst habe ich Raspberry Pi OS mit dem Raspberry Pi Imager auf meine microSD-Karte geschrieben. Die Karte hatte ich vorher für meine Nintendo Switch verwendet. Anschließend habe ich sie in den Raspberry Pi eingesetzt und das offizielle Netzteil angeschlossen.

Anfangs habe ich den Raspberry Pi mit einem Bildschirm, einer Tastatur und einer Maus verwendet. Da mir das auf Dauer zu umständlich war, habe ich mich nach einer anderen Möglichkeit umgesehen und bin auf Raspberry Pi Connect gestoßen.

Damit konnte ich anschließend über meinen normalen Computer und einen Browser auf den Raspberry Pi zugreifen und ihn fernsteuern.

Danach habe ich den PiicoDev Adapter am Raspberry Pi angebracht, und das RFID-Modul mit dem 50-mm-Kabel angeschlossen.

## Python und RFID

Für die ersten Versuche habe ich Thonny und die PiicoDev-Bibliotheken verwendet.

Den Python-Code habe ich nicht selbst geschrieben, da meine Programmierkenntnisse aus der Umschulung dafür noch nicht ausgereicht haben. Ich habe mich an den Beispielen aus dem Guide orientiert und diese ausprobiert.

Das Erkennen der RFID-Tags und das Auslesen ihrer UIDs haben nach einigen Versuchen funktioniert.

Mein ursprüngliches Ziel war es, die UID und weitere Informationen eines vorhandenen RFID-Chips auszulesen und auf einen anderen Chip zu übertragen.

Die UID befindet sich bei MIFARE Classic im Herstellerblock (Block 0, Sektor 0). Bei normalen MIFARE Classic Tags lässt sie sich allerdings nicht einfach verändern.


### RFID-Auslesen
![Platzhalter RFID-Auslesen](bilder/platzhalter_rfid_auslesen.png)


## Probleme und Fehlersuche

### Problem mit der Installation der Python-Bibliotheken

Bei der Installation der benötigten PiicoDev-Bibliotheken über `pip` bin ich auf die Fehlermeldung `externally-managed-environment` (PEP 668) gestoßen.

Zunächst wusste ich nicht genau, was diese Fehlermeldung bedeutet. Nach etwas Recherche habe ich herausgefunden, dass Raspberry Pi OS die systemweite Python-Installation schützt. Dadurch soll verhindert werden, dass man mit `pip` versehentlich wichtige Systempakete verändert.

### Mein Lösungsansatz

Ich habe mich daraufhin mit virtuellen Python-Umgebungen beschäftigt. Dabei habe ich gelernt, dass man damit eine getrennte Python-Umgebung erstellen kann, in der sich eigene Bibliotheken installieren lassen, ohne die systemweite Python-Installation zu verändern.

Dazu habe ich verschiedene Schritte ausprobiert:

1. Zunächst habe ich die benötigten Pakete für virtuelle Umgebungen installiert.
2. Anschließend habe ich mit `python3 -m venv ~/piicodev-env` eine eigene virtuelle Umgebung erstellt.
3. Mit `source ~/piicodev-env/bin/activate` habe ich diese aktiviert.
4. Danach habe ich versucht, die benötigten PiicoDev-Bibliotheken innerhalb dieser Umgebung zu installieren.
5. Zusätzlich musste ich mich damit beschäftigen, wie Thonny den richtigen Python-Interpreter verwendet, damit die installierten Bibliotheken auch dort verfügbar sind.

Nach einigen Versuchen und Anpassungen konnte ich die Installationsprobleme beheben.

### Ergebnis

Anschließend konnte ich die RFID-Tags erfolgreich erkennen und ihre UIDs auslesen.

Das Schreiben eigener Daten auf die Tags hat dagegen leider nicht funktioniert. Diesen Teil des Projekts konnte ich nicht abschließen.

Durch die Fehlersuche habe ich mich zum ersten Mal näher mit virtuellen Python-Umgebungen, der Paketverwaltung unter Linux und der Verbindung zwischen einer Python-Umgebung und einer IDE beschäftigt.

## Mein Fazit

Auch wenn ich nicht alle Ziele des Projekts erreichen konnte, habe ich einiges dazugelernt.

Ich habe zum ersten Mal einen Raspberry Pi selbst eingerichtet, zusätzliche Hardware angeschlossen und erste Erfahrungen mit Python und der Thonny IDE gesammelt.

Besonders interessant fand ich die Fehlersuche bei der Installation der Python-Bibliotheken. Dabei habe ich mich mit virtuellen Python-Umgebungen beschäftigt und besser verstanden, warum Linux bestimmte Bereiche der Python-Installation schützt und wie man mit solchen Einschränkungen umgehen kann.

Auch die Einrichtung von Raspberry Pi Connect war für mich hilfreich, da ich dadurch gelernt habe, den Raspberry Pi über das Netzwerk von meinem normalen Computer aus zu steuern.

Das Auslesen der RFID-Tags hat am Ende funktioniert. Das Schreiben eigener Daten auf die Tags konnte ich dagegen nicht erfolgreich umsetzen.

Insgesamt war das Projekt eine gute Möglichkeit, praktische Erfahrungen zu sammeln, selbstständig nach Lösungen zu suchen und mich mit Themen auseinanderzusetzen, die über den bisherigen Unterricht hinausgehen.
