So langsam kommen wir an den Punkt, an dem wir das UI mit der Logik verknüpfen können/müssen. Ich habe mir für eine einfache und strukturierte Zusammenarbeit simple Konventionen überlegt. Da ich keine Erfahrung mit Web-Projekten in JavaScript habe, stellt das nur eine sehr oberflächlich gehaltene und anfängerhafte Struktur des Codes dar, welche eher aus klassischer Desktop- und App-Entwicklung angeregt wurden ;-) Falls jemand Verbesserungen/Erweiterung oder Kritik äußern möchte, sei er herzlich dazu eingeladen, sein Wissen zu teilen :-)

# Code Structure

Um das UI ein wenig von der Logik zu entkoppeln, sollten wir eine weitere logische Schicht einfügen. Zu der View und dem Backend wird noch ein Vermittler geschaltet:

![](https://cloud.githubusercontent.com/assets/15142122/15501148/37be2d72-21ac-11e6-99fd-57502f6380b5.PNG)

**UI**

In der _UI_ Komponente befinden sich das Markup (HTML) und die Styles (CSS) für die einzelnen Seiten. Die Trennung von Beschreibung und Styling sollte hier ebenfalls eingehalten werden, um diese unabhängig voneinander bearbeiten zu können. Von den Seiten werden Events (wie z.B. ein Button-Klick) an den _Vermittler_ weitergeleitet.

**Code Behind**

Die _Vermittler_ Komponente, oder der _Code-Behind_ (JS) der entsprechenden Page, nimmt die Events aus dem _UI_ entgegen. Die erforderlichen Parameter werden ausgelesen (z.B. aus Eingabefeldern auf der Seite) und anschließend die _Backend_-Logik aufgerufen. Mit den erhaltenen Ergebnissen kann das _UI_ wiederum aktualisiert werden.

**Backend**

Im _Backend_ befindet sich die eigentliche Funktionalität (Aufrufe von APIs der verschiedenen Musikplattformen etc.). Die Komponenten können mit den benötigten Parametern im _Code-Behind_ aufgerufen werden und diese auswerten. Abschließend werden Informationen, welche für die Aktualisierung des _UI_ von Interesse sind, an den Aufrufer (der _Vermittler_) zurück gegeben.

## Plain Examples

Zur Verdeutlichung des Umsetzungsvorschlag zunächst noch zwei kleine Beispiele.

### Example 1: Greeting

Zunächst mal ein klassisches _Hello World_.

**UI**

Die Page definiert ein einfaches Eingabefeld (zur Eingabe eines Namens) und einen Button für die Begrüßung.
Im Header werden der Style und die benötigen Quelldateien referenziert.

`page1.html` :

    <head>
        ...
        <!-- Reference corresponding style sheet -->
        <link rel="stylesheet" href="page1.css">

        <!-- Include local API files -->
        <script src="SomeAPI/greet.js"></script>
        <!-- Include corresponding Code-Behind file -->
        <script src="page1.js"></script>
    </head>
    <body>
	<h1>Greetings</h1>
	
	<input id="input" type="text"></input>
	<button onclick="greetMe_click()">Greet me</button>
	<p id="output"></p>
    </body>

Der zugehörige Style färbt hier bloß die Überschrift rot.

`page1.css` :

    h1
    {
	    color : red;
    }

**Code Behind**

Im der zugehörigen Quelldatei der Seite ist die Funktion definiert, welche bei Klick des Buttons aufgerufen wird.

`page1.js`

    function greetMe_click()
    {
	    // Collect parameters
	    var name = document.getElementById("input").value;
	
	    // Execute backend logic
	    var result = greetMe(name);
	
	    // Update UI
	    document.getElementById("output").innerHTML = result;
    }

Zuerst werden die Parameter aus der Page ausgelesen (Name), anschließend die Funktion der API aufgerufen und die Page wieder mit dem Ergebnis aktualisiert.

**Backend**

In der API befindet sich in diesem einfachen Beispiel nur eine Funktion, welche aus dem Eingabenamen eine Begrüßung formuliert und zurück gibt.

`greet.js`

    function greetMe(name)
    {
	    return "Hello, " + name + "!";
    }

### Example 2: Spotify

Hier noch ein etwas anwendungsnäheres Beispiel (Spotify Search).

