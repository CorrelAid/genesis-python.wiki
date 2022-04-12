## Szenario: Finde Ölimport pro Land von 2015-2021 (only API)

1) /find

a) Tabellen
- Suchwort: Öl* => keine Resultate, Stern funktioniert nicht
- Suchwort: Oel => Alle möglichen (irrelevanten) Ergebnisse
- Suchwort: Öl=> Alle möglichen (irrelevanten) Ergebnisse
- Suchwort: Ölimporte => keine Resultate

b) Merkmale
- Suchwort: Öl => alle möglichen Merkmale, die (wahrscheinlich) Öl als Ausprägung haben, z.B. Abfallarten, Einfuhrpreise
- Suchwort: Ölimport => keine Resultate

c) Statistiken
- Suchwort: Öl => alle möglichen Statistiken, die (wahrscheinlich) Öl als haben.

=> Über find ist es fast unmöglich die gesuchten Daten zu finden, entweder zu viele Treffer (auch super irrelevante Sachen) oder gar keine Treffer, wenn Formulierung unscharf

=> Frage: Kombination von mehren Suchbegriffen möglich? Wie Suchbegriffe kombinieren?

=> Antwort: "Öl Import" liefert relevantere Tabellen
- Mehrere Tabellen mit verschiedener Granularität (Fortführung mit Tabelle 51000-0007: Alle Ex-und Importe nach Jahr und Land)

=> Idee: Falls nicht vorhanden, können wir selber eine fortgeschrittene Suche einführen. Bsp. "Öl+Import" ist gemeinsames subset der beiden Individualergebnisse.

2) /data/table
- Tabelle 51000-0007: Tabelle zu groß, um abgerufen zu werden

Option 1: Als Job starten
   => Empfehlung der API; parameter auftrag = True; klappte nicht
- Parameter job = true; Resultat = 51000-0007_494780303
- Endpoint /data/results gibt korrekte Ergebnisse zurück

 Option 2: Merkmale einschränken
- Mit /metadata Merkmale herausfinden, gibt Spalten und Reihen zurück
- Warenverzeichnis hat den Code: WAM2
- Herausfinden der Merkmalsausprägungen mit /catalogue/values2variable (Resultat: 95 Ausprägungen, Selection Öl funktioniert nicht)

=> Problem: Kein Öl im Warenverzeichnis (WAM2), in der UI kann andere Systematik verwendet werden, die Öl enthält. Warum ist das so? Wie kann man das mit API ändern?

-----

Alternativer Prozess:
1) /catalogue/statistics

1.1) /catalogue/statistics
- Alle Statistiken sind zuviel, ca 100 Ergebnisse
- Suchwort: Öl => keine Treffer
- Suchwort: Export => keine Treffer
- Suchwort: Außenhandel => Treffer: Code 51000

1.2) /catalogue/tables
- Suchwort: 51000* => Gibt alles Außenhandelsstatistiken zurück

2) /catalogue/values (Merkmalsausprägungen)
- Suchwort: *Öl* => Irrelevante Ergebnisse

=> Frage: Können wir die Themenhierarchie aus der UI abbilden? Diese ist gröber (10 Ausprägungen) als statistics (~100) und eignet sich eher für eine hierachische Suche.

Anderes:
Wenn nach Text gesucht wird, muss "searchcriterion = Inhalt" sein.
Suchfunktion: Immer "*Öl*" nutzen
Über Google gefunden: https://www.destatis.de/DE/Themen/Wirtschaft/Aussenhandel/Tabellen/rohoel-jaehrlich.html (bearbeitet) 

## Szenario: Finde Anzahl Bachelorabschlüsse pro Studiengang für 2021

1) /find
- Suchwort: Bachelor+Abschluss => ca. 20 resultate, aber keine Dimension Studiengang
- Suchwort: Abschluss+Studiengang => keine Resultate

=> Aus der UI geht hervor, dass es wohl eine Sonderauswertung Bachelorabschluss im Jahr 2018 gab

=> Sonderauswertung über API nicht auffindbar

=> Desweiteren hätte es wieder ein Problem mit dem Wording gegeben, die "Studiengang" nennt sich in Destatis "Fächergruppe"