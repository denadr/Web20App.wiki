# Website

**master**-Branch:

http://web20app.azurewebsites.net/Web20 

**develop**-Branch:

http://web20app-dev.azurewebsites.net/Web20 

**Notiz**: Momentan habe ich das _Continuous Deployment_ noch nicht am laufen. Das _Publishing_ muss ich daher noch manuell machen.

**Bemerkung**: Seit wir unsere Website auf HTTPS mit einem lokal, privat generierten Sicherheitszertifikat umgestellt haben, funktioniert das Publishing auf Azure nicht mehr. Dazu benötigen wir dann einen Key einer offiziellen Zertifizierungsstelle.

# SQL Server

**Name**: web20appserver.database.windows.net

**Admin Login**: Web20App

# SQL Database

## ConnectionStrings

**ADO.NET**: 

Server=tcp:web20appserver.database.windows.net,1433;Database=Web20AppDatabase;User ID=Web20App@web20appserver;Password={your_password_here};Encrypt=True;TrustServerCertificate=False;Connection Timeout=30;

**ODBC** (Open Database Connectivity, includes Node.js):

Driver={SQL Server Native Client 11.0};Server=tcp:web20appserver.database.windows.net,1433;Database=Web20AppDatabase;Uid=Web20App@web20appserver;Pwd={your_password_here};Encrypt=yes;TrustServerCertificate=no;Connection Timeout=30;

**PHP**:

Server: web20appserver.database.windows.net,1433 \r\nSQL Database: Web20AppDatabase\r\nUser Name: Web20App\r\n\r\nPHP Data Objects(PDO) Sample Code:\r\n\r\ntry {\r\n   $conn = new PDO ( \"sqlsrv:server = tcp:web20appserver.database.windows.net,1433; Database = Web20AppDatabase\", \"Web20App\", \"{your_password_here}\");\r\n    $conn->setAttribute( PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION );\r\n}\r\ncatch ( PDOException $e ) {\r\n   print( \"Error connecting to SQL Server.\" );\r\n   die(print_r($e));\r\n}\r\n\rSQL Server Extension Sample Code:\r\n\r\n$connectionInfo = array(\"UID\" => \"Web20App@web20appserver\", \"pwd\" => \"{your_password_here}\", \"Database\" => \"Web20AppDatabase\", \"LoginTimeout\" => 30, \"Encrypt\" => 1, \"TrustServerCertificate\" => 0);\r\n$serverName = \"tcp:web20appserver.database.windows.net,1433\";\r\n$conn = sqlsrv_connect($serverName, $connectionInfo);

**JDBC** (Java Database Connectivity):

jdbc:sqlserver://web20appserver.database.windows.net:1433;database=Web20AppDatabase;user=Web20App@web20appserver;password={your_password_here};encrypt=true;trustServerCertificate=false;hostNameInCertificate=*.database.windows.net;loginTimeout=30;

# Test Data

## User

Der Username ist auch gleichzeitig euer Passwort.

![](https://cloud.githubusercontent.com/assets/15142122/16186783/bd0071d6-36cc-11e6-820a-0f8f62d0a70c.PNG)

Wir haben auch Testnutzer für das Sharing auf Facebook und Twitter angelegt:

### Facebook

User: Max Muster

Passwort: maxmusterfacebook

### Twitter

User: maxmuster18059

Passwort: maxmustertwitter

#### E-Mail

User: maxmuster18059@web.de

Passwort: maxmusterweb.de