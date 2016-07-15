# Eclipse Setup
Die Eclipse IDE könnt ihr von hier herunterladen: https://www.eclipse.org/downloads/

Wählt dort bitte die EE Version aus:
![](https://cloud.githubusercontent.com/assets/15142122/15094267/c9fd2a28-149e-11e6-8713-05119983d2c7.PNG)

Hier haben wir alle nötigen Funktionen für die Webentwicklung (Java, JavaScript, HTML, CSS, Git etc.)

## Tomcat
Damit ihr das Web-Projekt in Eclipse auch lokal auf eurem Rechner ausführen und testen könnt, benötigt ihr noch eine lokale Serverinstanz. In Azure ist für unsere Web App ein Tomcat 8 hinterlegt, daher würde ich auch diesen für das lokale Testen empfehlen. Den Download gibt es hier: https://tomcat.apache.org/download-80.cgi

Nach der Installation müsst ihr Eclipse noch von der Existenz eures lokalen berichten ;)

Ihr könnt unter _Window_ -> _Preferences_ eine neue _Server Runtime Environment_ anlegen:

![](https://cloud.githubusercontent.com/assets/15142122/15269735/106bface-1a09-11e6-8bc7-c61eb96ef8dc.PNG)

Anschließend _Apache Tomcat v8.0_ auswählen und auf _Next_:

![](https://cloud.githubusercontent.com/assets/15142122/15269731/0bc031c0-1a09-11e6-8d9b-ec00a5408cef.PNG)

Hier braucht ihr nur noch den Pfad angeben, in den euer Tomcat installiert wurde und anschließend _Finish_ klicken:

![](https://cloud.githubusercontent.com/assets/15142122/15269732/0bda8778-1a09-11e6-8809-369aa990e875.PNG)

Nach der erfolgreichen Konfiguration könnt ihr das Projekt nun direkt lokal starten:

![](https://cloud.githubusercontent.com/assets/15142122/15269739/465fabda-1a09-11e6-91a6-c1ffe57d42b0.png)

### Browser Refresh

In Web-Projekten in Eclipse werden Resourcen-Dateien wie *.js, *.css etc. nicht automatisch nach Änderungen in eurem integrierten Browser nachgeladen. Falls das auftreten sollte, könnt ihr die Änderungen in der Browser-Instanz aktualisieren (Clean des Projekts oder Tomcat bringt hier nichts, da der Browser in Eclipse diese Dateien cached):

![](https://cloud.githubusercontent.com/assets/15142122/15277176/9250393a-1afc-11e6-8ff8-8cb178c29be7.PNG)


### HTTPS Configuration

Da unsere Webseite mit Nutzerinformationen, insbesondere auch Passwörtern, umgehen muss, haben wir uns entschieden, die Website via HTTPS (SSL/TLS) anzufragen. Dazu sind in unserer Toolchain (der Tomcat Server) weitere Anpassungen notwendig.

#### 1. Zertifikat generieren

Zunnächst benötigen ein Zertifikat und einen entsprechenden Schlüssel. Das JDK (oder auch die JRE) liefern ein Tool zur Generierung eines lokalen, privaten Schlüssels mit. Das _keytool.exe_ ist im Binary-Ordner im Installationspfad des JDK/JRE zu finden. Diese exe führt ihr am besten über eine Konsole mit Admistrator-Rechten mithilfe folgenden Befehls aus:

![](https://cloud.githubusercontent.com/assets/15142122/16874881/4ba1bc46-4a9c-11e6-8f15-7ea4599b103c.PNG)

Mit dem Pfad am Ende des Befehls gebt ihr an, wo die Key-Datei abgespeichert werden soll. Im obigen Beispiel wird eine Datei _Web20AppKey_ in meinen Nutzerordner abgelegt. 

![](https://cloud.githubusercontent.com/assets/15142122/16874882/4ba34016-4a9c-11e6-8b82-952807e95bab.PNG)

Nach Eingabe des Befehls müssen noch ein Passwort für den Schlüssel und einige Informationen angegeben werden. Da es sich hierbei um einen Test-Zertifikat für den Entwicklungszeitraum und Ausführen des Projekts auf dem lokalen Rechner handelt, müssen hier keine validen Eingaben gemacht werden ;) Am Ende wird nochmal ein Passwort gefordert. Hier könnt ihr einfach Enter drücken, um das selbe wie oben zu verwenden.

#### 2. Server konfigurieren

Jetzt muss nur noch der Server so konfiguriert werden, dass er HTTPS Anfragen entgegen nimmt und welches Zertifikat für den Aufbau der sicheren Verbindung verwendet werden soll. 

Dazu müsst ihr (z.B. über Eclipse im Projekt-Tree) eure _server.xml_ anpassen. Die Zeilen 77-79 müssen einkommentiert werden, indem ihr die Kommentar-Tags in den Zeilen 76 und 80 entfernt. Anschließend müssen noch der generierte Schlüssel und das dazugerhörige Passwort angegeben werden, welche für die HTTPS Verbindung verwendet werden sollen (hier in blau markiert).

![](https://cloud.githubusercontent.com/assets/15142122/16875254/c981b2e0-4a9e-11e6-80ce-8cd81d15be0b.PNG)

# Git Repository Setup in Eclipse
In Eclipse könnte ihr das Repository über Import einbinden:
![](https://cloud.githubusercontent.com/assets/15142122/15094273/ca11c42e-149e-11e6-9cbc-60a1bc5decda.png)

Dort könnt ihr '_Projects from Git_' importieren:
![](https://cloud.githubusercontent.com/assets/15142122/15094268/ca04eaa6-149e-11e6-95c9-33d3a66f373d.PNG)

Dann für das initiale klonen des Remote Respository '_Clone URI_' auswählen:
![](https://cloud.githubusercontent.com/assets/15142122/15094262/c9ec888a-149e-11e6-8671-e423a3df3142.PNG)

Abschließend müsst ihr noch folgende URL etc. angeben. Bei der Authentication solltet ihr natürlich eure eigenen Account-Informationen von GitHub eintragen:
![](https://cloud.githubusercontent.com/assets/15142122/15094272/ca0e704e-149e-11e6-91d8-00cf875856bb.PNG)

Dann nur noch '_Import existing Eclipse projects_' auswählen (hier steht jetzt ein Test Repo von mir drin, nicht irritieren lassen):
![](https://cloud.githubusercontent.com/assets/15142122/15094265/c9f42450-149e-11e6-8cf7-c2c5ecf60080.png)

Jetzt könnt ihr mit den weiteren Standardeinstellungen bis zum '_Finish_' durchklicken.

Sicherheitshalber macht ihr jetzt mal bitte ein '_Pull_':
![](https://cloud.githubusercontent.com/assets/15142122/15094269/ca0612a0-149e-11e6-9a61-33d8a69dfb34.png)

Ihr solltet nun mindestens den master-Branch in Eclipse sehen (je nach den weiteren Einstellungen beim importieren).

## Hinzufügen weiterer Branches
Da wir ja alle die Finger vom master-Branch lassen ;-) und Branches für die einzelnen Featurekomponenten erstellt haben, müsst ihr euch noch die Branches klonen, die eure Aufgaben betreffen. Dazu müsst ihr irritierenderweise zunächst auf '_New branch_' (Bei mir sind hier jetzt schon alle Branches aufgelistet):
![](https://cloud.githubusercontent.com/assets/15142122/15094392/b6303bb2-14a2-11e6-9b8b-90ddcc244058.png)

Geht ihr auf '_Select_', habt ihr dort die Möglichkeit einen Remote-Branch als Quelle zu wählen:
![](https://cloud.githubusercontent.com/assets/15142122/15094270/ca0b8942-149e-11e6-9198-57a9d91a34f4.PNG)

Als Name solltet ihr möglichst den Namen des Remote-Branches wählen:
![](https://cloud.githubusercontent.com/assets/15142122/15094264/c9f22cae-149e-11e6-8437-8556b4015f10.PNG)

Jetzt könnt ihr bei '_Team->Switch To...->_' (s.o.) in der Liste zwischen euren verfügbaren Branches wechseln.

Sicherheitshalber solltet ihr nach dem hinzufügen eines neues Branches nochmal ein '_Pull_' machen.

# Arbeiten mit Git in Eclipse
## Pull
Bevor ihr eure Arbeit an dem Branch beginnt/fortsetzt macht ihr bitte immer zuerst mal ein '_Pull_':
Dadurch wird der aktuelle Stand aus dem Remote-Branch auf euren lokalen Branch gezogen.
![](https://cloud.githubusercontent.com/assets/15142122/15094269/ca0612a0-149e-11e6-9a61-33d8a69dfb34.png)

## Commit
Ein Commit ist die kommentierte Änderung in eurem lokalen Branch (noch keine Änderung im Remote-Branch!). Nach kleineren, logischen Arbeitsschritten könnt ihr so also die Schritte aufzeichnen, jeder Commit kennt seine alte Version, die bearbeitet Version und die Differenz. (Das ist auch eine hervorragende Möglichkeit, seine Änderungen noch einmal nachzuverfolgen, wenn man etwas kaputt gespielt hat ;-))
![](https://cloud.githubusercontent.com/assets/15142122/15094263/c9ee8b26-149e-11e6-9532-ac08cb86a1a3.png)

## Push
Wenn ihr eure Arbeit beendet/unterbrecht, müsst ihr eure Änderungen/Commits auf den Remote-Branch pushen, um diesen zu aktualisieren (oder auch sicherheitshalber alle paar Minuten, falls andere Mitstreiter gleichzeitig arbeiten). Dazu müsst ihr also mindestens ein Commit gemacht haben.
![](https://cloud.githubusercontent.com/assets/15142122/15094271/ca0be1e4-149e-11e6-87d8-c6e98e3b4eb9.png)

# Fehler und Probleme mit dem Git Repo
## Not Authorized
Falls ihr mal einen Fehler bei der Konfiguration oder Arbeit an dem Repo einen Fehler '_not authorized_' erhalten solltet, kann ich auf diesen Beitrag verweisen: http://stackoverflow.com/questions/14259265/egit-not-authorized

Dort gibt es eine Antwort, die darauf hinweist in Eclipse unter '_Window->Preferences->_' folgendes '_Delete_' durchzuführen (Bei Steffen haben wir es so auch zum laufen bekommen).
![](https://cloud.githubusercontent.com/assets/15142122/15094266/c9f4f9f2-149e-11e6-926c-f64797a4507b.PNG)

