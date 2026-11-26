# Welche Digital-Twin-Plattform passt zum Servicegeschäft? Eine Nutzwertanalyse am Beispiel eines Kaffeemaschinen-Herstellers

*Von Bayrem Trabelsi, gemeinsam mit Maik Wolfmüller und Ismail Cadi. Entstanden im Master Wirtschaftsinformatik an der Hochschule Worms (Fallstudie im Modul "IT-Management zur Software-Auswahl", 2024).*

**Hinweis:** Die CoffeeBean Company ist ein fiktiver Fall aus der Lehre. Alle Annahmen und Preise stammen aus unserer Studienarbeit (Stand Juni 2024) und sind keine Angebote.

---

## Die Ausgangslage

Stell dir einen Hersteller von Kaffeemaschinen vor: 500 Millionen Euro Umsatz, 500.000 verkaufte Maschinen pro Jahr, 800 Mitarbeitende, davon 100 im Service und 25 in der IT. Die Systemlandschaft basiert auf SAP S/4HANA.

Das Problem: Niemand weiß zuverlässig, in welchem Zustand die Maschinen beim Kunden gerade sind. Fehler werden erst gemeldet, wenn sie auftreten. Die Folge sind lange Durchlaufzeiten, unklarer Ersatzteilbedarf und eine Kundenzufriedenheit, die in der letzten Umfrage von "gut" auf "unzufrieden" gefallen ist.

Die Lösung soll ein **Digital Twin** sein: ein digitales Abbild jeder installierten Maschine, das Status, Wartungszustand und Fehlermeldungen in Echtzeit zeigt (zum Stand der Technik siehe [1]). Unsere Aufgabe war es, eine passende Plattform auszuwählen und ein Einführungskonzept zu entwerfen.

## Schritt 1: Anforderungen verstehen

Jede Abteilung wollte etwas anderes:

| Rolle | Anforderung |
|---|---|
| Service-Leiter | Kürzere Prozessdurchlaufzeiten |
| Vertriebsleiter | Neue, schnellere Serviceabläufe |
| Einkauf | Transparenz beim Ersatzteilbedarf |
| IT-Leiter | Marktführender Anbieter, einfache Bedienung, On-Premise oder Cloud egal |

Dazu kamen aus den Workshops: Anbindung an SAP S/4HANA, Skalierbarkeit, IoT-Sensordaten und höchstens sechs Monate bis zur Einführung.

Die Beratungslektion daraus: **Anforderungen sind selten widerspruchsfrei.** Gute Auswahlverfahren machen die Prioritäten sichtbar, bevor über Produkte gesprochen wird.

## Schritt 2: Die Architektur

Wir haben den Digital Twin in sechs Schichten beschrieben: Geräteschicht (Sensoren für Temperatur, Druck, Durchfluss, Füllstand, Vibration, Leistung), Netzwerk, Daten, Analyse und Visualisierung, Anwendung und Integration sowie Sicherheit und Verwaltung. Ein IoT-Gateway sammelt die Sensordaten und überträgt sie an die Plattform [2].

Der Zielprozess für Fehlerbehebung sieht so aus:

1. Die Maschine sendet regelmäßig Status und Fehlermeldungen.
2. Die Plattform speichert und analysiert die Daten.
3. Bei einem Problem erzeugt sie eine Fehlermeldung und leitet sie an das Remote-Support-System.
4. Der Remote-Support versucht eine Diagnose und Behebung aus der Ferne.
5. Nur wenn nötig, fährt ein Servicetechniker vor Ort.
6. Der Status wird aktualisiert und der Kunde informiert.

## Schritt 3: Drei Plattformen im Vergleich

Wir haben drei etablierte Plattformen verglichen (Beschreibungen nach Herstellerangaben [3], [4], [5]):

- **IBM Maximo Application Suite:** integrierte Plattform für Asset Management, Wartung (CMMS/EAM), Predictive Maintenance und Field Service Management.
- **GE Digital Predix:** industrielle IoT-Plattform (PaaS) mit starker Datenverarbeitung und Analytik am Edge und in der Cloud.
- **Siemens MindSphere:** offenes, cloudbasiertes IoT-Betriebssystem mit vielen Konnektoren und Partnerökosystem.

## Schritt 4: Die Nutzwertanalyse

Wir haben acht Kriterien gewichtet und jede Plattform auf einer Skala von 1 bis 10 bewertet (Methode der Nutzwertanalyse nach [6], [7]). Die Gewichte haben wir direkt aus den Anforderungen abgeleitet: Das Ziel des Service-Leiters (Prozessoptimierung) bekam mit 20 % das größte Gewicht.

| Kriterium | Gewicht | MindSphere | Predix | Maximo |
|---|---|---|---|---|
| Prozessoptimierung | 20 % | 8 | 8 | 10 |
| Flexibilität und Anpassbarkeit | 15 % | 10 | 8 | 8 |
| Ersatzteilmanagement | 15 % | 8 | 6 | 10 |
| Benutzerfreundlichkeit | 10 % | 8 | 8 | 6 |
| Integration (SAP) | 10 % | 8 | 6 | 10 |
| Skalierbarkeit | 10 % | 8 | 8 | 10 |
| Support und Updates | 10 % | 8 | 8 | 8 |
| Kosten-Nutzen | 10 % | 8 | 8 | 6 |
| **Gesamt** | **100 %** | **8,3** | **7,5** | **8,7** |

**Ergebnis:** Die IBM Maximo Application Suite gewinnt, aber knapp. Zwischen Maximo (8,7) und MindSphere (8,3) liegen nur 0,4 Punkte. Maximo punktet bei Prozessoptimierung, Ersatzteilmanagement, SAP-Integration und Skalierbarkeit. Es verliert bei Benutzerfreundlichkeit und Kosten.

**Ehrliche Einschränkung:** Die Bewertungen beruhen auf Herstellerangaben und allgemeinem Wissen, nicht auf Tests oder Proof of Concepts. Schon kleine Änderungen an Gewichten oder Noten könnten die Reihenfolge der ersten beiden Plätze drehen. In einem echten Projekt würde man eine Sensitivitätsanalyse machen und beide Kandidaten in einer Pilotphase prüfen.

## Schritt 5: Was kostet das?

Für Maximo haben wir die Standard-Lizenz mit dem Preisrechner von IBM abgeschätzt (Stand Juni 2024, [3]):

- Basis (5 gleichzeitige Nutzer, 5 autorisierte Nutzer, 1.000 Zustandsbewertungen pro Stunde): 8.282,55 € pro Monat
- 15 weitere gleichzeitige Nutzer à ca. 267 €: 4.005 €
- 145 weitere autorisierte Nutzer à ca. 79 €: 11.455 €
- **Summe: 23.742,55 € pro Monat, rund 284.900 € pro Jahr**

Die Mengen haben wir aus den Unternehmensdaten abgeleitet: 20 % der 100 Service-Mitarbeitenden gleichzeitig online, 150 autorisierte Nutzer, und bei 500.000 Fehlermeldungen im Jahr rund 57 Zustandsbewertungen pro Stunde. Verhandelte Rabatte sind nicht berücksichtigt. Die Lizenzkosten sind außerdem nur ein Teil der Gesamtkosten, Integration, Sensorik und Schulung kommen dazu.

## Schritt 6: Einführung in sechs Monaten

| Monat | Meilenstein |
|---|---|
| 1 | Vorbereitung und Planung, Stakeholder-Abstimmung |
| 2 | Design und Konfiguration, SAP-Integration planen |
| 3 | Entwicklung und Integration, IoT-Schnittstellen, Datenmigration |
| 4 | Tests, Schulungen, Dokumentation |
| 5 | Pilotbetrieb mit ausgewählten Maschinen und Technikern |
| 6 | Rollout im gesamten Unternehmen |

Die größten Risiken sind die WLAN-Anbindung aller Maschinen, Schulung von Mitarbeitenden ohne IT-Hintergrund und die SAP-Schnittstelle. Deshalb haben wir den Pilotbetrieb vor den Rollout gelegt.

## Was ich aus der Fallstudie mitnehme

1. **Gewichte sind Politik.** Wer die Kriterien festlegt, beeinflusst das Ergebnis. Transparenz über die Herleitung ist wichtiger als die Nachkommastelle.
2. **Ein knapper Sieg ist ein Signal für eine Pilotphase**, nicht für eine Vertragsunterschrift.
3. **Der Business Case braucht die ganze Rechnung:** Lizenz, Sensorik, Integration, Schulung und Betrieb.
4. **Technik löst nur einen Teil des Problems.** Ohne neu gestaltete Serviceprozesse bringt auch der beste Digital Twin wenig.

## Quellen

1. Tao, F., Zhang, H., Liu, A., Nee, A. Y. C. (2019): Digital Twin in Industry: State-of-the-Art. IEEE Transactions on Industrial Informatics 15(4), S. 2405–2415. https://doi.org/10.1109/TII.2018.2873186
2. Johnson, J. (2023): 6 IoT architecture layers and components explained. Online-Fachartikel, wie in der Studienarbeit zitiert.
3. IBM: IBM Maximo Application Suite (Produktseite und Preisrechner), abgerufen 06.2024. Herstellerangabe, Stand der Studienarbeit.
4. GE Digital: Predix-Plattformdokumentation, wie in der Studienarbeit zitiert. Herstellerangabe.
5. Siemens: MindSphere (Whitepaper des Herstellers), wie in der Studienarbeit zitiert. Herstellerangabe.
6. Hoffmeister, W. (2000): Investitionsrechnung und Nutzwertanalyse. Berlin: Berliner Wissenschafts-Verlag.
7. Brich, K., Hasenbalg, C. (2013): Kompakt-Lexikon Wirtschaftsinformatik. Wiesbaden: Springer Gabler.

*Hinweis: Preise, Herstellerangaben und Aussagen zu Produkten geben den Stand der jeweiligen Studienarbeit wieder. Alle Links wurden zuletzt im November 2026 gesucht oder abgerufen; Quellen mit dem Vermerk "wie in der Studienarbeit zitiert" sind dort im Literaturverzeichnis nachzuschlagen.*

---


*Ich suche zum 01.03.2027 den Einstieg als Junior IT Consultant oder IT Business Analyst. Über Austausch freue ich mich: [LinkedIn](https://linkedin.com/in/bayremtrabelsi)*
