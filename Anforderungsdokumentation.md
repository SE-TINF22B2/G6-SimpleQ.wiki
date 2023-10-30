# Anforderungsdokumentation

## Funktionale Anforderungen
In diesem Abschnitt werden die fundamentalen Funktionen erläutert, die von der Anwendung SimpleQ bereitgestellt werden sollen. Zur Erfüllung der Benutzerbedürfnisse werden anschließend die spezifischen Anforderungen erklärt.

### Anmeldung
Für eine einfache Anmeldung wird auf ein konventionelles Passwortsystem verzichtet. Stattdessen werden folgende Methoden zum login angeboten. Es kann eingerichtet werden, dass mehrere Methoden für ein Konto genutzt werden kann.

#### [#16 MFA-Login](../issues/16)
Die primäre Anmeldemöglichkeit erfolgt über ein Multifaktor-Authentifizierung. Dabei kümmert sich der Rechner um die Authentifizierung. Es werden folgende Möglichkeiten unterstützt:

 - FaceID
 - Fingerabdruck
 - PIN
 - Sicherheitsschlüssel


#### Google-Login [[#10](../issues/10)]
Falls eine Anmeldung über MFA nicht möglich ist, kann ein bereits vorhandener Google Account für die Anmeldung genutzt werden.

#### Apple-Login [[#11](../issues/11)]
Als weitere Anmeldemöglichkeit wird die Anmeldung mit einer Apple-ID angeboten.

#### Github-Login [[#17](../issues/17)]
Für Github-User wird die Anmeldeoption über den Github-Account angeboten.


### Frage Erstellung
Für die Erstellung einer Frage werden folgende Funktionen benötigt.

#### Fragen mit Tags versehen [[#23](../issues/17)]
Jede Frage muss mit einem oder bis zu 5 Tags versehen werden. Anhand dieser kann die Frage später von Nutzern gefunden werden.