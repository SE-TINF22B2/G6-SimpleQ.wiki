Auf dieser Seite soll unsere Technologiewahl für die Implementierung begründet werden.

## Frontend
Zur Auswahl standen folgende Technologien:

- React
- VueJS
- Angular
- Plain HTML

**Begründung:**<br>
_VueJS_ und _Angular_ wurden bereits noch nicht verwendet.
Aufgrund fehlender Kenntnis mit dieser Technologie würde eine Einarbeitung in einem nicht angemessenen Verhältnis stehen.

Im Bereich von _Plain HTML_ in Kombination mit CSS und JavaScript sind kompetenzen vorhanden, allerdings würde eine Entwicklung großen Entwicklungsaufwand verursacht werden.
Mithilfe von Bibliotheken und Frameworks kann der Aufwand deutlich reduziert werden.

Für _React_ sind bereits Kompetenzen vorhanden, die eine Entwicklung beschleunigen würden.
Durch die Nutzung der Komponentenstruktur _Atomic Design_ kann eine saubere Strukturierung und schnelle Entwicklung ermöglicht werden.

**Entscheidung:**<br>
React

## Backend
Zur näheren Auswahl standen folgende Technologien:

- Spring Boot
- NodeJS plain
- Deno

Andere Technologieframeworks wie Go, Ruby, PHP, Rust und Flask werden aufgrund fehlender Kenntnis der Technologie nicht weiter betrachtet.
Eine Einarbeitung in diese Technologien steht nicht in einem sinnvollen Verhältnis zur Entwicklungsarbeit mit anderen Technologien.

**Begründung:**<br>
Spring Boot: 
- Kaum Erfahrung 
- Ist für große Anwendungen geeignet
- zuverlässig und skaliert gut

NodeJS: 
-  Wir sind Experten für NodeJs und haben jahrelange Erfahrung in der Entwicklung von Webservern mit der Verbindung von express.
- Das Framework ist leichter und macht die Programme schneller in der Verarbeitung.
- Durch Verwendung von TypeScript kann ein Typsystem nachgerüstet werden
- viele verschiedene Verbindungen können gleichzeitig behandelt werden, da es nicht-blockierend durch single-threaded und eventbasiert ist

Deno:
- Verhält sich wie NodeJS
- Weniger Kentnisse in der Gruppe
- Kleinere Community, wodurch evtl. Fragen nicht gelöst werden können.

**Entscheidung:**<br>
 _NodeJS_ mit _TypeScript_, da bereits Erfahrung in dem Bereich vorhanden ist und ein Typsystem für ein besseren.

<!--
 ## Identity Provider (IDP) 
Zur näheren Auswahl stand:
- Ory
- eigene Implementierung

**Begründung**<br>
_Ory_ ist open source und eine fertige Lösung für einen IDP.
Der IDP wurde bereits erfolgreich eingesetzt, wodurch bereits die Kompetenz voranden ist.

Durch die  Auslagerung der Logik wird Entwicklungsaufwand eingespart. 
Eine eigene Entwicklung birgt das Risiko für fehlerhafte Implementierungen.

**Entscheidung**<br>
Ory
-->

## Datenbank
Zur Auswahl standen:
- MongoDB
- SQLITE
- ACCESS
- MySQL
- Oracle
- PostgreSQL,
- Microsoft SQL Server, 
- MariaDB, 
- IBM Db2

**Begründung**<br>
_SAP HANA_,  _Oracle_, _Microsoft SQL Server_ und _IBM DB2_ wurden noch nicht verwendet und sind aufgrund der Lizenzen und der Kosten nicht für das Projekt geeignet.

_MongoDB_ ist eine NO-SQL Datenbank.
Aufgrund fehleder Relationen ist ein anderes Datenbankschema zu verwenden.
Eine SQL-Datenbank ist teilweise besser geeignet.

_SQLITE_ ist kein Datenbankserver. Sie ist geeignet wenn wenige Abfragen gestellt werden oder kein zentraler Server verwendet werden soll.
Diese Anforderungen werden von unserer Anwendung nicht gestellt.

_MySQL_, _PostgreSQL_, _MariaDB_ wurden von der Gruppe noch nicht vewerwendet.

_MySQL_:
- von Oracle
- OpenSource
- relational Database
- besitzt zusätzlich eine Enterprise Edition
- schnelle Leseoperationen

_MariaDB_
- wie MySQL
- wird von freiwilligen weiterentwickelt
- einfach zu bedienen
- manchmal etwas schneller als MySQL
- skaliert besser als MySQL

_PostgreSQL_
- object-relationale Datenbank
- wird von freiwilligen weiterentwickelt
- schwerer aufzusetzen
- für komplexe und schreibintensive Abfragen besser geeignet

**Entscheidung**<br>
MariaDB:
MySQL und MariaDB sind als Datenbank am Besten geeignet. In dem Vergleich stellt sich MariaDB ein wenig besser dar.

## ORM

**Begründung**<br>
Entwicklungsfreundlichkeit und Sicherheit
z.B. SQL Injection

_Prisma_ wurde bereits verwendet und kein großer Unterschied zu anderen Alternativen.

**Entscheidung**<br>
Prisma