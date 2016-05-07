# Eclipse Setup
Die Eclipse IDE könnt ihr von hier herunterladen: https://www.eclipse.org/downloads/

Wählt dort bitte die EE Version aus:
![](https://cloud.githubusercontent.com/assets/15142122/15094267/c9fd2a28-149e-11e6-8713-05119983d2c7.PNG)
Hier haben wir alle nötigen Funktionen für die Webentwicklung (Java, JavaScript, HTML, CSS, Git etc.)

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

# Fehler und Probleme mit dem Git Repo