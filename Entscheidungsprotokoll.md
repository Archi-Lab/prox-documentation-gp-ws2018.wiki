In diesem Abschnitt wurden wichtige Entscheidungen zu Architektur, Design und Technologie getroffen.

# Architekturentscheidungen
Beim konzipieren einer Softwarearchitektur werden nicht-funktionale Anforderungen von wichtigen Stakeholdern wie z. B. Skalierbarkeit, Wartbarkeit, Wiederverwendbarkeit u. ä. in einer Abstraktion auf hoher Ebene eines Systems verwandelt. Auf dieser Ebene befinden sich vor allem technische und geschäftliche Erwartungen. Beantwortet hauptsächlich die Frage von „was“ für ein System entwickelt werden soll.

## Schichtenarchitektur
## Microservice-Architekturstil


# Designentscheidungen
Im Prozess des Softwaredesigns, werden unterschiedliche Muster und Prinzipien auf Codebasis betrachtet. Hierzu gehören Überlegungen im Umfang von Modulen, Klassen, Funktionszweck usw. Als Beispiel soll das [SOLID Prinzip](https://en.wikipedia.org/wiki/SOLID) hier aufgeführt werden. Beantwortet die Frage von „wie“ die einzelnen Komponenten des Systems entwickelt werden sollen.  

## Coding-Styleguides
Für die UI haben wir uns entschieden das [Angular Styleguide](https://angular.io/guide/styleguide) zu verwenden. Für die Domänenobjekte, die in Java unter der IntelliJ IDEA programmiert wurden, wurde folgender [Codestyle](https://github.com/Archi-Lab/ptb-codestyle) verwendet.

# Technologieentscheidungen
Während der Entscheidung was für ein System und wie das durch Code ausgedrückt wird stattfindet, werden Technologien dafür verwendet um diesen Wertschöpfungsprozess auf Entwickler- und Teamprozess-Ebene zu unterstützen. Diese Technologien sollen das Erledigen von den Aufgaben des Entwicklerteams erleichtern. Diese Beschreibung beschränkt sich hauptsächlich auf der Nutzung von digitalen Technologien. Dieser Abschnitt bewantwortet grundsätzlich die Frage „womit“ das System entwickelt werden soll.

## Migration von GitLab auf GitHub
Um alle von Git Versions-kontrollierte Code-Artefakte zentral zu lagern, brauchten wir einen Ablageort, einen sogenannten „Git Repository“, um diese zu  machen. Zu Anfang des Projekts entschieden wir uns das Repositorium in unsere [GitLab Gruppe PTB](https://fsygs15.gm.fh-koeln.de:8888/groups/PTB) zu verwenden, da diese schon reif in Verwendung war. Dieser Ablageort ist aber der Öffentlichkeit nicht zugänglich, deshalb kann es nur mit Passwort zugegriffen werden.

...

## Ablage der Dateien und Ordner auf Google Drive
Zu Anfang des Projekts, war es nötig Dateien und Ordner miteinander im Team zu teilen. Da viele von uns Google Accounts schon hatten, wurde die Entscheidung gefällt alles auf unserem gemeinsamen [Google Drive Ordner](https://drive.google.com/drive/folders/1ddv1JF1-l4N19GFMR10KKWxRdZXkLeAj?usp=sharing) zu speichern.
## Continuous Deployment auf Jenkins
https://gpbuild.archi-lab.io/

## Kommunikation im Team via Discord
Face-2-Face Kommunikation war seit Anbeginn unseres Projekts die höchste Priorität. Dies ist aber nicht immer möglich. Für Fälle wo trotzdem so schnell wie möglich in Form von Text-Chat oder Voice-Chat kommuniziert werden sollte, wurde [Discord](https://discordapp.com/) verwendet. Alles lief über unseren [Projekt-dedizierten Kanal](https://discord.gg/JtXRWb7).  

## Dokumentation mittels GitHub (Markdown)
Um das ganze Projekt zu dokumentieren, haben wir uns entschieden alles auf [GitHub](https://github.com/) zu erfassen. Der Vorteil davon ist, das mit der Markdownsprache ohne großen Aufwand „lebendige“ Dokumente erstellt werden können, die kontinuierlich, kollaborativ und Versions-kontrolliert weiter gepflegt werden können. Dazu soll die Projektdokumentation so nah am Code liegen wie möglich. Aus diesem Grund existiert auch das Git Repositorium [PTB Dokumentation](https://github.com/Archi-Lab/ptb-documentation).

## Zeichnen der Diagramme mittels draw.io
balb bla
https://www.draw.io/

## Whiteboard für das Verwalten von Teamaufgaben
....

## Entwicklung der Weboberfläche mittels Angular
....

## Containerisierung durch Docker
....

## Erzeugung von Backend-Applikationen mit Spring Boot
....

## Objekt-orientiertes Programmieren mit Java
...
