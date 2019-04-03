Hier wird die Architektur der Projekt- und Themenbörse erläutert. Wie schon unter [Randbedingungen](https://github.com/Archi-Lab/ptb-documentation/wiki/Randbedingungen#softwarearchitektur) erläutert wurde, basiert unsere Softwarearchitektur auf lose gekoppelten Komponenten, die leichtgewichtig miteinander kommunizieren. Dieser leichtgewichtiger Austausch von Daten auf verteilten Systeme erfolgt mittels einer sogenannten [REST-API](https://www.restapitutorial.com/). Das ermöglicht jede Komponente unabhängig von der anderen zu skalieren, was im großen eine skalierbare Architektur für uns schafft. Die Benutzeroberfläche wurde jedoch als ein „Monolith“, der als UI für alle Komponenten oder Microservices im Backend dient, konzipiert (siehe [Entscheidungsprotokoll](https://github.com/Archi-Lab/ptb-documentation/wiki/Entscheidungsprotokoll#single-page-app)).

Model-View-Controller...

Als erster Schritt, melden sich die einzelnen Microservices „Module Service“, „Project Service“ usw. an der Service Discovery „Eureka“ an. Somit wissen diese angemeldete Komponenten, wie sie andere angemeldete Komponenten erreichen können. Im zweiten Schritt fragt ein Nutzer die Benutzeroberfläche „PTB Webapp“ an, die wiederum die Anfrage an das API-Gateway „Zuul“ weiterleitet. Das API-Gateway weiß anhand von der Service Discovery im vierten Schritt, wie die einzelnen Microservices zu erreichen sind. Im fünften und letzten Schritt, gelangt die Anfrage an die betroffenen Microservices, und im Anschluss werden die Daten an den Nutzer zurückgegeben. Als Beispiel nehmen wir die folgende User Story:

_„Als Student möchte ich die geplante Projekte des Studiengangs Informatik unter dem akademischen Grad Bachelor einsehen, um anhand deren Bezeichnung zu sehen, ob ich an diesem Projekt teilnehmen werde.“_

1. Wenn das System zum ersten Mal hochfährt, melden sich alle Services bei der Service Discovery an.
2. Student öffnet die Webanwendung und klickt auf „Projekte“ im Menü-Reiter.
3. Die Anfrage Projekte angezeigt zu bekommen, geht an dem API-Gateway durch.
4. Dieser API-Gateway „Zuul“ erfährt von der Service Discovery „Eureka“, wie der „Project Service“ zu erreichen ist.
5. Zuul fragt an dem Project Service die Liste aller Projekte und dieser liefert sie zurück, sodass diese in der Benutzerfläche dem Studenten angezeigt werden können.

![Architektur der Projekt- und Themenbörse](https://github.com/Archi-Lab/ptb-documentation/blob/master/images/PTB-Architektur-Schritte.png)