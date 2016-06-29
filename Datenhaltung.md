# Datenhaltung #
Um die Anforderungen des Projekts realisieren zu können, wurden folgende Entitys für Datenhaltung definiert:     
>Users     
>Fahrten

In  **`Users`** werden benötigte Informationen zu den einzelnen Benutzern gespeichert und verwaltet.    
### Users ###
<hr>
    
	id: Integer       - eindeutige Id des Benutzers     
	vorname: String   - vorname des Benutzers     
	nachname: String  - nachname des Benutzers     
	tel: Integer      - Festnetznummer des Benutzers       
	mobil: Integer    - Handynummer des Benutzers       
	mail: String      - Email-Adresse des Benutzers  
	car: String       - Auto des Benutzers 
Benutzer haben die Möglichkeit neue Fahrten zu erstellen. Informationen zu den eizelnen Fahrten werden in **`Fahrten`** gespeichert und verwaltet.   
### Fahrten ###
<hr>
	id: Integer        - Eindeutige Id der Fahrt
	start: String      - Startpunkt der Fahrt
 	ziel: String       - Ankunftspunkt der Fahrt
 	plaetze: Integer   - Anzahl noch verfügbarer Plätze
	u_id: Integer      - Id des Benutzers, der die Fahrt erstellt     
Die Beziеhung zwischen `Users` und `Fahrten` kann in der rationalen Datenbank folgendermaßen dargestellt werden:

<dt><img src="https://github.com/Igelex/Bilder/blob/master/DB2.png" width="900" 
   height="300" title="DB"></dt>

Daraus wird klar, dass der Benutzer erstmal seine `User`-Daten angeben muss, danach kann eine Fahrt erstellt werden. Der Benutzer kann dabei mehrere Fahrten erstellen. Die Verknüpfung `User` zu `Fahrt` geschieht über `id` des Benutzers.      
        
Als Instrument für die Umsetzung der oben aufgeführten Datenbank wird **Redis** benutzt. Dabei werden die im Workshop vorgestellten
`SET` und `GET`-Methoden jeweils für das Erstellen und die Ausgabe der Benutzer und Fahrten umgesetzt. Da die Funktionalität des Redis-Datenbanksystems der Projektidee völlig entspricht, wurden Alternativen wie zum Beispiel "NoSQL" zwar in Betracht genommen, doch aufgrund der guten Übersichtlichkeit und relativ einfachen Struktur ist Redis eine sinnvolle Entscheidung.     
    
Die Verwaltung aller notwendigen Daten geschieht auf der Seite des Dienstanbieters. Die Datenhaltung des Dienstnutzers wurde im Rahmen des Projekts nicht vorgesehen.