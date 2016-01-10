# Setup Entwicklungsumgebung 

## Git
Zunächst wird die Git Runtime benötigt. SourceTree hilft beim Arbeiten mit Git. Wichtiger Bestandteil der Git Runtime ist die Git Bash. Damit können verschiedene Kommandos, die man sonst nur in Linux Umgebungen zur Verfügung hat, ausgeführt werden. 
Folgende Schritte sind notwendig: 

1. Ausführen von Git-2.7.0-64-bit.exe
2. Ausführen von SourceTreeSetup_1.7.0.32509.exe

## Github
1. Account erstellen 
2. SSH Key generieren und in den Settings hinterlegen. Eine Anleitung gibt es hier: [https://help.github.com/articles/generating-ssh-keys/](https://help.github.com/articles/generating-ssh-keys/)
* Für alle Kommandos die Git Bash verwenden
* Step 3 ist nicht notwendig!

## Git Repository clonen
1. Source Tree starten und Neues Repository -> Von URL klonen
2. Quell-URL: URL von https://github.com/fisch3r/ebm.prototype kopieren
3. Ziel-Pfad wählen und anschließen "Klone"

## Eclipse
1. Eclipse entpacken und starten. Als Workspace ein Verzeichnis wählen, nicht das Verzeichnis das zuvor als Ziel Pfad genutzt wurde!
2. Rechte Maustaste im Project Explorer -> Import -> Import...
3. Unter Maven -> Existing Maven Projects auswählen und mit Next bestätigen
4. Als Root-Directory den zuvor gewählten Ziel-Pfad nutzen
5. Es sollte ein Projekt gefunden werden, anschließend Finish wählen

## Starten
1. Startkonfiguration erstellen mit Run -> Run Configurations...
2. Rechte Maustaste auf Maven build -> New
3. Name: start backend
4. Base Directory: Browse Workspace... -> backend auswählen und bestätigen
5. Goals: spring-boot:run
6. Apply und dann Run wählen
7. Nach dem Start kann zukünftig immer mit der Konfiguration das Backend gestartet werden 
