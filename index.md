---
title: Parallele Programmierung und Grid Computing
---

# Parallele Programmierung und Grid Computing

*Lena Oden, Jörg Keller, Klaus Nölp, Elena Tikhonova*

## Vorwort

Moderne Rechner sind parallele Rechner.
Ob Smartphone, Laptop oder Hochleistungscluster — überall arbeiten heute mehrere Prozessorkerne gleichzeitig.
Doch diese Hardware nutzt sich nicht von allein: Ein seriell geschriebenes Programm läuft auf 64 Kernen nicht schneller als auf einem.
Die Fähigkeit, parallele Hardware effizient zu programmieren, ist daher zu einer Kernkompetenz in der Informatik geworden.

Dieser Kurs führt in die Grundlagen des parallelen Programmierens ein.
Er richtet sich an Studierende, die bereits Erfahrung mit imperativer Programmierung (insbesondere C) und grundlegenden Konzepten der Rechnerarchitektur mitbringen.
Kenntnisse in Betriebssystemkonzepten wie Prozessen und Threads sind hilfreich, aber nicht vorausgesetzt.

**Aufbau des Kurses**

Der Kurs gliedert sich in sieben Kapitel:

**Kapitel 1 – Grundlagen**
: legt das konzeptionelle Fundament: Was bedeutet Parallelität, warum ist sie unverzichtbar geworden ("The Free Lunch is Over"), und wie bewertet man parallele Programme quantitativ? Zentrale Maße sind Speedup, Effizienz und das Prozessor-Zeit-Produkt; zentrale Gesetze sind Amdahls Gesetz und Gustafsons Gesetz.

**Kapitel 2 – Ansätze zur Parallelisierung und Modelle**
: stellt drei grundlegende Parallelisierungsmuster vor — Pipelining, Datenparallelität und Task-Graphen — und führt theoretische Maschinenmodelle ein: das PRAM-Modell für Shared-Memory-Systeme und Verbindungsnetzwerke (Ring, Gitter, Torus, Hyperwürfel) für verteilte Systeme.

**Kapitel 3 – Parallele Programmierung mit gemeinsamem Speicher: OpenMP**
: behandelt das verbreitetste Werkzeug für Shared-Memory-Parallelität.

**Kapitel 4 – Parallele Programmierung mit verteiltem Speicher: MPI**
: führt das *Message Passing Interface* ein, den Standard für Cluster-Programmierung.

**Kapitel 5 – Parallele Numerische Programmierung**
: vertieft die Anwendung von OpenMP und MPI an konkreten numerischen Problemen.

**Kapitel 6 & 7 – Big Data: MapReduce, Hadoop und Spark**
: verlässt die klassische parallele Programmierung und wendet sich der Verarbeitung großer Datenmengen zu.

## Inhaltsverzeichnis

```{tableofcontents}
```
