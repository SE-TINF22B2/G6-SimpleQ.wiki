# Anforderungsdokumentation

## Funktionale Anforderungen
In diesem Abschnitt werden die fundamentalen Funktionen erläutert, die von der Anwendung SimpleQ bereitgestellt werden sollen. Zur Erfüllung der Benutzerbedürfnisse werden anschließend die spezifischen Anforderungen erklärt.

<hr/>

### Anmeldung
Für eine einfache Anmeldung wird auf ein konventionelles Passwortsystem verzichtet. Stattdessen werden folgende Methoden zum Login angeboten. Es kann eingerichtet werden, dass mehrere Methoden für ein Konto genutzt werden kann.

Die primäre Anmeldemöglichkeit erfolgt über ein Multifaktor-Authentifizierung [[#16](../issues/16)]. Dabei kümmert sich der Computer um die Authentifizierung. Es werden folgende Möglichkeiten unterstützt:

 - FaceID
 - Fingerabdruck
 - PIN
 - Sicherheitsschlüssel

Falls eine Anmeldung über MFA nicht möglich ist, kann ein bereits vorhandener Google Account für die Anmeldung genutzt werden [[#10](../issues/10)].

Als weitere Anmeldemöglichkeit wird die Anmeldung mit einer Apple-ID angeboten [[#11](../issues/11)].

Für Github-User wird die Anmeldeoption über den Github-Account angeboten [[#17](../issues/17)].

<hr/>

### Frageerstellung
Jeder User kann eine Frage Erstellen. Diese kann von externen Schnittstellen, sowie von Registered und Pro Usern beantwortet werden.

Die Frage besteht aus einem Title und einer detaillierten Beschreibung.

Jede Frage muss mit einem oder bis zu 5 Tags versehen werden. Anhand dieser kann die Frage später kategorisiert und von Usern gefunden werden. [[#23](../issues/23)]

Vor dem Veröffentlichen einer Frage wird diese auf drei Aspekte überprüft.

- Spam: Einem User sollte es nicht möglich sein zu schnell hintereinander mehrere Fragen zu stellen. [[#20](../issues/20)]
- Blacklist: Die Frage wird auf anstößige Inhalte überprüft, um ein Nutzerfreundliches Klima zu gewährleisten. Dazu werden anstößige Schlagwörter in einer Liste gespeichert. Falls eine Frage eine dieser Schlagwörter enthält, ist diese nicht zulässig. [[#26](../issues/26)]
- Wiederholungsschutz: Um wiederkehrende Fragen zu vermeiden, wird anhand von Schlagwörtern überprüft, ob eine ähnliche Frage bereits existiert. Sollte dies der Fall sein, erscheint eine Warnung, ob diese wirklich veröffentlicht werden soll. Ähnliche Fragen werden dem User vorgeschlagen. Wird die Frage trotzdem veröffentlicht, wird die Frage als redundant gekennzeichnet. [[#33](../issues/33)]

Die Erstellung von Fragen ist nicht nur Registered Usern möglich, sondern auch Guest Usern. [[#28](../issues/28)]

<hr/>

### Frage suchen

Jedem User sollte es möglich sein nach Fragen zu suchen. Hierfür gibt es die Filtermöglichkeiten nach Schlagworten oder nach Tags zu filtern, welche bei der Fragestellung als Kategorie hinzugefügt wurde.[[#18](../issues/18)]

<hr/>

### Favorisierung von Fragen

Falls ein User bestimmte Fragen sich merken möchte, kann die Frage Favorisiert werden. So ist sie jederzeit einer Liste abgespeichert. Für dieses Feature ist eine Registrierung nötig. [[#31](../issues/31)]
Jedoch ist die Anzahl der favorisierten Fragen bei einem Registered User begrenzt, während ein Pro User beliebig viele Fragen speichern kann. [[#NIL](../issues/NIL)]

<hr/>

### Antworten
Die erstellte Frage eines Users soll entweder von anderen Nutzern oder auch von einer externen Schnittstellen beantwortet werden. Je nach Accounttype (Guest User, Registered User, Pro User) unterscheiden sich die Antwortmöglichkeiten.

Generell können Fragen nur von Registered oder Pro Usern beantwortet werden. [[#19](../issues/19)] Hierbei handelt es sich zu einem um eine Sicherheitsmaßnahme, um Spam-Posts oder irrelevanten Content auf der Plattform zu reduzieren. Zum anderen sollen User dazu angeregt werden sich zu registrieren.

Für den Registered und Pro User wird die Möglichkeit geboten Antworten von externen Schnittstellen zu erhalten. Folgende externe Schnittstellen sind geplant:

- Die openAI Schnittstelle ermöglicht innerhalb weniger Sekunden eine direkte Antwort auf die Frage zu bekommen. Diese automatisch generierte Antwort soll besonders hervorgehoben werden. Die Wahl des AI Models ist jedoch nicht festgelegt, da bei der Wahl eines Modells der Preis, als auch die Qualität der generierten Antwort eine Rolle spielt. Somit ist diesbezüglich eine gewisse Flexibilität bei der Implementierung entscheidend. [[#13](../issues/13)]

- Für Pro User soll es möglich sein auch eine externe Schnittstelle für mathematische Frage nutzen zu können. Hierfür wird die Wolfram Alpha Schnittstelle verwendet. Da Wolphram Alpha ein weltweit anerkannter Online-Service ist, welcher komplexe algorithmische Berechnungen lösen kann, empfiehlt sich die Nutzung. [[#9](../issues/9)]

<hr/>

### SimpleQ-Rollen

Jede Antwort die auf eine Frage gegeben wurde, kann von jedem Nutzer mit einem Account bewertet werden. Hier werden die Bewertungsmöglichkeiten "Daumen hoch" und "Daumen runter" bereitgestellt, um der Antwort zuzustimmen oder zu widersprechen. [[#NIL](../issues/NIL)] Somit kann ein User mit einem Account Punkte bekommen oder Punkte von seinem Punktestand verlieren. Je nach Punktestand wird der User einem anderen Level zugeordnet. Dieses Level bildet für andere User den Erfahrungsstand wieder und eventuell auch über die Vertrauenswürdigkeit des Antwortenschreibers.

Folgende Level sind zu erreichen: [[#15](../issues/15)]

- Regelmäßige Aktivität
- Aktive Teilnehmer
- Status Level


### SimpleQuests

Notiz: Wir müssen klären, wie die Quests aufgebaut sind, wie viele Punkte man 

### Profil des Nutzers

Notiz: Hier soll genauer erklärt werden, was der Punktestand soll. Und ob der für andere Sichtbar ist. Eventuell kann man noch in einem Diagramm anzeigen wie aktiv man ist. Können wir noch besprechen, was da alles rein soll.


<hr/>
<hr/>

## Nicht Funktionale Anforderungen

### Allgemeine Anforderungen

Kurze Notiz(evtl. für Tom und Joshua):
- englisch/deutsch
- starken Fokus auf Sicherheit (Missbrauch der openAI API)
- Angenehmes Nutzungsgefühl (inkl. keine anstößigen Inhalten => Jugendschutz)
- 