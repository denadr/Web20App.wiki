# Idee

* Musiksuchseite (mit Filtern), basierend auf den freien Streaming-Anbietern **Spotify** und **Soundcloud**
* Speicherung von Anbieterübergreifenden Playlisten für Nutzer
* Sharing der eigenen Playlisten auf **Facebook** und **Twitter**
* Suche via Sounderkennung (wie **Shazam**)

# 1. UI Prototyp

Der erste Prototyp stellt eine Standard-Suchseite dar, in welcher nach Musik gesucht und die Ergebnisse von Spotify und Soundcloud nebeneinander aufgelistet werden. Die Suche kann auch über die Aufnahme und anschließender Musikanalyse angestoßen werden. Über das Hamburger-Menü kann der Nutzer möglicherweise seine Playlisten einsehen und diese teilen.

![](https://cloud.githubusercontent.com/assets/15142122/15152188/a13fad8a-16d4-11e6-93d2-eeeed77592e4.PNG)

# Grobe Anwendungs-Architektur

Das Zusammenspiel der Komponenten soll folgendermaßen aufgebaut sein:

![](https://cloud.githubusercontent.com/assets/15142122/15152189/a140bf04-16d4-11e6-8433-13f4b38bcfa5.PNG)

Von der UI-Komponente werden Events (wie z.B. ein Klick auf einen Button o.Ä.) an einen Controller delegiert. Dieser Controller entscheidet, was dann geschehen soll. Dazu greift er auf die Business Logic und Datenbanken zurück. Nach der Ausführung entsprechender Logik werden UI-Elemente möglicherweise mit neuen Werten aktualisiert (z.B. nach dem Hinzufügen eines neuen Liedes zu einer Playlist durch den Nutzer).

# Feature Komponenten & Branching

Mit Hilfe der Architektur (Separation of Concerns) können wir in kleineren Gruppen an unabhängigen Features arbeiten. Wir haben die Features in folgende klassifiziert (mehr zu den einzelnen Komponenten weiter unten):

* UI
* Accounts
* Storage
* SocialAPI
* MusicAPI
* MusicAnalysis

## Branching

Für unseren Workflow verwenden wir für jede Komponente einen eigenen Branch. Auf diesen Branches können die Teams ohne Konflikt-Gefahr einzelne Features implementieren. Nach der Umsetzung einer Komponente können wir den Feature-Branch zurück auf unseren _develop_-Branch mergen. Auf dieser Ebene können wir dann den Controller implementieren, welcher die einzelnen Features verwendet und aufruft. Der _master_-Branch dient zur Speicherung der aktuellsten lauffähigen Version der Anwendung (Haben wir eine Arbeitsphase abgeschlossen und Bearbeiten anschließend neue Features o.Ä., von denen wir noch nicht wissen, ob es fehlerfrei funktioniert, brauchen wir auf diese Weise nicht die lauffähige Version zerstören):

![](https://cloud.githubusercontent.com/assets/15142122/15152190/a141e8b6-16d4-11e6-907c-aab98ac96d84.PNG)

## Feature Komponenten

Hier mal eine oberflächliche Beschreibung der unabhängigen Feature Komponenten.

### UI

Mehr als den obigen Prototyp haben wir leider noch nicht. 
Wir bräuchten in jedem Fall noch so etwas wie Seiten für _Sign in/up_ und eine Lösung für die Anzeige der Playlisten. Gut wäre auch eine _Account-Settings_ Seite.

### Accounts

Für unsere Anwendung wollen wir eine Nutzerverwaltung bereitstellen.
Dazu müssen verschiedene Nutzer angelegt werden können. Diese Nutzer können wir in unserer Datenbank hinterlegen. Besondere Aufmerksamkeit gilt hier der verschlüsselten Speicherung der Passwörter.

**Beispielszenario Sign up**:

**1.** Nutzer gibt Credentials ein (Username, Passwort, Mail) oder meldet sich mit Facebook/Twitter/Spotify/SoundCloud an

**2.** Prüfen auf Duplikate des Nutzers in der Datenbank

**3.** Falls nicht vorhanden: Speichern der neuen Nutzer-Credentials in der Datenbank

**Beispielszenario Sign in**:

**1.** Nutzer gibt Username + Passwort oder Mail + Passwort ein

**2.** Suchen eines zugehörigen Eintrags in der Datenbank

**3.** Falls vorhanden und Passwort korrekt: Login und anpassen des UIs an die Nutzerinformationen (Playlisten etc.)

### Storage

Für die Zuordnung von Playlisten zu Nutzern müssen die Playlisten und Songs in der Datenbank abgelegt und relational mit den Nutzern verknüpt werden.

**Beispielszenario Hinzufügen**:

**1.** Nutzer betätigt Button zum anlegen einer neuen Playlist oder Hinzufügen eines Songs zu einer bestehenden Playlist

**2.** Speichern der erforderlichen Daten in neuen Einträgen und Relationen in der Datenbank

**Bespielszenario Löschen**:

**1.** Nutzer betätigt Button zum Löschen einer Playlist oder dem Song aus einer Playlist

**2.** Finden und Entfernen der erforderlichen Einträge und Relationen in der Datenbank

### SocialAPI

Über dieses Feature wollen wir Playlisten auf Facebook posten oder twittern. Wir benötigen also eine Anbindung an diese Dienste. (Für diese Stelle müssen wir uns noch detailliertere Gedanken bzgl. der notwendigen Konten machen)

**Beispielszenario**:

**1.** Der Nutzer betätigt einen Sharebutton um eine Playlist zu teilen -> Übergabe der Playlist

**2.** Aufruf der APIs (Facebook, Twitter) zum verfassen eines Posts/Tweets mit der Playlist als Inhalt

### MusicAPI

Über diese Schnittstelle sollen Sucheingaben auf Spotify und SoundCloud angefragt und entsprechende Resultate zurück geliefert werden. Diese benötigen wir als Widgets.

**Beispielszenario**:

**1.** Die Suche wird durch Übergabe eines Searchquery (string) gestartet

**2.** Aufruf der APIs (Spotify, SoundCloud) mit dem Suchstring.

**3.** Rückgabe der erhaltenen Widgets (möglicherweise auf die ersten X Elemente beschränkt)

### MusicAnalysis

Nach der Aufnahme eines kurzen Audio-Abschnitts mithilfe des Geräte internen Mikrofons muss die Aufnahme analysiert werden und anschließend die Suche mit dem Ergebnis mittels _MusicAPI_ gestartet werden.

**Beispielszenario**:

**1.** Der Nutzer betätigt den Aufnahme-Button -> Ansteuerung der Hardware (Mikrofon) zum Starten der Aufnahme

Ab hier gibt es zwei Möglichkeiten, je nachdem, was die gewählte API zur Analyse bereitstellt:

**2a.** Der Nutzer betätigt den Aufnahme-Button -> Ansteuerung der Hardware (Mikrofon) zum Stoppen der Aufnahme

**3a.** Analyse der Audioaufnahme

(falls die API die Möglichkeit zur Analyse eines Live-Streams bietet)

**2b.** Analyse durch Übergabe des Aufnahme-Streams (aus dem Mikro) an die API

**3b.** Ansteuerung der Hardware (Mikrofon) zum Stoppen der Aufnahme

**4.** Suchen des Ergebnisses aus der Analyse

# Zuständigkeiten

* Verwaltung: Dennis A.
   * GitHub Repository
   * Azure Website
   * Azure SQL Server
   * Azure SQL Database

* Business Plan: Tobias
   * Business Case
   * Use Case
   * Zielgruppen
   * Kostenübersicht
   * Portalanalyse
   * ToS analysiert
   * UX/UI
   * Markteintritt
   * Marktanalyse
   * Finanzierung
   * Wertschöpfung
   * Wie mache ich Geld damit?

### Features

* UI: Steffen & Dennis A.
* Accounts: Lars & Dennis A.
* Storage: Stefan (& Dennis A.)
* SocialAPI: Clemens
* MusicAPI: Steffen
* MusicAnalysis: Dennis W.