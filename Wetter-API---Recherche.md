## OpenWeatherMap
Adresse: https://openweathermap.org  
Pricing: free (60 API Aufrufe pro Minute)  
Features:
* Vorhersage
* Aktuelles Wetter

Beispielaufrufe:
* Aktuelles Wetter für München  
https://api.openweathermap.org/data/2.5/weather?q=Munich&APPID=c5a122073fa1a5d290b62089e179531b
* Wettervorhersage für München (die nächsten 5 Tage in 3h Intervallen)  
https://api.openweathermap.org/data/2.5/forecast?q=Munich&APPID=c5a122073fa1a5d290b62089e179531b

Zu klären:
* Soll das Wetter für den Großraum München bestimmt werden oder basierend auf dem Standort des Benutzers?

Probleme:
* Es könnte bei einer langen Aktivität, z.B. 6h, vorkommen, dass es aktuell nicht regnet, aber in 4h wiederum schon. Um Wetterdaten vernünftig mit einbeziehen zu können müsste die Eingabereihenfolge des Benutzers angepasst werden.   
**Aktuell:** Langweilig -> Drinnen/Draußen? -> Wie lange? -> ...  
**Angepasst:** Langweilig -> Wie lange? -> Drinnen/Draußen? -> ...  
Somit kann im Schritt "Wie lange?" geprüft werden, wie das wetter für diesen Zeitraum ist und kann dem entsprechend aussagen, ob es sinnvoll wäre etwas drinnen oder draußen zu machen.

## HERE Weather
* [HERE Wetter REST](https://developer.here.com/api-explorer/rest/auto_weather)
Kostenloser Account erforderlich. Verschiedene Einstellungsmöglichkeiten nach PLZ oder Ort