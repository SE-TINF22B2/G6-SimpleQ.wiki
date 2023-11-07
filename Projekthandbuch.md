# Projekthandbuch
In diesem Dokument wird beschrieben, wie in diesem Projekt die Github mechanismen eingesetzt werden.

## Umgang mit Issues
Anforderungen werden in der [Anforderungsdokumentation](https://github.com/orgs/SE-TINF22B2/projects/11/views/6) als Übersicht gruppiert.
Einzelne Arbeitsschritte werden in der [Übersicht](https://github.com/orgs/SE-TINF22B2/projects/18) angezeigt.
grob im Anforderungsdokument -> genauer im Issue mit Abnahmekriterien -> Arbeitspakete

## Statusreports
In den Discussions

### Projektteilnehmer:
|Person|Rolle|
|---|---|
|Dr. Roland Schätzle| Auftraggeber|
|Joshua Slaar|Projektmanagement, Backendentwicklung|
|Tom Schütt|Projektmanagement, Authentifizierung, Schnittstelle, (Frontend)|
|Benjamin Loidl|Frontendentwicklung, Schnittstelle|
|Manuel Brauneis|Externe APIs, Backendentwicklung|
|Leonard Michalsky|Datenbankdesign, Backendentwicklung|

Rollen der Teilnehmer werden ggf. aktualisiert.

## Aufbauvorgabe des Auftraggebers
Der Aufbau umfasst eine Weboberfläche, einen Server und eine Datenbank, sowie Zugriffe auf externe Service.
```mermaid
graph LR;
API{{"`externer Service`"}}
UI["`Weboberfläche`"]
Server[[Server]]
DB[("`Database`")]

subgraph App[Applikation]
direction TB       
    UI --- Server
    Server --- DB
end
App -.- API
```

## Sprachtemplates
Die Sätze der Anforderungen sollen nach folgendem Sprachschema genutzt werden.
```mermaid
flowchart LR
A1[Das System]
A2[Die Komponente]

B1[muss]
B2[soll]
B3[sollte in Zukunft]

C1[" "]
C2["`<*wem*> die Möglichkeit bieten`"]
C3["fähig sein"]

D1["`<*Was zu tun*>`"]
N1(" ")
N2(" ")

A1 & A2 --- N1
N1 --- B1 & B2 & B3
B1 & B2 & B3 --- N2
N2 --- C1 & C2 & C3
C1 & C2 & C3 --- D1
```

## Rechtliche Hinweise
Die Freischaltung einer Premiumfunktion ist aufgrund der rechtlichen Situation durch Nutzung  der ``Education-Lizenzen`` nicht geplant.

Sobald ein Einkommen generiert wird muss eine UmsatzsteuerID vom Finanzamt beantragt werden. Falls eine Kommerzialisierung erfolgen sollte, ist geplant ein Unternehmen zu gründen.