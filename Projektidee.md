# Expose   
## Projektidee für WBA2 SS16 von:     
mi1635 Franziska Gonschor   
mi1586 Sergej Atamantschuk    
mi1609 Krisztian Cseh        
**Problemstellung:**   
Viele Studenten in der Umgebung der der Th Köln haben Probleme die Hochschule mit Bus und Bahn zu erreichen, auf Grund von unzureichenden Verbindungen oder Streiks. Daher soll es nun eine Möglichkeit entstehen, bei der sich Studenten über Mitfahrgelegenheiten austauschen können, denn viele Studenten haben noch Platz auf dem Weg zur Hochschule oder wieder zurück.    
     
**Problemlösung:**    
Es soll ein Portal entstehen, in welchem Studenten freie Plätze auf bestimmten Strecken in ihrem Pkw anbieten können. Angaben wie Datum, Uhrzeit, Strecke und Telefonnummer sind notwendig. Auf diese Angebote können sich Studenten melden, die noch eine Mitfahrgelegenheit suchen.     

**Dienstnutzer:**    
Das Portal soll Daten wie Datum, Uhrzeit, Telefonnummer und Streckeninformationen speichern und filtern können, sodass nur relevante Mitfahrgelegenheiten angezeigt werden. Studenten können Mitfahrangebote erstellen oder sich bei Fahrten als Mitfahrer eintragen.     

**Dienstanbieter:**   
Aktuelle Anzeigen werden in der Datenbank gespeichert. Auf der Startseite werden die aktuellen Angebote angezeigt. Es handelt sich um einen (REST-) Webservice auf Basis von Node.js.    

## Alternative Ideen    
Neben unserer nun ausgewählten Projektidee (s. oben), hatten wir noch zwei weitere Ideen. Diese werden im folgenden geschildert und es wird erläutert, weshalb wir uns gegen sie entschieden haben.    

**Bibliotheksverwaltung**    
Es sollte ein Bibliotheksverwaltungssystem entstehen auf welches Studenten direkt, ggf. auch von Zuhause drauf zu greifen können. Dieses System sollte Studenten die Möglichkeit geben ganz bequem von Zuhause aus nach zu sehen welche Bücher zur Zeit verliehen sind, bis wann und welche Bücher aktuell zur Verfügung stehen. Um möglichst präzise Ergebnisse zu erhalten, sollten Studenten ein Formular ausfüllen. So wäre es möglich geworden, nur passende Literatur angezeigt zu bekommen.    
    
**Mensa-Menüplan**    
Eine weitere Idee war, den Menüplan der Mensa online zu stellen. Allerdings sollten nicht nur die Gerichte erwähnt werden, sondern auch ihre Inhaltsstoffe, sodass Studenten mit z.B. Unverträglichkeiten genau wissen, welches Gericht sie essen können und welches besser nicht. So sollte zum Beispiel ein Filter gezieltes Suchen nach Inhaltsstoffen das Ganze erleichtern. So hätte ein Student mit einer Laktoseunverträglichkeit direkt sehen können, welche Gerichte für ihn nicht in Frage kommen.    

Wir haben uns gegen die beiden letzten Ideen entschieden, da sie dem Nutzer sehr wenig Interaktion bieten. In unserer auserwählten Idee, welche sich mit Mitfahrgelegenheiten beschäftigt kann der Nutzer aktiv mitwirken. Er kann Fahrten anbieten(erstellen) oder an Fahrten teilnehmen(buchen). So ist es möglich, dass die Nutzer aktiv an den Inhalten mit gestalten können.   


