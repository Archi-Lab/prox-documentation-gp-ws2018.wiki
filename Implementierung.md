In diesem Abschnitt wird die Implementierung der einzelnen Komponenten des „PTB“-Projekts beschrieben.

Die Repositories zu den einzelnen Komponenten befinden sich unter den folgenden Links:
* [ptb-module-service](https://github.com/Archi-Lab/ptb-module-service)
* [ptb-project-service](https://github.com/Archi-Lab/ptb-project-service)
* [ptb-web-client](https://github.com/Archi-Lab/ptb-web-client)
* [ptb-service-discovery](https://github.com/Archi-Lab/ptb-service-discovery)
* [ptb-api-gateway](https://github.com/Archi-Lab/ptb-api-gateway)

---

# Backend
Lorem Ipsum

## Modul-Service
Lorem Ipsum ...[ptb-module-service](https://github.com/Archi-Lab/ptb-module-service)

## Project-Service
---

# Frontend (Web-Client)
Das Frontend basiert auf das Repository [ptb-web-client](https://github.com/Archi-Lab/ptb-web-client) und ist in der Programmiersprache [TypeScript](https://www.typescriptlang.org/) mithilfe des Frameworks [Angular](https://angular.io/) geschrieben. Zunächst werden in diesem Abschnitt die wesentlichen Frameworks und ihre Rolle im Frontend beschrieben. Anschließend wird die Projektstruktur vorgestellt. Dabei werden die einzelnen Elemente der Komponenten, Ressourcen und Services näher erläutert. Nach Erläuterung der Projektstruktur folgt ein Designabschnitt, der beschreibt, welches Designsystem für das Frontend verwendet wird. Am Ende wird das Frontend bzw. die Webplattform präsentiert und ein Ausblick für die Zukunft gegeben.

## Frameworks
Im Frontend werden hauptsächlich die beiden Frameworks [Angular](https://angular.io/) und [Angular 4 HAL](https://www.npmjs.com/package/angular4-hal) verwendet. Beide werden in den folgenden zwei Abschnitten näher behandelt.

### Angular
[Angular](https://angular.io/) ist ein TypeScript-basiertes Front-End-Webapplikationsframework, die als Rahmenbedingung festgelegt und von der vorherigen Guided Project Gruppe für die Entwicklung der Projekt- und Themenbörse verwendet wurde. Im Anbetracht dessen verwendeten wir für die Neuentwicklung der Webplattform weiterhin dasselbe genannte Framework. Wieso wir Angular für die Neuentwicklung die Weboberfläche der Projekt- und Themenbörse verwendeten, wurde im [Entscheidungsprotokoll](https://github.com/Archi-Lab/ptb-documentation/wiki/Entscheidungsprotokoll#neuentwicklung-der-weboberfl%C3%A4che-mittels-angular) festgehalten. Die genaue Angular Version die wir bei der Entwicklung des Frontends verwendet haben ist 7.1.4, da es sonst bei einer neueren Version zu einer Kompatibilitätsstörung mit Angular 4 HAL kam. Das Angular Framework wurde als grundlegendes Rahmenwerk für die Entwicklung des Frontends verwendet. Das heißt, dass die Kommunikation zwischen den TypeScript- und HTML-Dateien im Frontend mittels der bereitgestellten Funktionen von Angular geregelt wird. Wie genau Angular bei der Entwicklung eingesetzt wurde, wird im unteren Abschnitt [Struktur und Kommunikation](https://github.com/Archi-Lab/ptb-documentation/wiki/Implementierung#struktur-und-kommunikation) verdeutlicht.

### Angular 4 HAL
[Angular 4 HAL](https://www.npmjs.com/package/angular4-hal) ist ein HAL/JSON-HTTP-Client Framework für die einfache Interaktion zwischen einem Angular basierten Webplattform und einer Spring Data Rest API. Wie beim Angular Framework, wurde auch dieses Framework von der vorherigen Guided Project Gruppe für die Entwicklung der Projekt- und Themenbörse verwendet. Aufgrund dessen und weil wir zu der Entwicklungszeit keine sinnvolleren und besseren Frameworks für die Kommunikation zwischen dem Frontend und Backend gefunden haben, haben wir uns für dieses Framework entschieden. Die genaue Angular 4 HAL Version die wir bei der Entwicklung des Frontends verwendet haben ist 7.7.0. Der hauptsächliche Einsatzgebiet des Angular 4 HAL Frameworks im Frontend wird im unteren Abschnitt [Struktur und Kommunikation](https://github.com/Archi-Lab/ptb-documentation/wiki/Implementierung#struktur-und-kommunikation) beschrieben.


## Struktur und Kommunikation
Das Frontend besteht hauptsächlich aus den drei Elementen: [Komponenten](https://angular.io/guide/architecture-components), Ressourcen und [Services](https://angular.io/tutorial/toh-pt4). Komponenten repräsentieren und kontrollieren einen festgelegten Bereich der Nutzersicht. Services werden hauptsächlich dazu verwendet, um externe Daten für Ressourcen zu erhalten, damit diese durch die Komponenten in der Nutzersicht angezeigt werden können. Die Komponenten, Ressourcen und Services, die wir bei uns im Frontend verwenden, und deren Kommunikation zueinander werden in den nächsten drei Abschnitten näher behandelt.

Die Ordner- bzw. Projektstruktur des Frontends (Verzeichnis /app) ist wie folgt aufgebaut:
* **components** (Enthält alle Komponenten)
  * _Komponente_ (Eine bestimmte Komponente, die aus einem TypeScript-, SCSS-, HTML- und Test-File besteht)
  * ...
* **core** (Enthält alle Komponenten, Services und andere Funktionalitäten, von denen in der gesamten App nur eine einzige Instanz (Singleton) existiert)
  * _Kern Komponente_
  * ...
  * services (Enthält alle Services)
* **shared** (Enthält alle Komponenten, Direktiven, Pipes und Modelle, die über die gesamte Anwendung hinweg geteilt werden (außer Singletons))
  * hal-resources (Enthält alle Resourcen)
  * ...

### Komponenten
Im Frontend verwenden wir die folgenden neun Komponenten:
* **home** (Startseite)
* **project-details** (Detail-Ansicht der Projekte)
* **project-dialog** (Pop-Up Fenster bei der Projekterstellung)
* **project-list** (Projektseite)
* **study-course-details** (Detail-Ansicht der Studiengänge)
* **study-course-list** (Studiengangseite)
* **footer**
* **header**
* **app** (Vom Angular Framework festgelegte Hauptkomponente)

Der Zugriff auf die einzelnen Komponenten geschieht übers [Routing](https://angular.io/tutorial/toh-pt5). Damit kann über die Webplattform dynamisch navigiert werden. Da project-dialog ein Pop-Up Fenster ist, wird dieser mit Hilfe MatDialog in project-list aufgerufen. Mit dem MatDialog-Service können Pop-Up Fenster mit Material Design-Stilen und -Animationen geöffnet werden. Der Footer wurde erzeugt, besitzt jedoch noch keinen Inhalt. Der Header wird durchgängig auf jeder Seite verwendet. Der Zweck, Nutzen und die Aufgabe der einzelnen Komponenten werden im unteren Abschnitt [Ergebnis](https://github.com/Archi-Lab/ptb-documentation/wiki/Implementierung#ergebnis) beschrieben.

### Ressourcen
Die Ressourcen im Frontend spiegeln die Entities im Backend wieder. Das heißt, dass wir im Frontend die Folgenden Ressourcen besitzen:
* Projects (Projekte)
* Study-Course (Studiengänge)
* Module (Module)

Projekte und Module bestehen beide aus den Standard-Attributen (Name und Beschreibung inkl. Status bei Projekte). Studiengänge besitzen zusätzlich neben den Standard-Attributen (Name und Akademischer Grad) noch eine Beziehung zu den Modulen. Um die Relation zwischen den zwei Entitäten im Frontend abzubilden, wird das Angular 4 HAL Framework verwendet. Das Framework wird grundsätzlich auch für die Spiegelung der Entities auf Ressourcenebene im Frontend verwendet. Das heißt, dass jede erstellte Ressource zunächst einmal vom Angular 4 HAL bereitgestellten Resource-Klasse erbt, da diese Superklasse Methoden zu den Relationen einer Ressource bzw. Entity zur Verfügung stellt. Somit kann beispielsweise über die Methode getRelationArray() die Beziehung zwischen Studiengänge und Module im Frontend-Ebene ausgedrückt werden. Das heißt, dass beim Aufruf der Methode die Module eines bestimmten Studiengangs zurückgegeben werden können. Im Folgenden ist zusehen, wie das Entity Studiengang im Frontend mit Hilfe des Angular 4 HAL Frameworks implementiert ist.

**Studiengang-Ressource Implementierung im Frontend:**
![studycourse-resource](https://i.imgur.com/xJPQy2R.png)

**JSON-Darstellung der Studiengang Entity:**
![studycourse-json](https://i.imgur.com/xao1PMA.png)

Anhand der beiden oberen Abbildungen kann festgehalten werden, wie eine Entität und dessen Relationen im Frontend mit Hilfe des Angular 4 HAL Frameworks implementiert werden. Die beiden zusätzlichen Attribute studyDirection und parentStudyCourse werden momentan weder im Frontend noch im Backend sinnvoll verwendet.

### Services
Da im Backend Daten bezüglich Projekte, Studiengänge und Module in drei unterschiedlichen Schnittstellen zur Verfügung stehen, implementierten wir drei Services im Frontend, um darauf zuzugreifen, und zwar:
* Project-Service
* Module-Service
* Study-Course-Service

Für die Implementierung der einzelnen Services verwendeten wir das Angular 4 HAL Framework. Jeder implementierte Service erbt dabei von der Superklasse RestService mit der dazugehörigen Ressource. Im Konstruktor des Services wird lediglich der Konstruktor vom RestService aufgerufen unter Angabe der Schnittstelle und Ressource (siehe untere Abbildung). Die RestService-Klasse stellt dabei eine vielzahl von Methoden bereit, wie beispielsweise CRUD- und Filter-Methoden, auf die mittels des erstellten Services zugegriffen werden kann. Die Implementierung des Study-Course-Service mittels Angular 4 HAL ist in der unteren Abbildung dargestellt.

**Implementierung des Study-Course-Service mittels Angular 4 HAL:**
![studycourse-service](https://i.imgur.com/XVjNXvU.png)

Eigene Filter-Methoden im Backend werden ebenfalls mit Hilfe Angular 4 HAL im Frontend aufgerufen, wie es bei der obigen dargestellten Methode findByAcademicDegree zusehen ist. Insgesamt besitzen wir im Backend zwei Filter-Methoden, und demnach auch zwei Methoden für den Zugriff im Frontend, und zwar, findByAcademicDegree (Filterung der Studiengänge nach dem akademischen Grad) und findByStatus (Filterung der Projekte nach deren Status).

### Kommunikation zwischen den Elementen
Um beispielsweise alle verfügbaren Studiengänge vom Backend in unserem Frontend dynamisch anzuzeigen, müssen die Daten vorher mittels des Study-Course-Service in der entsprechenden study-course-list Komponente geladen, dem StudyCourse-Ressource Array zugeordnet und im HTML hinzugefügt werden. Die Kommunikation zwischen den drei Elementen wird im Folgenden in drei Schritten näher erläutert:

1. **Studiengänge aus dem Backend herbeiholen:** Hierfür bietet Angular 4 HAL in seiner RestService-Klasse die Methode getAll() an, die mittels des entsprechenden Services aufgerufen werden kann. In unserem Fall wäre es die StudyCourse-Service, die wir vorher im Konstruktur der study-course-list Komponente laden.

2. **Herbeigeholte Studiengänge in StudyCourse-Ressource Array speichern:** Um die herbeigeholten Studiengänge im Frontend zu persistieren, müssen diese mittels der subscribe-Methode an dem entsprechenden Array zugeordnet werden. Mehr dazu: [Observables & Subscribing](https://angular.io/guide/observables)

Die beiden oberen Schritte sind in der folgenden Abbildung dargestellt:

![get-studycourses](https://i.imgur.com/PCYzZHv.png)

3. **Die Inhalte aus dem StudyCourse-Ressource Array in der Nutzersicht anzeigen:** Dafür iterieren wir in der entsprechenden HTML-Datei über die StudyCourse-Ressource Array mittels [*ngFor](https://angular.io/guide/displaying-data) und greifen somit auf die Attribute der einzelnen Studiengänge zu, um sie anzuzeigen. Der ganze Prozess ist in der folgenden Abbildung dargestellt:

![show-data](https://i.imgur.com/HBBRlTO.png)

Die drei genannten Schritte erläutern die Hauptkommunikationsart in unserem Frontend zwischen den Komponenten, Ressourcen und Services.

## Design
In diesem Abschnitt wird auf Material- und Responsive Design eingegangen, da wir beide Methodiken in unserem Frontend verwendet haben. Dabei wird nicht jede Einzelheit beschrieben, sondern nur die nennenswerten die zu berücksichtigen sind.

### Material Design
Das Design des Frontends basiert fast vollständig auf das [Material Design für Angular](https://material.angular.io/) von Google. Wir haben uns für das Material Design entscheiden, weil diese direkt vom Angular Framework unterstützt wird und uns viel CSS-Arbeit abnimmt. UI-Elemente, die nicht auf das Material Design basieren, sind die Titel, Status-Tags (Laufend, Abgeschlossen, Geplant) eines Projekts und der Header. Diese wurden selbstständig mittels CSS designed. Zu den besonderen Material Design Komponenten, die wir im Frontend verwendet haben, zählen:
* **[Material Card](https://material.angular.io/components/card/overview):**
Für die Darstellung der Informationen auf jeder Seite (bspw. die Liste aller Projekte oder die Detailansicht eines Studiengangs) des Frontends wurden Material Cards verwendet. Diese boten sich aufgrund derer Zusatzelemente (Title, Subtitle, Content etc.) idealerweise an.

* **[Material Form Field](https://material.angular.io/components/form-field/overview) mittels [Reactive Forms](https://angular.io/guide/reactive-formas):**
Die Dateneingabe bei der Projekterstellung geschieht mittels eines Material Form Fields. Dabei wird der Reactive Form Ansatz von Angular verwendet. Anhand des Ansatzes führen wir die Validierung der Nutzereingaben durch und greifen auf die eingegebenen Daten zu, um daraus ein Projekt zu erstellen. Die Validierung geschieht dabei dynamisch. Das heißt, dass die Form-Felder auf Echtzeit überprüft werden, bevor ein Projekt erstellt werden kann.

* **[Material Dialog](https://material.angular.io/components/dialog/overview):**
Um die Seite bei der Projekterstellung nicht zu wechseln, wird ein Material Dialog für die Darstellung der Projekterstellungs-Komponente (project-dialog) verwendet. Diesem können Argumente, wie Höhe und Breite des Fensters, übergeben werden. In unserem Fall haben wir die Autofokussierung ausgestellt, damit der Abbrechen-Button nicht bei der Öffnung des Fensters automatisch fokussiert wird.

* **[Material Sidenav](https://material.angular.io/components/sidenav/overview):**
Der Sidebar aus dem Frontend basiert auf die Material Sidenav Komponente.

Weiterhin ist anzumerken, dass einige Material Design Komponenten, wie beispielsweise [Material Buttons](https://material.angular.io/components/button/overview) und Material Cards mittels CSS aufgrund des Aussehens designtechnisch angepasst worden sind.

### Responsive Design
Bei der Entwicklung des Frontends wurde auf ein [Responsive Design](https://wiki.selfhtml.org/wiki/HTML/Tutorials/responsive_Webdesign) geachtet. Dabei werden innerhalb einiger Komponenten, wie beispielsweise project-list (Liste aller Projekte) und project-dialog (Projekterstellung) sogenannte [Media Queries](https://wiki.selfhtml.org/wiki/CSS/Media_Queries) in den CSS-Dateien der Komponenten verwendet. Mithilfe Media Queries gestalten wir einige UI-Elemente (bspw. Fontgröße, Material Cards und -Buttons) auf Basis der Fenstergröße (Höhe und Breite) des Endgeräts um, damit diese auch bei unterschiedlichen Fenstergrößen optisch richtig angezeigt werden. Bei der Entwicklung des Responsive Designs wurde darauf geachtet, dass es insbesondere bei den beiden Webbrowsern [Firefox](https://www.mozilla.org/de/firefox/new/) und [Chrome](https://www.google.com/intl/de_ALL/chrome/) zu keinen Schwierigkeiten und Unterscheidungen kommt. Momentan bleibt das Frontend responsive bis zu einer minimalen Fensterbreite von 300px. Für eine verbesserte optische Darstellung ändert sich ebenfalls das Logo zum Icon bei einer kleinen Fenstergröße.

## Ergebnis
In diesem Abschnitt wird das Frontend anhand von Bildern vorgestellt. Dabei werden die Funktionalitäten je Komponentenbereich beschrieben.

### Startseite
Die Startseite unseres Frontends zeigt momentan nur eine statische Projektbeschreibung an.

**Startseite:**
![startseite](https://i.imgur.com/xNPvvRN.png)

Da der Header auf jeder Komponente bzw. Seite im Frontend zusehen ist, kann der Sidebar mittels des Navigationsicons im Header geöffnet werden.

**Sidebar:**
![sidebar](https://i.imgur.com/kxnPhgL.png)

### Projekte
Auf der Projektseite werden alle Projekte vom Backend angezeigt. Jedes Projekt erhält dabei eine eigene Material Card. Alle Informationen (Bezeichnung, Status) außer die Projektbeschreibung werden in dem entsprechenden Material Card angezeigt. Über den Detail-Button wird auf die Projektdetailansicht navigiert. Zusästzlich können Projekte mit Hilfe des Add-Buttons hinzugefügt werden. Alle Projekte lassen sich durch deren Status und Bezeichnung kombiniert dynamisch filtern.

**Liste aller Projekte:**
![projektliste](https://i.imgur.com/p1ShMWd.png)

Auf der Detailansicht eines Projekts werden alle Informationen aus dem Backend bezüglich eines ausgewählten Projekts angezeigt.

**Detailansicht eines Projekts:**
![projektdetails](https://i.imgur.com/PKv4Fcd.png)

Bei der Erstellung eines Projekts werden alle benötigten Informationen für ein Projekt vom Nutzer abgefragt, damit diese im Backend angelegt werden können. Nach der Erstellung erhält der Nutzer eine Bestätigung und die Projektliste wird neu geladen. Zusätzlich ist anzumerken, dass die Nutzereingaben bei der Projekterstellung dynamisch validiert werden.

**Projekterstellung:**
![projekterstellung](https://i.imgur.com/kFb18gc.png)

### Module und Studiengänge
Auf der Studiengangsliste werden alle Studiengänge vom Backend angezeigt. Jeder Studiengang erhält dabei eine eigene Material Card. Alle Informationen (Bezeichnung, Akademischer Grad) außer der zugehörigen Modulliste werden in dem entsprechenden Material Card angezeigt. Über den Module-Button wird auf die Studiengang-Detailansicht navigiert. Alle Studiengänge lassen sich durch deren akademischen Grad und Bezeichnung kombiniert dynamisch filtern.

**Liste aller Studiengänge:**
![studiengaenge](https://i.imgur.com/UtO3VmB.png)

Auf der Detailansicht eines Studiengangs werden alle Informationen aus dem Backend bezüglich eines ausgewählten Studiengangs angezeigt.

**Detailansicht eines Studiengangs:**
![studiengangdetails](https://i.imgur.com/9vyHwMu.png)

## Ausblick
Das Frontend zeigt im jetzigen Zustand alle nötigen Informationen und Inhalte aus dem Backend an. Zusätzlich können Informationen im Backend gespeichert werden, wie beispielsweise durch die Erstellung eines Projekts im Frontend. Für die Zukunft kann zunächst der Footer implementiert werden, da die Komponente dafür momentan leer ist. Falls die beiden Attribute studyDirection und parentStudyCourse (Studiengang-Ressource/Entität) im Backend vollständig funktionieren, könnten die Informationen sinngemäß im Frontend angezeigt oder bei der Projekterstellung abgefragt werden. Grundsätzlich müssen die Projekte vollständig noch mit den Studiengängen im Frontend als auch im Backend in Verbindung gebracht werden. Vorteilhaft wäre es auch eine eigene Modul-Komponente zu Erstellen mit einer Modulliste und Moduldetailansicht. Damit könnten dann die einzelnen Module eines Studiengangs auf deren Moduldetailansicht verlinkt werden. Schlussendlich sollte das Frontend bei jeder zukünftigen Backendveränderung sinnvoll mit angepasst werden.

### Offene Probleme
Bei der Frontendentwicklung gab es einige Probleme, die noch offen bzw. noch nicht behoben worden sind. Zu diesen Problemen zählen:

* Bei der jetzigen ausgewählten Angular und Angular 4 HAL Kombination tretten keine Schwierigkeiten auf. Es sollte jedoch überprüft werden, ob die neuste Angular 4 HAL Version mit der neusten Angular Version funktioniert, da es bei den Versionen 7.7.0 (Angular 4 HAL) und 7.2.0+ (Angular) zu einer Exception kam (Types have separate declarations of a private property 'handler').
* Momentan wird die Sidebar-Komponente (Header), statt der App-Komponenten von Angular, als die Hauptkomponente verwendet. Die App-Komponente verweist lediglich auf den Header. In der Header-Komponente werden die Inhalte aller anderen Komponenten geladen. Das Ganze liegt an der Implementierungsart des Sidebars. Ziel war es den Sidebar bei der Öffnung über alle anderen Komponenten zu Ordnen. Das heißt, dass bei der Öffnung des Sidebars, nur der Sidebar interagierbar sein sollte. Das Problem lag darin, dass auch bei der Schließung des Sidebars, die Inhalte anderer Komponenten nicht interagierbar waren, weil die Header-Komponente im Frontend darüber lag. Wir haben das Ganze behoben, in dem wir, wie bereits oben erwähnt, die Header-Komponente als Hauptkomponente verwendet haben und alle anderen Komponenten als Kinder zugeordnet haben. Sinnvoll wäre es, eine elegantere Implementierungsart zu finden.
* Nach der Erstellung eines Projekts im Frontend wird die komplette Projektlistenseite neugeladen, damit das erstellte Projekt in der Projektliste auch angezeigt wird. Eleganter wäre es, die Projektlliste dynamisch zu aktualisieren.
* Die [getRelationArray()](https://github.com/Archi-Lab/ptb-documentation/wiki/Implementierung#ressourcen) fügt einen Slash bei der zusätzlichen Eingabe von HAL-Optionen (bspw. ASC Sortierung nach Bezeichnung) in der URI hinzu. Dadurch entsteht in der URI ein Doppeltslash, der die gesamte URI verfälscht. Es sollte überprüft werden, ob die neuste Angular 4 HAL Version den Fehler behoben hat.