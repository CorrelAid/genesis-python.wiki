# Eurostat Python Wrapper
Python Library von eurostat (Europäische Statistikbehörde). Release 2021. Python >=3.6.<br>
[Link zu PyPi](https://pypi.org/project/eurostat/) <br>
[Link zu Repo](https://bitbucket.org/noemicazzaniga/eurostat/src/master/)<br>
Die Library bietet verschiedene Funktionalitäten um öffentlich zugängliche Daten von eurostat abzurufen. Dabei ist keine Benutzer-Authentifizierung notwendig. Die Daten werden als so genannte "datasets" bereit gestellt (keine cubes, oder andere Unterscheidung -> Ein "Zielformat"). Fast jede Funktion ist als xxx_get_data() [get tuple] und xxx_get_data_df() [get df] implementiert.
**Funktionalitäten (grober Überblick):**
* Get Table of Content (Übersicht aller verfügbaren Statistiken)
* Ausgabe von Merkmalen von Variablen als Dictionary (siehe eurostat.get_dic(code))[ähnlich wie bei genesis über catalogue value2variable]
* SDMX-basierte Funktionalitäten
* Bei großen Tabellen gibt es eine Progress-Anzeige
* Alle Daten sind als DataFrame verfügbar
* Proxy-Funktion: Es ist möglich ein Proxy-Server dazwischen zu schalten


