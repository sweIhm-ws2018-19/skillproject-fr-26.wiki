<table>
<tr>
<th>Table of content</th>
</tr>
<tr>
<td>
<ul>
<li><a href="#aufgabe-1">Aufgabe 1</a></li>
<li><a href="#aufgabe-2">Aufgabe 2</a></li>
<li><a href="#aufgabe-3">Aufgabe 3</a></li>
<li><a href="#aufgabe-4">Aufgabe 4</a></li>
<li><a href="#aufgabe-5">Aufgabe 5</a></li>
<li><a href="#aufgabe-6">Aufgabe 6</a></li>
<li><a href="#aufgabe-7">Aufgabe 7</a></li>
<li><a href="#aufgabe-8">Aufgabe 8</a></li>
<li><a href="#aufgabe-9">Aufgabe 9</a></li>
</ul>
</td>
</tr>
</table>

# Aufgabe 1
### Aufgabenstellung
Eine einfache Kamera-App auf einem Smartphone hat folgende Funktionen:
1. Foto aufnehmen
2. Videoaufnahme starten
3. Videoaufnahme beenden
4. Blitz einstellen (aus/ein/auto)
5. Fotoalbum ansehen
Stellen Sie die Funktionalität dieser Kamera in Form eines UML-Anwendungsfall-diagramms dar.
### Lösung
![Aufgabe 1: Anwendungsfalldiagramm Kamera-App](https://raw.githubusercontent.com/sweIhm-ws2018-19/skillproject-fr-26/master/Praktikumsaufgaben/UML/%C3%9Cbungsblatt2/Aufg1/Aufgabe01.PNG)
# Aufgabe 2
### Aufgabenstellung
Zeichnen Sie die folgenden Notationselemente für UML-Aktivitätsdiagramme:
a) Aktion
b) Entscheidung
c) Zusammenführung
d) Teilung
e) Synchronisation
f) Startknoten
g) Endknoten
h) Objektknoten
i) Eingangsparameter
j) Ausgangsparameter
k) Partition
l) Entscheidung und Zusammenführung
Stellen Sie die Funktionalität dieser Kamera in Form eines UML-Anwendungsfall-diagramms dar.
### Lösung
![UML_Aktivitätsdiagramm Notationselemente](https://github.com/sweIhm-ws2018-19/skillproject-fr-26/blob/master/Praktikumsaufgaben/UML/%C3%9Cbungsblatt2/Aufg2/Aufgabe2.png?raw=true)
# Aufgabe 3
### Aufgabenstellung
Modellieren Sie die folgenden Zusammenhänge in einem UML-Anwendungsfalldiagramm.
Die Nutzer eines Systems zur Vermittlung von Mitfahrgelegenheiten sind Fahrer und Mitfahrer. Fahrer können ihre Fahrten im System eingeben. Fahrten können entweder einfache Fahrten (ein Start- und ein Zielort) oder sogenannte Etappenfahren (ein Startort, mehrere Zwischenziele und ein Zielort) sein.
Mitfahrer können nach Mitfahrgelegenheiten suchen. Sowohl das Suchen als auch das Eingeben von Fahrten beinhaltet das Erfassen von Start- oder Zielorten. Außerdem können sowohl Fahrer als auch Mitfahrer Mitfahrgelegenheiten absagen.
Weitere Funktionen als hier beschrieben gibt es nicht. Das System ist ein sehr einfaches System. Fahrer und Mitfahrer können nicht über das hier beschriebene System kommunizieren. Die Kontaktaufnahme erfolgt außerhalb des Systems über Telefon oder Messaging Service. Auch die Bezahlung erfolgt außerhalb des Systems.
Als Lösungshinweis ist das folgende unvollständige Anwendungsfalldiagramm gegeben. Vervollständigen Sie dieses Diagramm.
### Lösung
![UML Use-Case-Diagramm](https://github.com/sweIhm-ws2018-19/skillproject-fr-26/blob/master/Praktikumsaufgaben/UML/%C3%9Cbungsblatt2/Aufg3/Aufg3-export.png)
# Aufgabe 4
### Aufgabenstellung
Dieses Aktivitätsdiagramm zeigt die Aktivität Foto aufnehmen einer Digitalkamera-App.
In diesem Aktivitätsdiagramm ist die Verwendung des Kamerablitzes nicht berücksichtigt.
Ergänzen Sie die Verwendung des Kamerablitzes in der Aktivität Foto aufnehmen. Ergänzen Sie dazu die folgenden Aktionen:
Blitzeinstellungen einlesen, Belichtung messen, Blitz zünden
Bauen Sie diese Aktionen unter richtiger Verwendung von Entscheidungen, Zusammenführung und Synchronisation in den Ablauf der Aktivität Foto aufnehmen ein. Stellen Sie sicher, dass der Blitz gezündet wird, wenn die Blende geöffnet ist, sofern ein Blitz bei der Aufnahme des Bildes verwendet werden soll oder muss.
### Lösung
![UML Aktivitäts Diagramm](https://github.com/sweIhm-ws2018-19/skillproject-fr-26/blob/master/Praktikumsaufgaben/UML/%C3%9Cbungsblatt2/Aufg4/Aufg4_Fotos_aufnehmen_ActivityDiagramm.png)
# Aufgabe 5
### Aufgabenstellung
Zeichnen Sie die folgenden Notationselemente für UML-Anwendungsfalldiagramme:
a) Akteur
b) abstrakter Akteur
c) Systemgrenze
d) Anwendungsfall
e) Spezialisierung von Anwendungsfällen
f) Erweiterungsbeziehung
g) Enthältbeziehung
### Lösung
![Aufgabe 5: Notationselemente UML-Anwendungsfalldiagramm](https://raw.githubusercontent.com/sweIhm-ws2018-19/skillproject-fr-26/master/Praktikumsaufgaben/UML/%C3%9Cbungsblatt2/Aufg5/Aufgabe05.PNG)
# Aufgabe 6
### Aufgabenstellung
Wir betrachten eine Software zur Unterstützung eines Online Shops. Gegeben sei folgender Anwendungsfall mit folgender Anwendungsfallbeschreibung:
Name: Auftrag ausführen
Kurzbeschreibung: Schritte, die in Software realisiert werden, wenn Waren an einen Kunden ausgeliefert werden.
* Akteure: Kundensachbearbeiter
* Auslöser: Bestellung des Kunden trifft ein
* Vorbedingungen: Kunde hat Bestellung aufgegeben
* Eingehende Informationen: Kundendaten, Artikelliste
* Ergebnisse: Auftragsbestätigung an den Kunden
* Nachbedingungen: Auftragszustand in Datenbank eingetragen
* Ablauf:
1. Kundendaten (Liefer- und Rechnungsanschrift, Bezahlinformation) aus Bestellung abrufen
2. Artikelliste erfassen
3. Verfügbarkeit jedes Artikels prüfen
4. Auftragsbestätigung mit jeweiligem Lieferdatum an Kunden schicken
5. Rechnung an Kunden schicken
6. Kreditkarte belasten
7. Packliste mit Adressaufkleber an Lager schicken
8. Auftragszustand in Datenbank eintragen
* Erweiterungen
1. a) Kundendaten in Datenbank aktualisieren
2. a) Artikelliste in Kundendatenbank speichern
* Alternativen
1. a) Neukunden in Datenbank erfassen
* Ansprechpartner
* Risiko
* Priorität
* Aufwand
* Änderungen

Erstellen Sie ein Aktivitätsdiagramm zur Darstellung des Ablaufs in dem oben beschriebenen Anwendungsfall.
### Lösung
![UML Aktivitäts Diagramm](https://github.com/sweIhm-ws2018-19/skillproject-fr-26/blob/master/Praktikumsaufgaben/UML/%C3%9Cbungsblatt2/Aufg6/Aufg6_Aktivit%C3%A4tsdiagramm.png)
# Aufgabe 7
### Aufgabenstellung
Zeichnen Sie zu diesem Sequenzdiagramm ein passendes Klassendiagramm. Tragen Sie in das Klassendiagramm nur die Informationen ein, die Sie aus diesem Sequenzdiagramm auslesen können.
### Lösung
![Sequenzdiagramm](https://github.com/sweIhm-ws2018-19/skillproject-fr-26/blob/master/Praktikumsaufgaben/UML/%C3%9Cbungsblatt2/Aufg7/aufgabe7.png?raw=true)
# Aufgabe 8
### Aufgabenstellung
Gegeben ist das folgende Klassendiagramm, in dem dargestellt ist, dass Dokumente verschiedene Inhalte enthalten können: Text, Grafik und andere Dokumente. Grafiken können zusammengesetzt sein und andere Grafiken enthalten. Die „drucken()“-Operationen drucken jeweils den Inhalt des betreffenden Objekts sowie der enthaltenen Objekte, wozu jeweils deren „drucken()“-Operationen aufgerufen werden.
Stellen Sie in einem Objektdiagramm ein Dokument (Dokument1) dar, das einen Text, ein weiteres Dokument (Dokument2) mit einem Text und eine zusammengesetzte Grafik enthält. Die zusammengesetzte Grafik besteht aus zwei einfachen Grafiken.
### Lösung
![UML Objektdiagramm](https://github.com/sweIhm-ws2018-19/skillproject-fr-26/blob/master/Praktikumsaufgaben/UML/%C3%9Cbungsblatt2/Aufg8/Aufg8-export.png)
# Aufgabe 9
### Aufgabenstellung
Erstellen Sie ein Sequenzdiagramm für den Aufruf der Operation „drucken()“ von Dokument1 aus Aufgabe 8.
### Lösung
![UML Sequenzdiagramm](https://github.com/sweIhm-ws2018-19/skillproject-fr-26/blob/master/Praktikumsaufgaben/UML/%C3%9Cbungsblatt2/Aufg9/Aufg9-export.png)