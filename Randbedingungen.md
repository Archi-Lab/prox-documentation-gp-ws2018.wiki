#### Inhalte auf dieser Seite 
* [Softwarearchitektur](#softwarearchitektur)  
* [Teamprozess](#teamprozess)  
* [Arbeitstage](#arbeitstage)  
* [Erzeugung von Backend-Applikationen](#erzeugung-von-backend-applikationen)  
* [Entwicklung der Weboberfläche](#entwicklung-der-weboberflaeche)  

***

Zu Beginn unseres Projekts wurden Randbedingungen aufgestellt, bei denen Auftraggeber, Product Owner, Entwicklungsteam und Scrum Master (siehe [Scrum-Rollen](https://github.com/Archi-Lab/prox-documentation-gp-ws2018/wiki/Teamprozess)) involviert waren. Drei wichtige Vorgaben wurden hier deutlich: _Softwarearchitektur_, _Teamprozess_ und _Arbeitstage_.

# Softwarearchitektur <a name="softwarearchitektur"/>
Vorgabe: **Microservice-Architekturstil**

In einem Hochschulkontext ist es wichtig, Softwaresysteme so zu entwickeln, dass diese nach Semesterende von neuen Studierenden weiterentwickelt werden können. Zusätzlich ist es wünschenswert, wenn diese aus lose gekoppelten Diensten oder [Microservices](https://martinfowler.com/articles/microservices.html) bestehen. Dies hat den Vorteil aus kleineren Komponenten zu bestehen, bei dem Studierende den richtigen Maß an Verantwortung und Arbeitsaufwand aufbringen können ohne einen Kompromiss bei der Softwarequalität eingehen zu müssen, wenn dieses System zu Ende des Semesters abgegeben wird. Im kleineren Kontext, sind es die Einzelkomponenten, die es erlauben Studierende sinnvolle Schlüsse und Entscheidungen zu treffen. Wenn diese kleinen Einzelteile oder Microservices zusammengeführt werden, bilden sie ein kohärentes System.

# Teamprozess <a name="teamprozess"/>
Vorgabe: **Scrum**

Bei der Durchführung eines Projekts, hilft es enorm sich auf einem Arbeits- oder Teamprozess zu einigen, um die Produktivität des Teams und die Qualität des Softwareprodukts zu steigern. Zusätzlich müssen Arbeitspakete genau geplant und organisiert werden. In einem [agilen](https://agilemanifesto.org/) Softwareprojekt, können mehrere Vorgehensmodelle wie z. B. „[Scrum](https://www.scrumguides.org/)“ oder „Kanban“ angewendet werden. Im Falle von Scrum, kann wertvolles Feedback von allen involvierten Stakeholdern in kürzere Feedback-Zyklen gesammelt werden. Unter anderem verhinderte es damit Blindleistungen und das Entwicklungsteam kann iterativ nach jedem Zyklus mit ändernden Anforderungen sich ggf. neu ausrichten. Auf [folgender Seite](https://github.com/Archi-Lab/prox-documentation-gp-ws2018/wiki/Teamprozess), gehen wir näher darauf ein wie wir Scrum in unserem Projekt handhabten.

# Arbeitstage <a name="arbeitstage"/>
Vorgabe: **Zwei feste Arbeitstermine in der Woche, an den alle Teammitglieder präsent sein müssen**

In einem Projekt komplexer Aufgaben ist es besonders wichtig dabei Information zwischen den Teammitgliedern so effektiv wie möglich kommunizieren zu können. Nach der [Medienreichhaltigskeitstheorie](https://en.wikipedia.org/wiki/Media_richness_theory) (engl. _Media richness theory_), ist Face-to-face-Kommunikation am effektivsten, um solch ein Kommunikationsvorhaben zu optimieren. Deswegen wurde sinnvollerweise vor Start dieses Projekts festgelegt wie viele und welche Tage in der Woche das Entwicklungsteam sich treffen würde, um die bevorstehende Arbeit zu leisten. Alle involvierten Parteien einigten sich auf zwei Arbeitstage in der Woche. Die folgende Tabelle zeigt unseren genauen Arbeitstagen:

![Zeitplan](https://github.com/Archi-Lab/prox-documentation-gp-ws2018/blob/master/images/Zeitplan.png)

# Erzeugung von Backend-Applikationen <a name="erzeugung-von-backend-applikationen"/>
Vorgabe: **Spring Boot**

Entwickler sollten im Idealfall so schnell wie möglich damit anfangen Anwendungen zu entwickeln, statt sich mit der Komplexität von Konfigurationsdateien auseinanderzusetzen. Nach dem Softwaredesign-Paradigma „[Konvention vor Konfiguration](https://de.wikipedia.org/wiki/Konvention_vor_Konfiguration)“ wird dieser Aufwand an Konfiguration reduziert, um Applikationen wartbar zu gestalten. Die Entwickler müssten dann nur die Konventionen hinter einen Framework verstehen, um sofort mit dem Entwickeln von Softwarelösungen für Domänenprobleme loszulegen. [Spring Boot](https://spring.io/projects/spring-boot) bietet solch eine eigensinnige Ansicht, um hauptsächlich Java-Applikationen zu erzeugen. Dieser Framework gehört zum darunterliegenden [Spring Framework](https://spring.io/), dass als [„heißester“ Framework](https://hotframeworks.com/languages/java) für die Java Programmiersprache zählt.

# Entwicklung der Weboberfläche <a name="entwicklung-der-weboberflaeche"/>
Vorgabe: **Angular**

[Angular](https://angular.io/) ist ein [TypeScript](https://www.typescriptlang.org/)-basiertes Front-End-Webapplikationsframework, die als Rahmenbedingung festgelegt und von der vorherigen Guided Project Gruppe für die Entwicklung der Projekt- und Themenbörse verwendet wurde. Im Anbetracht dessen verwendeten wir für die Neuentwicklung der Webplattform (siehe [Entscheidungsprotokoll](https://github.com/Archi-Lab/prox-documentation-gp-ws2018/wiki/Entscheidungsprotokoll#architekturentscheidungen)) weiterhin dasselbe genannte Framework. Die genaue Angular Version die wir bei der Entwicklung des Frontends verwendet haben ist 7.1.4, da es sonst bei einer neueren Version zu einer Kompatibilitätsstörung mit Angular 4 HAL kam. Das Angular Framework wurde als grundlegendes Rahmenwerk für die Entwicklung des Frontends verwendet. Das heißt, dass die Kommunikation zwischen den TypeScript- und HTML-Dateien im Frontend mittels der bereitgestellten Funktionen von Angular geregelt wird. Wie genau Angular bei der Entwicklung eingesetzt wurde, wird im Abschnitt [Struktur und Kommunikation](https://github.com/Archi-Lab/prox-documentation-gp-ws2018/wiki/Implementierung#struktur-und-kommunikation) verdeutlicht.