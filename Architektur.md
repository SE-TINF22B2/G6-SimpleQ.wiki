Die Architektur von SimpleQ ist ein umfassender Entwurf, der als Grundlage für die erfolgreiche Entwicklung und der Orientierung der Entwicklung, dient. 
Die Architektur bietet einen strukturierten Ansatz für den Systementwurf und gewährleistet Skalierbarkeit, Wartbarkeit und Flexibilität.
## Datenbankstruktur (ER-Modell)
![ERM](https://github.com/SE-TINF22B2/G6-SimpleQ/assets/95375836/2ca55e83-4572-4bf4-8b8d-b43bf9c009e0)
Der Kern der Anwendung ist der UserContent, der in Answer, Question und Discussion vererbt wird. 
Der User ist über die UserID mit Ory gekoppelt, welches sich um die Userauthentifizierung und Userverwaltung kümmert.

Die Blacklist besteht nicht in der Relation zu den anderen Tabellen, hierbei werden nicht gewünsche Wörter eingefügt und der Content auf die Wörter geprüft.

# Komponentendiagramm 
## Backend
![BackendOverview](https://github.com/SE-TINF22B2/G6-SimpleQ/assets/95375836/b2bd6eb9-4a60-4f79-bfba-80d125d1744c)
Die Datenbank wird über ein objektrelationales Mapping durch Prisma angesprochen.
Zugriffe auf die Datenbank sind in den Services in dem Ordner /database implementiert
Die externe API (WolframAlpha und GPT) wird über die Komponenten in ExternalAPI angesprochen.
Anfragen aus dem Frontend werden über die Sicherungsschicht abgefangen und an die jeweiligen Services weitergegeben.
## Frontend
![FrontendOverview](https://github.com/SE-TINF22B2/G6-SimpleQ/assets/95375836/cd49d371-db9b-4686-b8dc-6ddd7e67d4b8)


