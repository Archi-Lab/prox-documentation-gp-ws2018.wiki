Hier wird die Architektur der Projekt- und Themenbörse erläutert. Wie schon unter [Randbedingungen](https://github.com/Archi-Lab/ptb-documentation/wiki/Randbedingungen#softwarearchitektur) erläutert wurde, basiert unsere Softwarearchitektur auf lose gekoppelten Komponenten, die miteinander mittels einer REST-API(erläutern!!) kommunizieren. Das ermöglicht jede Komponente unabhängig von der anderen zu skalieren, was im großen eine skalierbare Architektur für uns schafft. Die Benutzeroberfläche wurde jedoch als ein „Monolith“, der als UI für alle Komponenten oder Microservices im Backend dient, konzipiert (siehe EntscheidungsprotokollVERLINKEN).

Als erster Schritt, melden sich die einzelnen Microservices „Module Service“, „Project Service“ usw. an der Service Discovery „Eureka“ an. Somit wissen diese angemeldete Komponenten, wie sie andere angemeldete Komponenten erreichen können. 


Als Beipiel nehmen wir die folgende User Story:

„Als Student möchte ich die Module des Studiengangs Informatiks unter dem akademischen Grad Bachelor einsehen, um das Angebot....

Model-View-Controller...


![Architektur der Projekt- und Themenbörse](https://github.com/Archi-Lab/ptb-documentation/blob/master/images/PTB-Architektur-Schritte.png)