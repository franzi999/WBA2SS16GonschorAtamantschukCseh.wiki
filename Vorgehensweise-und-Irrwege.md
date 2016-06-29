Ganz zu Beginn haben wir uns überlegt was es für Probleme gibt, die wir mit einer Anwendung lösen möchten. Da kamen wir natürlich recht schnell auf typische Probleme eines Studenten. 

**Wie komme ich in die Uni, wenn Busse und Bahnen streiken und ich kein Auto habe?**     
**Lösung:** Eine Anwendung in der Studenten eine Mitfahrgelegenheit anbieten oder buchen können.    
      
**Was esse ich heute Nachmittag in der Mensa? Was für Inhaltsstoffe hat Gericht XY? Kann ich es mit meiner Unverträglichkeit mit gutem Gewissen essen?**    
**Lösung:** Einen Mensa-Menü-Plan in welchem Inhaltsstoffe von Gerichten eingesehen werden können.    

**Ist das Lehrbuch XY zur Zeit verliehen? Und wenn ja, bis wann? **     
**Lösung:** Ein online Bücherverleihsystem in welchem, der Status einzelner Bücher eingesehen werden kann.    

Da jedes Mitglied natürlich eines der drei auserwählten Szenarien als Favoriten hatte, kam es schnell zu Diskussionen. Letztendlich entschieden wir uns für die Anwendung die sich mit Mitfahrgelegenheiten beschäfigt, da sie die einzige Anwendung ist die eine Interaktion des Users zulässt. Alle anderen Ideen ließen keine Interaktion zu, da nur reine Abfragen gemacht werden könnten. So ist es dem User möglich aktiv an der Anwendung teilzunehmen, in dem er zum Beispiel eine Fahrt anbieten kann.    
     
Nachdem wir uns dafür entschieden haben, überlegten wir, welche Ressourcen für unsere Anwendung wichtig sind. Diese hielten wir sehr überschaubar und einigten uns auf genau zwei. User und Fahrten. 
Jeder hatte nun eine ungefähre Vorstellung in welche Richtung es gehen wird. Nachdem jeder seine Idee der Umsetzung vorgeschlagen hat, hatten wir folgenden Plan:
Eine Anwendung bei der sich ein User mit einer Login Funktion ein Profil anlegt und dieses Profil, um angebotene Fahrten erweitert. Außerdem soll es möglich sein, sich passende Fahrten mit Hilfe von Filtern anzeigen zu lassen und buchen zu können.     
      
Doch schnell haben wir bemerkt, dass eine Umsetzung mit Login in Funktion garnicht zu einfach ist und so verzichteten wir auf diese Funktionalität und entschieden uns dafür lieber jedem User eine eindeutige ID zu zuordnen. Unter dieser ID können die Userdaten eingesehen werden.     
     
Das nächste Problem ließ nicht lange auf sich warten. Geplant war es die Userdaten mit den Fahrtendaten über eine Beziehung zu verknüpfen, wie in einer Relationalen Datenbank. Doch leider war dies mit Redis nicht umsetzbar. So mussten wir auf Umwegen die ID nutzen um User mit Fahrten zu verknüpfen. 
     
Nun stand die Realisierung des Dienstgebers im Vordergrund unseres Projekts. Es war relativ schnell möglich per POST, DELETE und GET Anfragen User und Fahrten hinzuzufügen, zu ändern, abzufragen und zu löschen.    
Bei einem der Workshop Termine ist uns etwas im Bezug auf REST-Tauglichkeit aufgefallen. Die Basis der REST-Spezifikation ist CRUD, welche aussagt, dass das Beschaffen, Ändern etc. von Informationen nur ausschließlich und korrekt über die standartisierten HTTP-Befehle(GET, PUT, POST, DELETE) erfolgen darf. Damit unser Code REST-konform ist, haben wir ihn ausgebessert.     
     
Als nächster Meilenstein unseres Projekts erstellten wir Use-Cases. Diese beinhalteten alle Anforderungen an den Dienstnutzer. Dies war besonders wichtig um eine Grundlage zur Implementierung des Dienstnutzers zu schaffen. Auch hier gab es immer wieder Überlegungen darüber, welche Akteure nun zum Beispiel User oder Fahrten löschen können. User und Administrator? Oder nur der Administrator? Zum Schluss haben wir uns dafür entschieden, dass es beiden möglich ist etwas zu löschen. Dem User hingegen ist es natürlich nur möglich sein eigenes Profil und seine eigenen Fahrten zu löschen.   
Außerdem beschäftigte uns noch ein weiteres Problem bei der Umsetzung der Use-Cases. Wie setzt man die Buchung einer Fahrt um? Es kamen viele Ideen und jede hatte ihr Für und Wider. Zum Schluss entschieden wir uns für eine Bestätigungsmail an den User mit allen Informationen zu seiner gebuchten Fahrt. Außerdem wird direkt bei der Fahrt die Anzahl der Plätze um eins reduziert. So soll es vermieden werden, dass sich mehr Leute zu einer Fahrt anmelden wie es Plätze gibt.    
       
Bei der Implementierung kam es zu zwischendurch zu kleinen Problemen, welche wir jedoch recht schnell mit Hilfe der Betreuer lösen konnten. So konnten Probleme wie z.B. Fehlermeldungen bei einem POST-Befehl gelöst werden.     
