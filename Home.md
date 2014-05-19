Welcome to the sensorSim wiki!

###Bachelorarbeit – Thomas Rückert

#"Modellierung und Integration von Sensorknoten in einer Simulationsumgebung"

In drahtlosen Sensornetzwerken werden Sensorknoten eingesetzt, die unterschiedliche Aufgaben haben. Dies
ist in den meisten Fällen das Sammeln von Daten mit der vorhandenen Sensorik. Diese Daten werden zu einer
Datensenke oder zu anderen Sensorknoten übertragen. In den Sensorknoten selbst kommt neben dem eigent-
lichen Funktransceiver auch ein zusätzlicher Wake-up-Receiver zum Einsatz. Durch diesen kann der Energiever-
brauch durch Abschaltung des Haupttransceivers in den Phasen reduzieren werden, wo der Sensorknoten kei-
ne Kommunikation benötigt bzw. erwartet, aber eine Kommunikationsbereitschaft bei Bedarf schnell wieder
herstellen kann.

Um beispielsweise unterschiedliche Routingverfahren oder das Langzeitverhalten des Netzwerkes bzgl. des
Energieverbrauches testen zu können, müssen große Netzwerke mit mehreren tausend Sensorknoten simuliert
werden. Einer dieser Simulationsumgebungen ist OMNeT++. Für die drahtlosen Netzwerke soll Simulationsmo-
del MiXiM Anwendung finden.

m Rahmen dieser Arbeit soll eine Simulationsumgebung in OMNeT++ entworfen werden, sodass die verwen-
deten virtuellen Sensorknoten unterschiedliche Umweltparameter aus ihrer Umgebung aufnehmen können.
Um dies realisieren zu können, ist es notwendig, dass auch die Sensorknoten über eine entsprechende Anzahl
an verschiedenen Sensoren verfügen.

Die Bachelorarbeit soll den aktuellen Stand der Technik in diesem Bereich diskutieren und unterschiedliche
Ansatzmöglichkeiten der Realisierung aufzeigen.

Folgende Schwerpunkte sollen im Rahmen der Bachelorarbeit betrachtet werden:

* Grundlagen von
 * Simulationsumgebung OMNET++ mit MiXiM
 * Verwaltung und Bereitstellung von Umgebungs-/Umweltparametern
 * Auswertung von Simulationsdaten / Visualisierung
* Modellierung mehrerer unterschiedlicher Sensorknoten (Hosts)
 * Integration von Sensorik zur Erfassung der Umgebungsparameter
 * Betrachtung des Energiehaushaltes bei Sensornutzung
 * Modellierung und Test (Beispielanwendung auf Sensorknoten)
* Erstellung einer Simulationsumgebung
 * Nutzung von vielen und unterschiedlichen Sensorknoten
 * Modellierung, Datenvisualisierung und Test

###Supervisor
Prof. Dr. Wolfram Hardt
Technische Universität Chemnitz
Fakultät Informatik
Professur Technische Informatik
Straße der Nationen 62, Raum 1/016a
D-09111 Chemnitz
Tel: +49 371 531 - 25550
Fax: +49 371 531 - 25559
Mail: hardt@cs.tu-chemnitz.de

###Mentor
Dipl.-Inf. Mirko Lippmann
Technische Universität Chemnitz
Fakultät Informatik
Professur Technische Informatik
Straße der Nationen 62, Raum 1/022
D-09111 Chemnitz
Tel: +49 371 531 - 38646
Fax: +49 371 531 - 8 38646
Mail: mirko.lippmann@cs.tu-chemnitz.de