Hier wird die Architektur der Projekt- und Themenbörse erläutert. Wie schon unter [Randbedingungen](https://github.com/Archi-Lab/ptb-documentation/wiki/Randbedingungen#softwarearchitektur) erläutert wurde, basiert unsere Softwarearchitektur auf lose gekoppelten Komponenten, die miteinander mittels einer REST-API(erläutern!!) kommunizieren. Das ermöglicht jede Komponente unabhängig von der anderen zu skalieren, was im großen eine skalierbare Architektur für uns schafft. Die Benutzeroberfläche wurde jedoch als ein „Monolith“, der als UI für alle Komponenten oder Microservices im Backend dient, konzipiert (siehe EntscheidungsprotokollVERLINKEN).

Als erster Schritt, melden sich die einzelnen Microservices „Module Service“, „Project Service“ usw. an der Service Discovery „Eureka“ an. Somit wissen diese angemeldete Komponenten, wie sie andere angemeldete Komponenten erreichen können. Im zweiten Schritt fragt ein Nutzer die Benutzeroberfläche „PTB Webapp“ an, die wiederum die Anfrage an das API-Gateway „Zuul“ weiterleitet. Das API-Gateway weiß anhand von der Service Discovery im vierten Schritt, wie die einzelnen Microservices zu erreichen sind. Im fünften und letzten Schritt, gelangt die Anfrage an die betroffenen Microservices, und im Anschluss werden die Daten an den Nutzer zurückgegeben.


Als Beipiel nehmen wir die folgende User Story:

„Als Student möchte ich die geplante Projekte des Studiengangs Informatiks unter dem akademischen Grad Bachelor einsehen, um zu sehen an welchen davon ich teilnehmen kann.“

Model-View-Controller...


![Architektur der Projekt- und Themenbörse](https://github.com/Archi-Lab/ptb-documentation/blob/master/images/PTB-Architektur-Schritte.png)