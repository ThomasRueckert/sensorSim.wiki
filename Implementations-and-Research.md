# Implementations and Research

## Implementation Docs

### Class Structure

![Class Overview](https://github.com/ThomasRueckert/sensorSim/raw/master/docs/class-overview-v1.png)

### Architecture Overview

![Architecture Overview](https://github.com/ThomasRueckert/sensorSim/raw/master/docs/ElementOverview.png)

### NED-Module Structure

![Class Overview](https://github.com/ThomasRueckert/sensorSim/raw/master/docs/NED-module-overview.png)

### Bisherige Sensoren und Knoten

Sensoren:
* Temperatur
* Luftdruck
* Luftfeuchtigkeit

Knoten:
* Temperatursensor
* Luftdrucksensor
* Luftfeuchtigkeitsensor
* Temperatur- und Luftfeuchtigkeitsensor

### Sensor Data Script

* generateEnvironmentData.cc-file inside the root project folder
* generates an xml-file with the given name with random values
* to compile: <pre> g++ -o generateEnvironmentData generateEnvironmentData.cc </pre>



> usage: (input filename without file extension)

<pre> generateEnvironmentData [filename1] [filename2] ... [filename n]</pre>

## Research

### Mobility for the Nodes:

* class Move.h: http://mixim.sourceforge.net/doc-2.1/MiXiM/doc/doxy/a00133.html
* MiXiM example: WSNRouting
* MiXim/src/inet_stub/mobility/*