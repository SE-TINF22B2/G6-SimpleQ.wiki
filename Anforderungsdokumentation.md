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

Die Frage besteht aus einem Title und einen detailierteren Beschreibung.

Jede Frage muss mit einem oder bis zu 5 Tags versehen werden. Anhand dieser kann die Frage später kategorisiert und von Usern gefunden werden. [[#23](../issues/23)]

Vor dem Veröffentlichen einer Frage wird diese auf drei Aspekte überprüft.

- Spam: Einem User sollte es nicht möglich sein zu schnell hintereinander mehrere Fragen zu stellen. [[#20](../issues/20)]
- Blacklist: Die Frage wird auf anstößige Inhalte überprüft, um ein Nutzerfreundliches Klima zu gewährleisten. Dazu werden anstößige Schlagwörter in einer Liste gespeichert. Falls eine Frage eine dieser Schlagwörter enthält, ist diese nicht zulässig. [[#26](../issues/26)]
- Wiederholungsschutz: Um wiederkehrende Fragen zu vermeiden, wird anhand von Schlagwörtern überprüft, ob eine ähnliche Frage bereits existiert. Sollte dies der Fall sein, erscheint eine Warnung, ob diese wirklich veröffentlicht werden soll. Ähnliche Fragen werden dem User vorgeschlagen. Wird die Frage trotzdem veröffentlicht, wird die Frage als redundant gekennzeichnet. [[#33](../issues/33)]

Die Erstellung von Fragen ist nicht nur Registered Usern möglich, sondern auch Guest Usern. [[#28](../issues/28)]


Das ist ein test