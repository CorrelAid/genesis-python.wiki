# Eurostat Python Wrapper
Python Library von eurostat (Europäische Statistikbehörder). Release 2021. Python >=3.6.
[Link zum Repo](https://pypi.org/project/eurostat/)
Die Library bietet verschiedene Funktionalitäten um öffentlich zugängliche Daten von eurostat abzurufen. Dabei ist keine Benutzer-Authentifizierung notwendig. Die Daten werden als so genannte "datasets" bereit gestellt (keine cubes, oder andere Unterscheidung -> Ein "Zielformat"). Fast jede Funktion ist als xxx_get_data() [get tuple] und xxx_get_data_df() [get df] implementiert.
**Funktionalitäten (grober Überblick):**
* Get Table of Content (Übersicht aller verfügbaren Statistiken)
* Ausgabe von Merkmalen von Variablen als Dictionary (siehe eurostat.get_dic(code))
* SDMX-basierte Funktionalitäten
* ...morgen gehts weiter...

