#### Inhalte auf dieser Seite 
* [Vorhandene Artefakte](#vorhandene-artefakte)  
* [Nutzersicht](#nutzersicht)  
* [Probleme](#probleme)  

***

Hier wird die Ausgangssituation erläutert, von dem wir, das Entwicklungsteam, starteten. Es werden die _Artefakte_ erläutert, die an uns von der vorherigen Guided Project Gruppe weitergeben wurden. Zusätzlich wird diskutiert was aus _Nutzersicht_ möglich war und was für _Probleme_ wir bei der geplanten Weiterentwicklung begegneten.

# Vorhandene Artefakte <a name="vorhandene-artefakte"/>
Zu Beginn des Projekts standen folgende Artefakte für die weitere Entwicklung zur Verfügung:
* Angular Web Application
* Spring Boot Microservice für Projekte
* Spring Boot Microservice für Module
* Spring Boot Microservice für User
* Spring Boot Service Discovery (Eureka)
* Spring Boot API Gateway (Zuul)
* HoPS REST API
* Jenkins Server
* Confluence Dokumentation

***

# Nutzersicht <a name="nutzersicht"/>
Aus Nutzersicht stellte sich die Projektbörse folgendermaßen dar:
* Einstiegspunkt stellte die Übersichtsseite der Projekte dar.

![Projektübersicht](https://github.com/Archi-Lab/ptb-documentation/blob/master/ausgangspunkt/ptb-projects.png)

***

* Hier konnte man einzelne Projekte ausklappen um deren Beschreibung zu lesen.

![Projektübersicht - ausgeklappt](https://github.com/Archi-Lab/ptb-documentation/blob/master/ausgangspunkt/ptb-projects-expanded.png)

***

* Man konnte eine Detailansicht einzelner Projekte öffnen.

![Projektdetails](https://github.com/Archi-Lab/ptb-documentation/blob/master/ausgangspunkt/ptb-projects-details.png)

***

* Man konnte neue Projekte erstellen.

![Projekterstellung](https://github.com/Archi-Lab/ptb-documentation/blob/master/ausgangspunkt/ptb-projects-create.png)

***

* Es gab eine Übersichtsseite für Module.

![Modulübersicht](https://github.com/Archi-Lab/ptb-documentation/blob/master/ausgangspunkt/ptb-modules.png)

***

* Es existierte eine triviale Filtermöglichkeit der Module nach Studiengang.

![Modulfilterung](https://github.com/Archi-Lab/ptb-documentation/blob/master/ausgangspunkt/ptb-modules-filter.png)

***

* Man konnte eine Detailansicht einzelner Module öffnen.

![Moduldetails](https://github.com/Archi-Lab/ptb-documentation/blob/master/ausgangspunkt/ptb-modules-detail.png)

***

* Man konnte eine Übersicht über eine statische Menge von Nutzern einsehen.

![Nutzerübersicht](https://github.com/Archi-Lab/ptb-documentation/blob/master/ausgangspunkt/ptb-users.png)

***

* Man konnte Nutzer nach Rollen filtern.

![Nutzerfilterung](https://github.com/Archi-Lab/ptb-documentation/blob/master/ausgangspunkt/ptb-users-filter.png)

***

# Probleme <a name="probleme"/>
* Projekte können zwar angelegt werden, bestehen aber bis jetzt nur aus einem Titel, einer Beschreibung und einem Status. Sie können nicht mit Modulen oder sonstigen relevanten Informationen (Professoren, Studiengänge, etc.) aus dem HoPS verknüpft werden.
* Module werden zwar aus dem HoPS via REST geladen, jedoch spiegelt die Implementierung sehr stark das zugrunde liegende Datenbankschema des HoPS wieder. Es existieren Module, Studiengänge und eine Zwischentabelle für die m-zu-n-Beziehung inkl. beschreibendem Attribut der Beziehung)
* Nutzer inkl. Rollen werden nur in Form von Testdaten statisch angelegt und können in der Webapplikation angezeigt werden. Es wird keinerlei nützliche Funktionalität angeboten, die man von einem Nutzer-/Rollensystem erwarten würde.
* Es wurde sehr viel Infrastruktur- und Utility-Code geschrieben, der sich mithilfe von Spring Boot oder anderen Spring-Projekten deutlich weniger komplex, wartbarer und einheitlicher hätte implementieren lassen.