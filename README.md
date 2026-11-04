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

Bei der Installation der benötigten Python-Bibliotheken bin ich auf Schwierigkeiten gestoßen. Unter anderem erhielt ich bei der Installation über `pip` die Fehlermeldung `externally-managed-environment` (PEP 668).

Daraufhin habe ich mich über die Fehlermeldung informiert und verschiedene Lösungen ausprobiert. Dabei habe ich mich auch mit virtuellen Python-Umgebungen und der Paketverwaltung von Thonny beschäftigt.

Nach mehreren Versuchen konnte ich die Installationsprobleme beheben und die RFID-Tags erfolgreich auslesen.

Das Schreiben eigener Daten auf die Tags hat dagegen leider nicht funktioniert. Diesen Teil des Projekts konnte ich nicht abschließen.

## Mein Fazit

Auch wenn nicht alles wie geplant funktioniert hat, habe ich einiges gelernt.

Ich habe zum ersten Mal einen Raspberry Pi selbst eingerichtet, ein Betriebssystem auf eine microSD-Karte geschrieben und zusätzliche Hardware angeschlossen.

Außerdem habe ich gelernt, wie man einen Raspberry Pi über das Netzwerk fernsteuert und wie man mit Python-Bibliotheken und Installationsproblemen umgeht.

Es war mein erstes Projekt dieser Art und eine gute Möglichkeit, neben meiner Umschulung praktische Erfahrungen zu sammeln.
