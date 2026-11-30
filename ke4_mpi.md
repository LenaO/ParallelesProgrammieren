# Paralleles Programmieren mit verteiltem Speicher: Message Passing

In diesem Abschnitt des Kurses soll es um paralleles Programmieren mit dem Versenden von Nachrichten (*Message Passing*) gehen.

:::{admonition} Lernziele
Nach dem Durcharbeiten dieses Kapitels sollten Sie in der Lage sein:
- die Grundprinzipien des Message-Passing-Modells und seinen Unterschied zu thread-parallellem Programmieren mit gemeinsamem Speicher zu erklären,
- ein einfaches MPI-Programm zu schreiben, zu kompilieren und auszuführen,
- die wichtigsten MPI-Funktionen für Punkt-zu-Punkt-Kommunikation (`MPI_Send`, `MPI_Recv`, `MPI_Sendrecv`) korrekt einzusetzen,
- blockierende und nicht-blockierende Kommunikation zu unterscheiden und gezielt anzuwenden,
- Deadlocks in MPI-Programmen zu erkennen und zu vermeiden,
- eingehende Nachrichten mit `MPI_Probe` zu inspizieren, bevor sie empfangen werden,
- kollektive Operationen wie Broadcast, Scatter, Gather und Reduce zu verwenden,
- die Laufzeit von MPI-Programmen mit `MPI_Wtime` korrekt zu messen,
- Kommunikatoren zu erstellen und sinnvoll einzusetzen.
:::

Da MPI (Message Passing Interface) der de-facto Standard für paralleles Programmieren mit Message Passing ist, wird dieser Kursabschnitt insbesondere eine Einführung in die Programmierung mit MPI geben und wichtige Beispiele anhand von MPI verdeutlichen.
Zunächst werden wir aber ein paar generelle Prinzipien des Message Passing erläutern.
Im Anschluss daran werden wir die Grundlagen von MPI diskutieren und die wichtigsten Prinzipien an ein paar einfachen Beispielen verdeutlichen.
## Programmieren mit verteilten Speichern

:::{figure} Bilder/parallel_Procs.png
:figclass: margin
:label: fig:MPI:Procs

Prozess-Parallele Kommunikation
:::


:::{figure} Bilder/parallel_threads.png
:figclass: margin
:label: fig:MPI:thread

Thread-Parallele Kommunikation
:::

Der wichtigste Unterschied von parallelem Programmieren mit Message Passing zu Thread-Parallelen Modellen wie OpenMP ist in Abbildung {ref}`fig:MPI:Procs` und {ref}`fig:MPI:thread` dargestellt.
Bei Message Passing geht man von parallelen *Prozessen* (und nicht Threads) aus, die auf *verteilten* oder auch *getrennten* Speicherbereichen arbeiten.
Man spricht auch von *prozess-parallelen* Programmen.
Ob diese Prozesse auf demselben Computer (Knoten) eines Clusters oder auf verschiedenen Computern ausführt werden, ist dabei erst einmal egal.
Wichtig ist nur, dass die einzelnen Prozesse keinen gemeinsamen Adressraum haben und somit nicht einfach auf gemeinsame Daten zugreifen können.
Somit können sie auch nicht über diese gemeinsamen Datenstrukturen kommunizieren.
[^1]

Das bedeutet in der Regel auch, dass die Daten, auf welchen das parallele Programm arbeiten soll, zwischen den Prozessen aufgeteilt werden müssen und nicht jeder Prozess Zugriff auf alle Daten hat.
In einigen Fällen kann man zwar die benötigten Daten replizieren, allerdings verbraucht dies sehr viel Speicher, was sehr schnell zum Flaschenhals wird, da die Datenstrukturen nicht mehr auf Speicher eines Rechners passen.
Viele Programme, die auf Hochleistungsrechnern ausgeführt werden, haben einen so großen Speicherbedarf, dass die Daten nicht in den DRAM-Speicher eines einzelnen Computerknotens passen.
Aus diesem Grund werden bei Prozess-Parallelen Programmen die Daten zwischen den Prozessen verteilt und jeder Prozess arbeitet auf seinem Teil der Daten.

Allerdings erfordert eine solche Aufteilung der Daten häufig einen gewissen Austausch von Daten während der Berechnung.
Als Beispiel betrachten wir dazu einmal eine Wetter-Simulation, die genutzt wird, um z. B.
Vorhersagen für das kommende Wetter zu machen.
Vereinfacht kann man dazu die Atmosphäre in etwa gleich große Würfel aufteilen, in denen dann in mehreren Zeitschritten die Entwicklung bestimmter Eigenschaften, wie Druck, Temperatur oder Luftfeuchtigkeit, mit gegebenen Startbedingungen berechnet werden.
Diese Würfel werden auf die verschiedenen Prozesse eines parallelen Rechners verteilt.
Um jedoch die Werte eines neuen Zeitschrittes zu berechnen, braucht man oft auch die Daten der Nachbar-Würfel.
Wenn diese auf einem anderen Prozess berechnet werden, müssen diese Daten in jedem Zeitschritt zwischen den Prozessen ausgetauscht werden.

Zu diesem Zweck braucht man Message-Passing-Schnittstellen.
Diese bieten Routinen zum Austausch von Prozessen mit getrennten Speicherbereichen an.


Verwendet man Message Passing, muss jede Kommunikation immer explizit sein.
Das heißt, alle Daten, die ausgetauscht werden, müssen explizit versendet (`send`) und empfangen (`recv`) werden.
Im Vergleich zur Kommunikation über geteilten Speicher hat dies ein paar Vor- und Nachteile: Die Gefahr von Race Conditions ist geringer, da jeder Prozess nur auf seine eigenen Daten zugreifen kann.
Jede Kommunikation erfordert aber auch eine explizite Synchronisation zwischen den beteiligten Prozessen.
Dies ist zum einen ein Vorteil, da wir immer genau wissen, wann im Programmablauf eine Kommunikation bzw.
ein Datenaustausch stattfindet.
Das kann aber auch ein Nachteil sein, da es dazu führen kann, dass ein schneller auf einen langsamen Prozess warten muss.
Außerdem erhöht dies die Gefahr von Deadlocks, wie wir später an einigen Beispielen erläutern werden.

Im Folgenden werden, am Beispiel von MPI, die wichtigsten Prinzipien des Prozess-parallelen Programmierens beschrieben, so wie bestimmte Schwierigkeiten erläutert und wie diese im Standard gelöst werden.
## MPI
Nach einer kurzen Einführung in die Ziele und Geschichte von MPI wird es um die wichtigsten Befehle gehen, die man braucht, um ein paralleles MPI Programm zu schreiben.
An Programmierbeispielen mit MPI sollen die wichtigsten Prinzipien erläutert werden.

### Ziele von MPI
Bei MPI handelt es sich um ein paralleles Programmiermodell für parallele Prozesse mit einem getrennten Adressraum.
Ganz grob gesagt beschreibt *der MPI Standard* verschiedene Funktionen, wie Daten aus dem Adressraum eines Prozesses in den Adressraum eines anderen Prozesses gesendet und dort empfangen werden können.
Ob diese Prozesse nun auf dem selben Knoten eines Clusters oder auf verschiedene Knoten liegen ist dabei MPI erst einmal egal, wichtig ist nur, dass die einzelnen Prozesse keinen gemeinsamen Adressraum haben und somit nicht einfach auf gemeinsame Daten zugreifen können.

Der MPI-Standard ist nur eine Spezifikation, aber keine Implementierung.
Es gibt daher verschiedene Implementierungen dieses Standards.
Die wichtigsten beiden sind OpenMPI[^5] und MPICH[^6].
Die meisten anderen MPI-Implementierungen basieren auf einer dieser beiden Implementierungen und setzen dabei vor allem eigene, hardwarespezifische Optimierungen um.
Wichtige Beispiele sind hier IntelMPI[^7], das besonders auf Intel Produkte optimiert ist oder MVAPICH[^8], welches für das Infiniband Netzwerk spezialisiert ist.

MPI ist keine neue Programmiersprache oder Erweiterung einer Programmiersprache, sondern eine Bibliotheksschnittelle, die verschiedene Funktionen für die Kommunikation zwischen Prozessen definiert.

Die Sprach-Bindings für C und Fortran sind Teil des MPI-Standards.
Es gibt jedoch auch für andere Programmiersprachen wie Java oder Python Bibliotheken, welche den Standard oder Teile davon, umsetzen. Bei mpi4py handelt es sich dabei jedoch um einen Wrapper um die C-MPI Schnittstelle.

Der Standard wird in einem offenen Prozess durch eine Gemeinschaft von Hardware-Anbietern, MPI-Entwicklern und Anwendern festgelegt und laufend überarbeitet.

### Die Geschichte von MPI
Die Anfänge von MPI gehen zurück auf einen Workshop zum Thema *„Standards for Message Passing in a Distributed Memory Environment*" im April 1992 in Williamsburg, Virginia.
Bis zu diesem Zeitpunkt gab es viele verschiedene Bibliotheken und Standards, welche eine Programmierumgebung für Systeme mit verteiltem Speicher implementierten.

Das Ziel des Workshops war es dabei nicht, einen dieser Standards zu übernehmen, sondern die besten Ideen in einem neuen Standard zu vereinen.

Ein erster Entwurf, bekannt als MPI-1, wurde von Dongarra, Hempel, Hey und Walker im November 1992 vorgelegt, und eine überarbeitete Version wurde im Februar 1993 abgeschlossen.
MPI-1 verkörpert die wichtigsten Merkmale, die auf dem Workshop in Williamsburg identifiziert wurden.

Da MPI-1 in erster Linie dazu gedacht war, die Diskussion zu fördern und "den Ball ins Rollen zu bringen", konzentrierte man sich hauptsächlich auf Punkt-zu-Punkt Kommunikation (im wesentlichen `Send` und `Recv`, auf das wir als nächsten eingehen).
MPI-1 brachte eine Reihe wichtiger Standardisierungen auf den Weg, enthielt aber weder kollektive Kommunikationsroutinen noch Thread-Sicherheit[^2].

Im November 1992 fand in Minneapolis eine Sitzung der MPI Arbeitsgruppe statt, auf welcher beschlossen wurde, den Normungsprozess auf eine formalere Grundlage zu stellen und so den Standardisierungsprozess zu optimieren.
Regelmäßige Treffen und ein reger E-Mail-Austausch bildeten daraufhin die Grundlage für das MPI-Forum, welches bis heute besteht und allen Mitgliedern der High Performance Computing Community offensteht.
Nach intensiver Arbeit im Jahre 1993 wurde der Standard schließlich auf der Supercomputing Conference im November 1993 vorgestellt.

In den folgenden Jahren wurde der Standard erfolgreich weiterentwickelt.
Neben den klassischen Punkt-zu-Punkt-Operationen definiert der Standard heute eine Vielzahl von kollektiven Operationen (blockierend und nicht blockierend) auf die wir später eingehen werden, einseitige Kommunikationsoperationen und Unterstützung für kollektive IO-Operationen, welche jedoch nicht Teil dieses Kurses sind.

Der derzeit (September 2025) aktuelle Standard ist MPI 5.0. Die größte und wichtigste Änderung im Vergleich zum Vorgänger, MPI 4.1, ist die Definition einer ABI-Kompatibilität, welche die Verwendung von MPI Applikationen mit unterschiedlichen Implementierungen ohne Neu-Kompilierung ermöglichen soll

Aus den Diskussionen in den Arbeitsgruppen ergeben sich die Neuerungen, die in den Standard einfließen sollen.

In den folgenden Abschnitten wollen wir auf die wichtigsten Funktionen von MPI eingehen.
Da der Standard derzeit über 1100 Seiten hat, kann hier nur ein kurzer Einblick in die MPI-Welt gegeben werden.

### Die MPI-Laufzeitumgebung

Bevor wir uns die MPI-API ansehen, wollen wir uns zunächst mit der MPI Runtime (Laufzeitumgebung) und ihrer Aufgabe beschäftigen.

Einer der wichtigsten Teile eines MPI-Programmes beginnt nämlich schon vor dem Start des eigentlichen Programms im Hintergrund.
Stellen Sie sich vor, Sie wollen ein Programm mit mehreren Tausend parallelen Prozessen starten.
Da man dies nur schwer per Hand machen kann, wird diese Aufgabe von der MPI-Laufzeitumgebung übernommen.
Der Benutzer startet dazu ein Programm, welches in der Regel `mpirun` oder `mpiexec` heißt.
Diesem Programm wird als Parameter (unter anderem) die Anzahl der Prozesse übergeben.
Ein weiterer Parameter ist dann das Programm, welches parallel ausgeführt werden soll.
Dies funktioniert häufig nicht nur mit MPI-Programmen, sondern in der Regel auch mit nicht parallelen Programmen, die dann einfach n-mal ausgeführt werden.


```{code-block} c
:label: lst:MPI:mpirun
:caption: Starten von Programmen mit {\texttt mpirun}
mpirun -n 4 hostname
```


In dem Beispiel in Quelltext {ref}`lst:MPI:mpirun` wird zum Beispiel das Programm `hostname` viermal parallel ausführt.
Soll das Programm auf mehreren Recheneinheiten, also unterschiedlichen Rechensystemen (zum Beispiel parallelen Rechnern) ausgeführt werden, wird dazu häufig noch ein sogenanntes *hostfile* oder eine Liste von `hosts`, in dem die Namen der Rechner stehen, gebraucht, auf welchen die Programme ausgeführt werden sollen.

Der Anwender oder die Anwenderin kann damit genau spezifizieren, wie viele Prozesse pro Recheneinheit starten sollen und wie diese Prozesse parametrisiert sind.

Wenn man auf großen, parallelen Supercomputern arbeitet, haben diese in der Regel ein sogenanntes Batch-System, welches einem parallelen Prozess Rechen-Ressourcen zuweist (z.B.
SLURM oder Torque).
Dieses System arbeitet häufig mit der MPI-Laufzeit zusammen.
Das bedeutet, dass die MPI-Laufzeitumgebung die Informationen darüber, wie viele Prozesse wo gestartet werden, von dem Batch-System des Clusters erhält.

Wie diese Prozesse gestartet werden, hängt von der MPI-Imp\-lement\-ierung und auch der Konfiguration ab.
Einige Systeme verwenden zum Beispiel eine ssh-Verbindung, um die Prozesse auf anderen Knoten zu starten, andere einen Demon, welcher auf jedem Knoten gestartet werden muss, um MPI-Prozesse zu starten.
Diese Details können Sie jedoch für den Augenblick ignorieren, da sie vor allem für Administratoren und die Entwicklerinnen und Entwickler der MPI-Implementierungen wichtig sind.

Wichtig ist zu wissen, dass die MPI-Laufzeitumgebung dafür sorgt, dass mehrere parallele Prozesse auf einem Rechner oder auf mehreren Rechnern gestartet werden.

### MPI-Initialisierung
Auch wenn man mit `mpirun` oder `mpiexec` ein einfaches Programm parallel mehrfach starten kann, haben wir damit noch kein paralleles Programm.
In dem Beispiel oben wird einfach viermal das Programm `hostname` ausgeführt, ohne dass die einzelnen Instanzen des Programms voneinander wissen oder miteinander kommunizieren können.

Bei einem parallelen MPI-Programm wissen die einzelnen Prozesse jedoch voneinander und können miteinander kommunizieren.
Um die MPI-API nutzen zu können, muss in dem Quelltext eines parallelen Programms zunächst einmal die Datei *"mpi.h"* eingebunden werden.


```{code-block} c
:caption: MPI_Init und MPI_Finalize
int MPI_Init(int *argc, char ***argv)
void MPI_Finalize()
```

Jedes MPI-Programm beginnt mit dem Befehl `MPI_Init` und endet mit einem Aufruf von `MPI_Finalize`.
Der MPI Standard sagt wenig darüber aus, was vor einem `MPI_Init` und nach einem `MPI_Finalize` ausgeführt werden kann, MPI–Befehle können aber nur zwischen diesen Befehlen ausgeführt werden.
Man sollte sich hier an die Regel *So wenig wie möglich* halten.
Der erste Befehl eines MPI-Programms sollte immer `MPI_Init` und der letzte `MPI_Finalize` sein.

`MPI_Init` bekommt die Zeiger auf die beiden Parameter `argc` (Anzahl der Parameter) und `argv` (Liste der Parameter) der Funktion `main()` übergeben.
In der Regel sind diese Parameter gleich NULL, oder aber die Kommandozeilenparameter, mit welchen das Programm selbst aufgerufen wird.

Wie der Name bereits sagt, initialisiert die Funktion `MPI_Init` ein MPI-Programm.
Intern bedeutet dies, dass die Kommunikationsstruktur aufgebaut wird und die Prozesse intern schon erste Informationen austauschen, um später miteinander kommunizieren zu können.
Die Laufzeitumgebung alloziert außerdem Speicher für Kommunikationspuffer und andere Meta-Strukturen, die später für die Kommunikation benötigt werden.
Je nach Anzahl der parallelen Prozesse kann diese Routine daher relativ lange dauern,  was aber erst bei mehreren tausend Prozessen ins Gewicht fällt.

### MPI-Kommunikatoren
Damit Prozesse miteinander kommunizieren können, müssen sie Möglichkeiten haben, sich gegenseitig anzusprechen.
Jeder Kommunikationsaufruf in MPI wird über einen sogenannten *Kommunikator* geregelt.
Ein Kommunikator beschreibt eine Gruppe von Prozessen, die miteinander kommunizieren können.

Innerhalb eines Kommunikators hat jeder Prozess einen eindeutigen Rang, beginnend bei $0$.
Mit dem Befehl `MPI_Comm_rank` kann dieser Rang abgefragt werden, mit dem Befehl `MPI_Comm_size` kann die Anzahl der Prozesse innerhalb des Kommunikators abfragt werden.


```{code-block} c
:caption: MPI_Comm_rank und MPI_Comm_size
MPI_Comm_rank(MPI_Comm comm, int *rank)
MPI_Comm_size(MPI_Comm comm, int* size)
```


Nachdem man MPI initialisiert hat, gibt es zunächst zwei Kommunikatoren: `MPI_COMM_WORLD` und `MPI_COMM_SELF`.

In `MPI_COMM_WORLD` sind alle Prozesse enthalten, mit denen das MPI-Programm gestartet wurde, in `MPI_COMM_SELF` jeweils nur der Prozess selbst. Später werden wir noch einmal genauer auf Kommunikatoren eingehen, fürs erste verwenden wir erst einmal immer `MPI_COMM_WORLD`.

Ein erstes, einfaches MPI Programm ist in Quelltext {ref}`lst:MPI:Helloworld` dargestellt.


```{code-block} c
:label: lst:MPI:Helloworld
:caption: Einfaches MPI-Programm
#include <mpi.h>
#include <stdio.h>
int main(int argc, void **argv) {
  int rank;
  int world_size;
  MPI_Init(&argc, (char***)&argv);
  MPI_Comm_size(MPI_COMM_WORLD, &world_size);
  MPI_Comm_rank(MPI_COMM_WORLD, &rank);
  printf("Hello, I am %d of %d processes\n", rank, world_size);
  MPI_Finalize();
  return 0;
}
```


Wenn man dieses Programm nun mit zwei Prozessen aufruft, sieht die Ausgabe wie in Quelltext {ref}`lst:MPI:out1` aus.


```{code-block} c
:label: lst:MPI:out1
:caption: Ausgabe des einfachen MPI-Programms
Hello, I am 0 of 2 processes
Hello, I am 1 of 2 processes
```


### Warum benutzt man Kommunikatoren?
Wenn man neu in MPI ist, fragt man sich häufig, was der Sinn von Kommunikatoren ist.
Einer der vielleicht offensichtlichen Gründe ist, um später kleinere Gruppen von Prozessen zusammenzufassen, die vielleicht auf einem Knoten arbeiten, oder ein bestimmtes Teilproblem gemeinsam bearbeiten.
Ein anderer, wichtiger Grund ist allerdings die Trennung von Anliegen (*engl.
Separation of concerns*).
Möchten Sie zum Beispiel eine Bibliothek schreiben, die intern auch MPI verwendet, sollte diese Bibliothek einen anderen Kommunikator als `MPI_COMM_WORLD` verwenden, da sonst die einzelnen Kommunikationsaufrufe aus der Bibliothek und aus dem eigentlichen Programm in einen Konflikt geraten würden. Innerhalb eines Kommunikators werden die Kommunikationsaufrufe in der Reihenfolge bearbeitet, in der sie aufgerufen werden.  *Versteckte* Operationen in Bibliotheken wären da eine Quelle von Deadlocks.


### Einschub: Kompilieren von MPI-Programmen
Auch wenn MPI keine eigene Programmiersprache ist, werden MPI-Programme in der Regel mit dem Befehl `mpicc` oder `mpic++` kompiliert (für C bzw.
C++ Programme).
Ein Beispiel ist unten dargestellt.


```{code-block} c
:caption: Kompilieren des Beispiel Programmes
mpicc -o mein_mpi_programm mein_mpi_programm.c
```


Allerdings ruft dieser Befehl in der Regel keinen eigenen Compiler auf, sondern nur einen Wrapper[^3] um einen anderen Compiler herum (z.B. gcc) der automatisch alle wichtigen Pfade und Umgebungsvariablen setzt, damit ein MPI-Programm gebaut werden kann.


## Senden und Empfangen

```{code-block} c
:caption: MPI_Send
MPI_Send(const void* buffer,
    int count,
    MPI_Datatype datatype,
    int destination,
    int tag,
    MPI_Comm communicator
)
```

Nachdem wir nun die Grundlagen, die zur Initialisierung eines MPI-Programms benötigt werden, kennengelernt haben, kommen wir nun zu den wichtigsten Befehlen in MPI: Senden und Empfangen, bzw.
`MPI_Send` und `MPI_Recv`.
Wir beschäftigen uns zunächst mit dem MPI-Send-Befehl.

Der Send-Befehl bekommt als erstes Argument einen Zeiger auf den Puffer, in dem die Daten, die versendet werden, lokal gespeichert sind.
Der nächste Parameter gibt die Anzahl der zu sendenden Elemente an.
Es ist dabei wichtig sicherzustellen, dass die Daten, die gesendet werden sollen, hintereinander im Speicher liegen, da MPI intern Daten als *Speicherbereiche* und nicht als Variablen betrachtet.
Das nächste Argument gibt den Datentyp an.
MPI definiert die wichtigsten Datentypen wie int (`MPI_INT`) oder double Werte (`MPI_DOUBLE`).
Eine Übersicht der wichtigsten Datentypen ist in Tabelle {ref}`tab:MPI:Datatypes` dargestellt.
Darüber hinaus erlaubt es MPI auch eigene Datentypen zu definieren (die auch nicht zusammenhängend sein müssen), worauf wir in diesem Kurs jedoch nicht genauer eingehen.

Die absolute Menge Daten, die gesendet wird, berechnet sich also aus der Anzahl der Elemente (`count`) und dem Datentyp: `count * sizeof(datatype)`.  Dieser Daten müssen in einen zusammenhängenden Speicherbereich, auf den der Zeiger (erstes Argument) zeigt, liegen.


(tab:MPI:Datatypes)=
**MPI Datatypes**


| MPI-Typ | Type |
| --- | --- |
| MPI_BYTE | Byte |
| MPI_CHAR | character |
| MPI_INT | int |
| MPI_LONG | long |
| MPI_LONG_LONG | long long |
| MPI_FLOAT | float |
| MPI_DOUBLE | double |


Der nächste Parameter, `destination` gibt den Rang des Prozesses an (innerhalb des Kommunikators), an welchen die Daten gesendet werden sollen.

Der nächste Parameter ist der `tag`.
Der `tag` kann genutzt werden, um Nachrichten bestimmter Art zu markieren, zum Beispiel um Kontroll-Nachrichten von Daten-Nachrichten zu unterscheiden.
Der letzte Parameter ist der Kommunikator, über welchen diese Kommunikation stattfindet. Dieser ist sehr wichtig, da der Rang eines Prozesses nur innerhalb eines Kommunikators Gültigkeit besitzt.


```{code-block} c
:caption: MPI_Recv
MPI_Recv(void* buffer,
    int count,
    MPI_Datatype datatype,
    int source,
    int tag,
    MPI_Comm communicator,
    MPI_Status* status
)
```

Nun schauen wir uns das Gegenstück, den Empfangsbefehl `MPI_Recv` an.
Auch dieser Befehl bekommt zuerst einen Zeiger übergeben, in diesem Fall die Adresse zu dem Puffer, in dem die empfangene Nachricht gespeichert werden soll.
Der Puffer muss eine ausreichende Größe haben, um die Nachricht vollständig empfangen zu können, er kann natürlich auch größer sein.

Die nächsten beiden Parameter sind `count` und `datatype`, welche die gleiche Bedeutung wie bei `MPI_Send` haben.
Hier gibt es jedoch zwei wichtige Dinge zu beachten:
1. Mit `count` und `datatype` wird die *maximale*
   Größe der Daten berechnet, welche der Empfänger in dem angegebenen Puffer empfangen kann.
   Das bedeutet, dass auch kleinere Pakete problemlos empfangen werden können.
2. Die Datentypen bei `Send` und `Recv` sollten übereinstimmen, das heißt, man sollte den Datentypen empfangen, welcher gesendet wird.
   Eine Ausnahme ist hier der Datentyp `MPI_BYTE`, welcher mit allen Datentypen zusammen genutzt werden kann und einfach nur einen Byte-Stream erwartet.

Der nächste Parameter ist der *Rang* des Quell-Prozesses, von welchem die Daten empfangen werden sollen.

Hier bietet MPI, neben der Angabe des Rangs des sendenden Prozesses, als Alternative einen sogenannten Wildcard `MPI_ANY_SOURCE` an, mit dem der Recv-Befehl von *jedem* Prozess aus dem angegebenen Kommunikator Daten empfangen kann.
Der nächste Parameter gibt den `tag` für das Empfangen der Daten an.
Um eine Nachricht zu empfangen, müssen Sender- und Empfänger-`tag` übereinstimmen.
Auch hier gibt es wieder einen Wildcard-Parameter `MPI_ANY_TAG` mit dem es möglich ist, eine Nachricht mit einem beliebigen `tag` zu empfangen.
Aus Performance-Gründen sollte man diese Wildcards, wenn sie nicht für den Ablauf des Programms gebraucht werden, nicht verwenden.

Der letzte Parameter für `MPI_Recv` ist der Status (`MPI_Status`).

```{code-block} c
:caption: MPI_Get_count
int MPI_Get_count(
  const MPI_Status *status,
  MPI_Datatype datatype,
  int *count
)
```


Wie wir  gesehen haben, gibt es für den `MPI_Recv`-Befehl eine Menge von Möglichkeiten, ihn so zu modifizieren, dass bestimmte Dinge nicht bekannt sind, bevor die Nachricht empfangen wurde, zum Beispiel die tatsächliche Größe der Nachricht, der Empfänger oder der `Tag` der Nachricht, wenn Wildcards verwendet wurden.
Folgende Dinge kann man daher über den Status abfragen:

1. Die Anzahl der empfangenen Daten.
   Mit dem Befehl `MPI_Get_count` kann man abfragen, wie viele Elemente empfangen wurden.
2. Die Quelle der Daten, also den Rang des Senders bekommt man mit `status.MPI_SOURCE`
3. Den `tag` der Nachricht erhält man mit `status.MPI_TAG`
4. Wenn es einen Fehler gab, steht dieser in `status.MPI_ERROR`. Der Wert dieses Elements ist in der Regel `MPI_SUCCESS`, also kein Fehler.
   Ein häufiger Fehler ist jedoch `MPI_ERR_TRUNCATED`.
   Dieser Fehler bedeutet, dass die gesendete Nachricht länger war als die Nachricht, die mit dem Empfangs-Befehl empfangen werden konnte.
   In diesem Fall ist die gesendete Nachricht abgeschnitten.

Wenn man genau weiß, von welchem Prozess man mit welchem `Tag` wie viele Daten empfangen werden, kann man zur Optimierung der Performance auch die Wildcard `MPI_STATUS_IGNORE` verwenden.[^4]

Der Quelltext {ref}`lst:MPI:pingpong` zeigt ein einfaches Beispiel-Programm mit zwei Prozessen, in welchem der Prozess $0$ zunächst Daten zu Prozess $1$ schickt, welche dieser auch direkt empfängt.
Dann addiert Prozess $1$ zu dem empfangenen Wert eins dazu und sendet das Ergebnis zurück an Prozess $0$.
Dieser überprüft, ob er das erwartete Ergebnis empfangen hat.


```{code-block} c
:label: lst:MPI:pingpong
:caption: MPI Programm mit MPI_Send und MPI_Recv
#include <mpi.h>
int main(int *argc, void **argv) {
  int rank, tmp, result;
  MPI_Init(&argc, (char***)&argv);
  MPI_Comm_rank(MPI_COMM_WORLD, &rank);
  if (rank == 0) {
    tmp = 1234;
    MPI_Send((void *)&tmp, 1, MPI_INT, 1, 15, MPI_COMM_WORLD);
    MPI_Recv((void *)&tmp, 1, MPI_INT, 1, 16, MPI_COMM_WORLD,
             MPI_STATUS_IGNORE);
    if (tmp != 1235)
      result = -3;
  } else { // rank == 1
    tmp = 0;
    MPI_Recv((void *)&tmp, 1, MPI_INT, 0, 15, MPI_COMM_WORLD,
             MPI_STATUS_IGNORE);
    tmp++;
    MPI_Send((void *)&tmp, 1, MPI_INT, 0, 16, MPI_COMM_WORLD);
    result = 0;
  }
  MPI_Finalize();
  return result;
}
```


Dieses Programm kann in dieser Form jedoch nur mit genau zwei Prozessen ausgeführt werden.
Wenn wir mehr Prozesse starten würden, würden alle außer Prozess $0$ den zweiten Teil des Programms ausführen und auf Daten von Prozess $0$ warten.
Da dieser jedoch nur an Prozess $1$ sendet, würden alle anderen Prozesse * verhungern *, da sie keine Daten bekommen. Sie würden in diesem Fall in dem Empfangsbefehl so lange blockieren, bis man das Programm von außen abbricht.


```{code-block} c
:label: lst:MPI:wildcard
:caption: MPI Programm mit Wildcard und MPI_Status
#include <stdio.h>
#include <mpi.h>
#include <stdlib.h>
#define Nmax 1024
int main(int argc, void **argv) {
  int rank, nprocs;


  MPI_Init(&argc, (char***)&argv);
  MPI_Comm_rank(MPI_COMM_WORLD, &rank);
  MPI_Comm_size(MPI_COMM_WORLD, &nprocs);
  srand(rank);
  if (rank == 0) {
    int *recv_buf = (int*)malloc(nprocs*sizeof(int)*Nmax);
    MPI_Status status;
    int *current = recv_buf;
    int total_data = 0;
    for (int i = 1; i< nprocs; i++) {
        MPI_Recv((void *)current, Nmax, MPI_INT, MPI_ANY_SOURCE, 16, MPI_COMM_WORLD, &status);
        int count;
        MPI_Get_count(&status,MPI_INT, &count);
        printf("I got %d ints from %d \n", count, status.MPI_SOURCE);
        current+=count;
        total_data += count;
    }
    printf("In total I got %d ints \n", total_data);
    free(recv_buf);

  } else { // rank !=0
    int n = rand()%Nmax;
    int *data = (int*) malloc(sizeof(int)*n);
    for(int i = 0; i<n; i++) data[i] = rand()%n;
    MPI_Send((void *)&data, n, MPI_INT, 0, 16, MPI_COMM_WORLD);
    free(data);
  }
  MPI_Finalize();
  return 0;
}
```


Das in Quelltext {ref}`lst:MPI:wildcard` gezeigte Programm demonstriert die Verwendung des Wildcards `MPI_ANY_SOURCE` sowie die Verwendung des Status. In diesem Beispiel empfängt Prozess 0 Daten von einem beliebigen anderen Prozess, bis er Daten von allen Prozessen erhalten hat. Die Daten sind maximal `nMax` Integer groß, können aber auch kleiner sein. Prozess 0 fragt die tatsächliche Größe ab.


### Blockierende und gepufferte Kommunikation
Bevor wir uns ein etwas komplizierteres Beispiel mit MPI ansehen, ist es wichtig, noch ein paar Aspekte zur Synchronisation zwischen den Prozessen und zu dem Thema, wann die Nachrichten verschickt werden, zu diskutieren.

Außerdem wollen wir dabei auch die Gefahr von Deadlocks weiter analysieren.
Sehen wir uns dazu folgenden Ausschnitt aus einem Beispiel-Programm an:


```{code-block} c
:caption: MPI Programm mit einem wahrscheinlichen Deadlock
int count = 1024;
int *buf1 = (int*)malloc(sizeof(int)*count);
int *buf2 = (int*)malloc(sizeof(int)*count);
...
if (rank == 0) {
  MPI_Send(buf1, count, MPI_INT, 1, 0, MPI_COMM_WORLD);
  MPI_Recv(buf2, count, MPI_INT, 1, 1, MPI_COMM_WORLD, MPI_STATUS_IGNORE);
} else if (rank == 1) {
  MPI_Send(buf2, count, MPI_INT, 0, 1, MPI_COMM_WORLD);
  MPI_Recv(buf1, count, MPI_INT, 0, 0, MPI_COMM_WORLD, MPI_STATUS_IGNORE);
}
...
```


In diesem Beispiel senden beide Prozesse sich gegenseitig Nachrichten und empfangen die Daten danach.
In sehr vielen Fällen, jedoch nicht in allen,  wird dieses Programm zu einem Deadlock führen.
Beide Prozesse wollen gleichzeitig Daten senden.
Damit das Senden in allen Fällen erfolgreich abgeschlossen werden kann, muss auf der anderen Seite ein Empfangen aufgerufen werden.
Wenn aber beide Prozesse in dem `MPI_Send` *festhängen*, wird `MPI_Recv` niemals aufgerufen und beide Prozesse werden für immer in dem `MPI_Send` feststecken (oder bis man das Programm abbricht).

Nun ist es aber so, dass in vielen Fällen, vor allem für kleine Werte von `count` das Programm dennoch erfolgreich durchlaufen wird.

Für kleine Nachrichten verwendet MPI intern häufig ein *gepuffertes* Senden.
Das bedeutet, dass die Daten, wenn `MPI_Send` aufgerufen wird, erst in einen lokalen Puffer kopiert werden und dann  von dort aus gesendet werden.
Für den Send-Prozess bedeutet das, dass das Senden lokal beendet ist und der Puffer wieder verwendet und überschrieben werden kann.
Die `MPI_Send` Funktion kehrt also zurück, ohne dass sicher ist, dass die Daten auf der anderen Seite empfangen wurden, bzw. der Empfangsprozess überhaupt begonnen wurde. Diese Art, Daten zu senden, wird auch Eager-Protokoll genannt.

Für größere Nachrichten verwendet MPI intern jedoch häufig statt dem Eager- das Rendezvous-Protokoll, bei dem ein `MPI_Send` erst beendet werden kann, wenn ein passendes `MPI_Recv` auf der anderen Seite auch aufgerufen wurde.
In diesem Fall kommt es, wie oben beschrieben, zu einem Deadlock wie in unserem Beispiel. Wichtig ist hier zu beachten, dass `MPI_Send` in diesem Fall nicht notwendigerweise erst dann beendet ist, wenn *alle* Daten empfangen wurden, sondern nur, wenn die Gegenseite das Empfangen begonnen hat.

Wann welches Protokoll verwendet wird, ist dabei von MPI Version zu MPI Version unterschiedlich und oft sogar vom verwendeten Netzwerk abhängig. Zudem lässt es sich über Umgebungsvariablen steuern.
Aus diesem Grund sollte man Programm-Abschnitte wie oben vermeiden und davon ausgehen, dass es einen Deadlock gibt.

MPI bietet jedoch mit `MPI_Bsend` (buffered send) einen Befehl, der explizit ein gepuffertes Senden durchführt,  an. Das  Programm in Quelltext {ref}`lst:MPI:xbsend` würde also keinen Deadlock erzeugen.
Allerdings kann hier das Versenden von sehr großen Daten problematisch sein, da erst einmal der Speicher für die Puffer alloziert werden muss.


```{code-block} c
:label: lst:MPI:xbsend
:caption: Beispiel mit MPI_Bsend
int count = 256;
int *buf1 = (int*)malloc(sizeof(int)*count);
int *buf2 = (int*)malloc(sizeof(int)*count);
...
if (rank == 0) {
  MPI_Bsend(buf1, count, MPI_INT, 1, 0, MPI_COMM_WORLD);
  MPI_Recv(buf2, count, MPI_INT, 1, 1, MPI_COMM_WORLD, MPI_STATUS_IGNORE);
} else if (rank == 1) {
  MPI_Bsend(buf2, count, MPI_INT, 0, 1, MPI_COMM_WORLD);
  MPI_Recv(buf1, count, MPI_INT, 0, 0, MPI_COMM_WORLD, MPI_STATUS_IGNORE);
}
...
```


Wir haben bisher nämlich einen wichtigen Faktor ausgelassen, wenn wir `MPI_Bsend` verwenden: Die Speicherverwaltung.
MPI hat nämlich nur Speicher bis zu einer gewissen, von MPI zu MPI Implementierung unterschiedlichen,  Größe zur Verfügung, um Daten zu puffern, da sonst der Speicherverbrauch der Applikation zu groß werden könnte.
Es ist auch nicht so, dass der Speicher von MPI dynamisch alloziert wird, wenn die Operation mehr Puffer braucht, als zur Verfügung steht.

Dies würde bedeuten, dass MPI selbst darüber Buch führen müsste, ob und wie viel Speicher zusätzlich alloziert wird, und wann dieser wieder freigegeben werden kann.
Dies würde viel zusätzliche, teilweise unnötige, Arbeit bedeuten, die innerhalb von MPI vermieden werden soll.
Daher wird die Speicherverwaltung für zusätzliche Puffer der Applikation-Entwicklerin überlassen, da diese am besten weiß, wann der Speicher benötigt wird.


```{code-block} c
:caption: MPI_Buffer_attach
int MPI_Buffer_attach(
  void *buffer,
  int size
)
```

Mit der Funktion `MPI_Buffer_attach` kann weiterer Speicher zu den Puffern hinzugefügt werden, welchen MPI für `MPI_Bsend` verwenden kann.
Dabei wird ein Zeiger auf den Speicherbereich und die Größe dieses Bereichs übergeben.
Diese Größe sollte etwas größer sein, als die Daten, die verschickt werden sollen, da MPI einige weitere Metadaten mit verschickt, die zur Synchronisation benötigt werden.
Die notwendige, zusätzliche Größe für eine Nachricht kann über die Variable `MPI_BSEND_OVERHEAD` abgefragt werden.

Dabei sollte man immer insgesamt so viel Speicher bereitstellen, wie für alle ausstehenden `MPI_Bsend`-Operationen zur Verfügung stehen muss, da MPI den Speicher nicht automatisch wieder freigibt, wenn die Sende-Operation beendet wird, um ihn dann für den nächsten Befehl zu verwenden.

```{code-block} c
:caption: MPI_Buffer_detach
int MPI_Buffer_detach(
  void *buffer_addr,
  int *size
)
```

Durch das Beenden des `MPI_Bsend` Aufrufs, wird, wie bereits vorher angemerkt, die Nachricht nicht notwendigerweise zugestellt.
Daher kann keine Aussage darüber getroffen werden, ob die Daten in dem bereitgestellten Puffer wieder überschrieben werden können.


Man kann jedoch das versenden  von Nachrichten, welche einen Puffer verwenden, erzwingen, indem man `MPI_Buffer_detach` aufruft. Dieser Aufruf erzwingt, dass alle Nachrichten, welche den Puffer verwenden, zugestellt werden. Den allozierten Speicher kann man dann, mit einem erneuten Aufruf von `MPI_Buffer_attach` erneut verwenden.

In Quelltext {ref}`lst:MPI:attach` wird gezeigt, wie man die beiden Funktionen richtig verwendet.


```{code-block} c
:label: lst:MPI:attach
:caption: Beispiel mit MPI_Bsend und Puffer Nutzung
int count = 1<<21;
int *buf1 = (int*)malloc(sizeof(int)*count);
int *buf2 = (int*)malloc(sizeof(int)*count);
...
int free_size;
void *bsend_buffer = malloc(count * sizeof(int) + MPI_BSEND_OVERHEAD);
MPI_Buffer_attach(bsend_buffer, count * sizeof(int) + MPI_BSEND_OVERHEAD);

if (rank == 0) {
  MPI_Bsend(buf1, count, MPI_INT, 1, 0, MPI_COMM_WORLD);
  MPI_Recv(buf2, count, MPI_INT, 1, 1, MPI_COMM_WORLD, MPI_STATUS_IGNORE);
} else if (rank == 1) {
  MPI_Bsend(buf2, count, MPI_INT, 0, 1, MPI_COMM_WORLD);
  MPI_Recv(buf1, count, MPI_INT, 0, 0, MPI_COMM_WORLD, MPI_STATUS_IGNORE);
}
MPI_Buffer_detach(&bsend_buffer, &free_size);
...
```


Analog zum blockierenden Senden, bei dem die Fertigstellung nicht von dem Empfänger abhängt, gibt es auch den Befehl `MPI_Ssend` (synchronous send), welcher eine Synchronisation zwischen Sender und Empfänger erzwingt. Mit anderen Worten: Der `MPI_Ssend` Befehl blockiert so lange, bis auf der anderen Seite ein `MPI_Recv` aufgerufen worden ist. Die Nachricht muss allerdings noch nicht vollständig empfangen worden sein.  Das Beispiel in Quelltext {ref}`lst:MPI:ssend` würde daher für alle Nachrichtengrößen zu einem Deadlock führen.
Der Befehl kann  immer dann verwendet werden, wenn eine Synchronisation zwischen den Prozessen explizit gewünscht ist.


```{code-block} c
:label: lst:MPI:ssend
:caption: Beispiel (Deadlock) mit MPI_Ssend
int count = 256;
int *buf1 = (int*)malloc(sizeof(int)*count);
int *buf2 = (int*)malloc(sizeof(int)*count);
...
if (rank == 0) {
  MPI_Ssend(buf1, count, MPI_INT, 1, 0, MPI_COMM_WORLD);
  MPI_Recv(buf1, count, MPI_INT, 1, 1, MPI_COMM_WORLD, MPI_STATUS_IGNORE);
} else if (rank == 1) {
  MPI_Ssend(buf2, count, MPI_INT, 0, 1, MPI_COMM_WORLD);
  MPI_Recv(buf1, count, MPI_INT, 0, 0, MPI_COMM_WORLD, MPI_STATUS_IGNORE);
}
...
```


Auch mit `MPI_Bsend` lassen sich nicht alle möglichen Deadlocks auflösen. Quelltext {ref}`lst:MPI:dead` würde in jedem Fall zu einem Deadlock führen, da beide Prozesse in einem `MPI_Recv` auf Daten warten, während keiner der Prozesse zum Senden kommt, da das Empfangen nur beendet werden kann, wenn die Daten gesendet wurden.
Auch wenn solche Probleme mit 2 Prozessen sehr trivial wirken und einfach aufzulösen sind, kann es bei einer sehr großen Anzahl von Prozessen schnell zu Situationen kommen, die zu einem Deadlock führen.
Hier ist also Vorsicht geboten.

Wie solche Konflikte aufgelöst werden, zeigen wir im Abschnitt [über asynchrone Kommunikation](#sec:MPI:async).


```{code-block} c
:label: lst:MPI:dead
:caption: Beispiel für einen Deadlock mit MPI_Bsend
int count = 256;
int *buf1 = (int*)malloc(sizeof(int)*count);
int *buf2 = (int*)malloc(sizeof(int)*count);
...
if (rank == 0) {
  MPI_Recv(buf1, count, MPI_INT, 1, 1, MPI_COMM_WORLD, MPI_STATUS_IGNORE);
  MPI_Bsend(buf1, count, MPI_INT, 1, 0, MPI_COMM_WORLD);
} else if (rank == 1) {
  MPI_Recv(buf1, count, MPI_INT, 0, 0, MPI_COMM_WORLD, MPI_STATUS_IGNORE);
  MPI_Bsend(buf2, count, MPI_INT, 0, 1, MPI_COMM_WORLD);
}
...
```


:::{exercise} Selbsttestaufgabe 1
- Schreiben Sie ein Programm mit drei Prozessen.
  Prozess $0$ sendet an Prozess $1$, Prozess $1$ an Prozess $2$ und Prozess $2$ an Prozess $0$.
  Schreiben sie eine Version, welche `MPI_Bsend` verwendet und eine, die `MPI_Ssend` verwendet.
:::

### MPI_Sendrecv

```{code-block} c
:caption: MPI_Sendrecv
int MPI_Sendrecv(
  const void *sendbuf,
  int sendcount,
  MPI_Datatype sendtype,
  int dest,
  int sendtag,
  void *recvbuf,
  int recvcount,
  MPI_Datatype recvtype,
  int source,
  int recvtag,
  MPI_Comm comm,
  MPI_Status *status
)
```

Für das oben beschriebene Problem der Ring-Kommunikation bietet MPI eine elegante Alternative zu `MPI_Bsend` und nicht-blockierender Kommunikation: den Befehl `MPI_Sendrecv`.
Dieser kombiniert einen Sende- und einen Empfangsvorgang in einem einzigen Aufruf.
MPI stellt dabei intern sicher, dass kein Deadlock entsteht, selbst wenn alle Prozesse gleichzeitig senden und empfangen wollen.

Der Befehl bekommt sowohl die Parameter des Sendevorgangs (Puffer, Anzahl, Datentyp, Ziel, Tag) als auch die des Empfangsvorgangs übergeben.
Sende- und Empfangspuffer müssen dabei verschieden sein.
Datentypen und Nachrichtengrößen dürfen zwischen Senden und Empfangen abweichen.

Es gibt zudem die Variante `MPI_Sendrecv_replace`, bei der derselbe Puffer sowohl zum Senden als auch zum Empfangen verwendet wird; MPI kümmert sich intern um die notwendige Zwischenspeicherung.


:::{exercise} Selbsttestaufgabe 2
- Implementieren Sie die Ring-Kommunikation aus dem Matrix-Vektor-Beispiel unten mit `MPI_Sendrecv` anstatt `MPI_Bsend`.
:::

### MPI_Probe und MPI_Iprobe

```{code-block} c
:caption: MPI_Probe
int MPI_Probe(
  int source,
  int tag,
  MPI_Comm comm,
  MPI_Status *status
)
```


```{code-block} c
:caption: MPI_Iprobe
int MPI_Iprobe(
  int source,
  int tag,
  MPI_Comm comm,
  int *flag,
  MPI_Status *status
)
```

Manchmal ist es notwendig, eine eingehende Nachricht zu inspizieren, bevor man sie tatsächlich empfängt – zum Beispiel um die genaue Größe einer Nachricht zu kennen und den Empfangspuffer entsprechend zu allozieren.
Dafür bietet MPI den Befehl `MPI_Probe`.

`MPI_Probe` blockiert so lange, bis eine Nachricht, die zu den angegebenen Parametern (`source`, `tag`, `comm`) passt, eingetroffen ist.
Die Nachricht wird dabei jedoch noch *nicht* empfangen.
Über den zurückgegebenen `MPI_Status` kann anschließend – genau wie bei `MPI_Recv` – die tatsächliche Nachrichtengröße mit `MPI_Get_count` abgefragt werden.

Das nicht-blockierende Pendant ist `MPI_Iprobe`: Es kehrt sofort zurück und setzt das `flag` auf *wahr*, wenn eine passende Nachricht bereitsteht, andernfalls auf *falsch*.

In Quelltext {ref}`lst:MPI:probe` ist ein typisches Verwendungsmuster dargestellt: Prozess 0 empfängt eine Nachricht unbekannter Größe und alloziert den Puffer erst nach dem Probe.


```{code-block} c
:label: lst:MPI:probe
:caption: Dynamische Pufferallokation mit MPI_Probe
if (rank == 0) {
  MPI_Status status;
  int count;
  MPI_Probe(MPI_ANY_SOURCE, MPI_ANY_TAG, MPI_COMM_WORLD, &status);
  MPI_Get_count(&status, MPI_INT, &count);
  int *buf = (int *)malloc(count * sizeof(int));
  MPI_Recv(buf, count, MPI_INT, status.MPI_SOURCE, status.MPI_TAG,
           MPI_COMM_WORLD, MPI_STATUS_IGNORE);
  // ... buf verarbeiten ...
  free(buf);
}
```


## Ein einfaches Beispiel: Matrix-Vektor-Multiplikation

Wir wollen nun als Nächstes ein einfaches Beispiel ausführlich diskutieren: die Matrix-Vektor-Multiplikation, $A * b =c$.
Wir erinnern uns, dass diese für eine Matrix der Größe $(m\times n)$ und einem Vektor der Größe $n$ wie folgt definiert ist:


$$
\begin{bmatrix}
  a_{11} & a_{12} & \cdots & a_{1n} \\
  a_{21} & a_{22} & \cdots & a_{2n} \\
  \vdots & \vdots & \ddots & \vdots \\
  a_{m1} & a_{m2} & \cdots & a_{mn}
\end{bmatrix}
\cdot
\begin{bmatrix} b_1 \\ b_2 \\ \vdots \\ b_n \end{bmatrix}
=
\begin{bmatrix} c_1 \\ c_2 \\ \vdots \\ c_m \end{bmatrix}
=
\begin{bmatrix}
  \sum_{i=1}^{n} a_{1i} b_i \\
  \sum_{i=1}^{n} a_{2i} b_i \\
  \vdots \\
  \sum_{i=1}^{n} a_{mi} b_i
\end{bmatrix}
$$

Wir nehmen zur Vereinfachung erst einmal an, dass wir genau vier parallele Prozesse haben und unsere Matrix genau vier Zeilen hat, also $m=4$.
Unser Vektor $b$ hat $n$ Elemente.
Um nun diese Matrix-Vektor-Multiplikation effizient mit MPI parallelisieren zu können, müssen wir uns die folgenden Fragen stellen und beantworten:
- Welcher Prozess hat welchen Teil der Eingabedaten der Matrix $A$ und des Vektors $b$?
- Welcher Prozess berechnet welche Ausgabedaten des Vektors $c=A * b$ und welche
  Daten, die er nicht lokal gespeichert hat, benötigt er dazu?

Zunächst betrachten wir dazu einmal unsere Berechnung und das Ergebnis.
Das Ergebnis unserer Berechnung ist ein Vektor der Größe vier, mit den Elementen $c_i$ mit $i\in [0;3]$.
Jedes Element dieses Vektors ist das Skalarprodukt der i-ten Zeile der Matrix $A$ mit dem Vektor $b$.

Da für die Berechnung eines Ergebniswerts eine Zeile benötigt wird und wir genau vier Prozesse haben, scheint es sinnvoll zu sein, jedem Prozess genau eine Zeile von $A$ zu geben.
Jeder Prozess muss nun genau einen Wert $c_i$ des Ergebnis-Vektors berechnen.
Dafür braucht er von $A$ nur genau diese Zeile.

Das Problem ist nun aber der Vektor $b$, der von jedem unserer vier Prozesse vollständig benötigt wird, um das Ergebnis zu berechnen.
Eine einfache Möglichkeit wäre nun, diesen Vektor $b$ für jeden Prozess zu duplizieren, also für jeden Prozess den gesamten Vektor $b$ im Speicher zu halten.

Dies würde zu einem gesamten Speicherverbrauch von
$$
n + n
$$
für jeden Prozess führen.

Eine andere Möglichkeit ist, auch den Vektor $b$ zwischen den Prozessen aufzuteilen.
In diesem Fall hätten wir einen Speicherverbrauch von
$$
n + n/4
$$
.

Dies bedeutet, dass wir 0.625-mal so viel Speicher benötigen würden wie zuvor — oder anders ausgedrückt, dass das Replizieren des vollständigen Vektors zu einer Erhöhung des Speicherbedarfs um 60 % führt.


:::{figure} Bilder/matrix1.png
:figclass: margin
:label: fig:step1

Matrix-Vektor-Multiplikation 1. Runde
:::


:::{figure} Bilder/matrix2.png
:figclass: margin
:label: fig:step2

Matrix-Vektor-Multiplikation 2. Runde
:::


:::{figure} Bilder/matrix3.png
:figclass: margin
:label: fig:step3

Matrix-Vektor-Multiplikation 3. Runde
:::


:::{figure} Bilder/matrix4.png
:figclass: margin
:label: fig:step4

Matrix-Vektor-Multiplikation 4. Runde
:::


Damit wir dennoch die vollständige Matrix-Vektor-Multiplikation durchführen können, müssen wir die Daten des Vektors zwischen den Prozessen austauschen.

In den Abbildungen {ref}`fig:step1`-{ref}`fig:step4` sind die einzelnen Runden der Berechnung dargestellt.
In der ersten Iteration hat Prozess $0$ die ersten $n/4$ Elemente des Vektors, Prozess $1$ die Elemente von $n/4$ bis $n/2$ und so weiter.
In der Abbildung wird dies durch verschiedene Muster dargestellt.
Die Kreise stehen dabei für Prozess $0$, die Wellen für Prozess $1$, die Quadrate für Prozess $2$ und die Streifen für Prozess $3$.
Jeder Prozess kann nun das Teil-Vektor-Produkt für den Teil von $b$ berechnen, welche er im lokalen Speicherbereich hat.

Vor der nächsten Runde senden die Prozesse ihren Teil des Vektors $b$ jeweils an ihren linken Nachbarn, und zwar in der Form eines Ringes.
Das bedeutet, dass der Prozess $0$ seine Daten an Prozess $3$ senden muss.
Alle anderen Prozesse senden ihre Daten an den Prozess mit dem niedrigeren Rang.
Die Daten von Prozess $1$ wandern also zu Prozess $0$, die Daten von Prozess $2$ zu Prozess $1$ und die Daten von Prozess $3$ zu Prozess $2$.
Nun kann der nächste Teil der Multiplikation und Aufsummierung der Daten mit dem Teil-Vektor von $b$ und dem entsprechenden Teil von $A$ durchgeführt werden.

Diese Prozedur wird nun wiederholt, bis alle Prozesse jeden Teil des Vektors einmal im lokalen Speicher hatten und die entsprechende Teilsumme berechnen konnten.
In unserem Fall gibt es insgesamt vier Runden.
Jeder Prozess sendet immer nur die Daten zu seinem rechten Nachbarn und erhält die Daten von seinem linken Nachbarn.
Der sich daraus ergebende Algorithmus ist im Quelltext {ref}`lst:MPI:matrix`.

Zunächst wird das Ergebnis auf $0$ gesetzt, wobei das Ergebnis hier dem Element $c_i$ unseres Ergebnisvektors $c$ entspricht.
Wir führen vier Runden durch, wobei wir die Runden von $0$ bis $3$ durchnummerieren.
Innerhalb einer Runde multiplizieren wir die $n/4$ lokal vorhandenen Vektorelemente mit den entsprechenden Einträgen der lokal vorhandenen Matrixzeile.

Damit in jeder Runde der gleiche Vektoreintrag benutzt werden kann, aber verschiedene Matrixzeilenteile genutzt werden, wird hier ein Offset mit $n/4$ multipliziert.
Man muss jedoch beachten, dass dieser Offset in jeder Runde für jeden Prozess unterschiedlich ist, da jeder Prozess jeweils auf einen anderen Teil von $b$ zugreift und somit auch einen anderen Teil von der lokalen Zeile aus $A$ benötigt.

Mit den Modulo-Rechnungen, wie sie in den Beispielen dargestellt sind, ist es sehr einfach, jeweils den linken bzw.
rechten Nachbarn zu verwenden.
Würden wir z.B. für den rechten Nachbarn nur rank+1 verwenden, würde Prozess $3$ beim Senden einen Fehler bekommen, da es keinen Prozess $4$ gibt, an welchen die Daten versendet werden können.


```{code-block} c
:label: lst:MPI:matrix
:caption: Matrix-Vektor-Multiplikation in MPI
float *send_buffer =
    (float *)malloc(n / 4 * sizeof(double) + MPI_BSEND_OVERHEAD);
erg = 0;
left = (4 - 1 + rank) % 4;
right = (rank + 1) % 4;
for (runde = 0; runde <= 3; runde++) {
  offset = (rank + runde) % 4;
  for (i = 0; i < n / 4; i++) {
    erg += matrixzeile[offset * n / 4 + i] * vektor[i];
  }
  MPI_Buffer_attach(send_buffer, n / 4 * sizeof(double) + MPI_BSEND_OVERHEAD);
  MPI_Bsend(vektor, n / 4, MPI_DOUBLE, right, runde, MPI_COMM_WORLD);
  MPI_Recv(vektor, n / 4, MPI_DOUBLE, left, runde, MPI_COMM_WORLD,
           MPI_STATUS_IGNORE);
  MPI_Buffer_detach(&send_buffer, &free_size);
}
```


:::{exercise} Selbsttestaufgabe 3
- Warum wird in diesem Beispiel `MPI_Bsend` verwendet? Was würde passieren, wenn man `MPI_Send` verwenden würde?
- Wie sieht der Algorithmus oben aus, wenn wir anstatt vier Zeilen $m$ Zeilen hätten und $m$ ein Vielfaches der Anzahl der Prozessoren wäre?
:::

(sec:MPI:async)=
## Nicht-Blockierende Kommunikation

```{code-block} c
:caption: MPI_Isend
MPI_Isend(const void* buffer,
    int count,
    MPI_Datatype datatype,
    int destination,
    int tag,
    MPI_Comm communicator,
    MPI_Request * request
)
```


Im vorherigen Abschnitt haben wir gesehen, dass es bei der Verwendung von klassischen Sende- und Empfangsbefehlen schnell zu einem Deadlock kommen kann, wenn beide Prozesse gleichzeitig senden wollen, das Beenden des Sendens jedoch von einem Empfangs-Befehl abhängt.
Bei wenigen Sende-Befehlen und einfachen Kommunikationsmustern kann man dieses Problem noch einfach durch ein wenig nachdenken beheben, bei zunehmend komplexeren Programmen wird es jedoch zunehmend schwerer und komplexer, einen Deadlock zu vermeiden.

Auch die Verwendung von gepufferten Sende-Befehlen ist nicht immer die ideale Lösung.
Wenn große Datenmengen übertragen werden sollen, werden häufig unnötig viele Daten hin und her kopiert.
Außerdem ist der zusätzliche Speicherbedarf nicht zu vernachlässigen.
Aus diesem Grund gibt es in MPI nicht-blockierende Kommunikation (non-blocking communication), oft auch asynchrone Kommunikation genannt.
```{code-block} c
:caption: MPI_Irecv
MPI_Irecv(void* buffer,
    int count,
    MPI_Datatype datatype,
    int source,
    int tag,
    MPI_Comm communicator,
    MPI_Request * request)
```


```{code-block} c
:caption: MPI_Wait
int MPI_Wait(
  MPI_Request *request,
  MPI_Status *status)
```

Ein nicht-blockierender Kommunikationsaufruf besteht immer aus zwei Teilen: Einem Befehl, der die Kommunikation startet und einem Befehl, der die Kommunikation beendet.


Für Senden – und Empfangen sind das `MPI_Isend` und `MPI_Irecv`.
Die Syntax der Befehle ist fast die gleiche, wie die der entsprechend blockierenden Befehle – mit einer Ausnahme: Es gibt einen zusätzlichen Parameter vom Typ `MPI_Request`.
Dabei handelt es sich um ein Handle, welcher später benötigt wird, um die Kommunikation zu beenden.
Bei der Empfangs-Operation fällt dafür das Handle für den Status weg, da ja hier die Kommunikation noch nicht beendet wird – und der Status daher keine Informationen enthalten würde.

Um einen Kommunikationsaufruf nun zu beenden, kann der Befehl `MPI_Wait` verwendet werden. Dieser Befehl bekommt als Parameter eine Anfrage (`MPI_Request`) und einen Status übergeben und blockiert dann so lange, bis der entsprechende Kommunikationsbefehl beendet worden ist.
In dem Status wird dann hinterlegt, ob der Aufruf erfolgreich war.

Quelltext {ref}`lst:MPI:async` zeigt, wie sich diese beiden Befehle in Quelltext {ref}`lst:MPI:dead` von oben verwenden lassen.


```{code-block} c
:caption: Beispiel für die Verwendung asynchroner Kommunikation
:label: lst:MPI:async
int count = 256;
int *buf1 = (int*)malloc(sizeof(int)*count);
int *buf2 = (int*)malloc(sizeof(int)*count);
...
MPI_Request send_request;
MPI_Request recv_request;
if (rank == 0) {
  MPI_Irecv(buf2, count, MPI_INT, 1, 1, MPI_COMM_WORLD, &recv_request);
  MPI_Isend(buf1, count, MPI_INT, 1, 0, MPI_COMM_WORLD, &send_request);
} else if (rank == 1) {
  MPI_Irecv(buf1, count, MPI_INT, 0, 0, MPI_COMM_WORLD, &recv_request);
  MPI_Isend(buf2, count, MPI_INT, 0, 1, MPI_COMM_WORLD, &send_request);
}
...
MPI_Wait(&send_request, MPI_STATUS_IGNORE);
MPI_Wait(&recv_request, MPI_STATUS_IGNORE);
```


Bei einfachen Sende- und Empfangsoperationen können blockierende und nicht blockierende Kommunikation kombiniert werden.
Das bedeutet, dass mit einem Aufruf von `MPI_Irecv` auch Daten von einem blockierenden Sende-Befehl empfangen werden können.


:::{exercise} Selbsttestaufgabe 4
- Implementieren Sie die Vektor-Matrix-Multiplikation mit Hilfe von `MPI_Isend` und `MPI_Irecv`!
:::

Nun stellt sich vielleicht noch die Frage, welche *Garantien* gelten, wenn ein `MPI_Isend`
zurückkehrt – und was man *weiß*, wenn `MPI_Wait` zurückkehrt.

Hier ist Vorsicht geboten. Wenn ein asynchrones Senden zurückkehrt, sind die Daten aus dem Sendepuffer noch nicht garantiert kopiert oder ähnlich verarbeitet. Das bedeutet, dass, wenn man nach der Rückkehr einer `MPI_Isend`-Operation und vor dem Aufrufen des `MPI_Wait` den Inhalt des Sendepuffers verändert, keine Aussage darüber möglich ist, welche Daten an den anderen Prozess gesendet werden. Hier haben wir also eine Race-Condition.

Wenn das `MPI_Wait` schließlich zurückkehrt, wissen wir zumindest, dass wir den Sendepuffer überschreiben dürfen. Allerdings wissen wir, ähnlich wie bei dem blockierenden `MPI_Send`, nicht, ob die andere Seite das empfangen bereits begonnen oder gar abgeschlossen hat. `MPI_Isend` verhält sich hier – genau wie `MPI_Send` – abhängig von der Sendegröße unterschiedlich.

Auf der Empfangsseite wissen wir, dass die Daten tatsächlich alle empfangen wurden, wenn das `MPI_Wait` zurückkommt. Wenn wir unseren Empfangspuffer allerdings zwischen dem Aufruf von `MPI_IRecv` und `MPI_Wait` auslesen, können wir entweder die alten oder die neuen Daten lesen. Schreiben wir in den Puffer, ist es möglich, dass wir bereits empfangene Daten überschreiben oder die neu geschriebenen Daten später von den empfangenen Daten überschrieben werden. Auch hier haben wir also eine Race-Condition.

Generell sollte man sich merken, dass die Daten im Sende- oder Empfangspuffer während einer asynchronen Kommunikation ungültig sind.

### Waitall, Waitany und Waitsome

Möchte man nicht nur auf einen Kommunikationsaufruf, sondern auf mehrere gleichzeitig warten, kann man einen der Befehle `MPI_Waitall`; `MPI_Waitany` oder `MPI_Waitsome` verwenden.

Diese Befehle bekommen eine Liste mit MPI-Anfragen (`req_array`, `MPI_Request`) und eine Liste mit MPI-Status (`status_array`, `MPI_Status`) für die Ergebnisse der Kommunikation übergeben, so wie die Anzahl der Befehle, auf die der Befehl warten soll (`count`).

```{code-block} c
:caption: MPI_Waitall
int MPI_Waitall(
  int count,
  MPI_Request req_array[],
  MPI_Status status_array[]
)
```

Die Liste der Status kann auch durch `MPI_STATUSES_IGNORE` (Analog zu `MPI_STATUS_IGNORE`) ersetzt werden, in diesem Fall werden keine Status zurückgegeben.
In Quelltext {ref}`lst:MPI:waitall` wird gezeigt, wie der Befehl `MPI_Waitall` verwendet werden kann.

Er blockiert so lange, bis alle Nachrichten der Liste der Anfragen empfangen worden sind.
Im Beispiel sendet jeder Prozess an jeden anderen Prozess einen Teil seiner Daten.
In dem Beispiel wird zuerst ein `MPI_Irecv` für jeden Prozess initiiert. Dies ist in der Regel besser, also performanter,  als vorher das Senden zu initiieren, da so die Zahl der unerwarteten Nachrichten reduziert wird, die oft einen größeren Overhead haben als erwartete Nachrichten. Danach wird an alle Prozesse mit `MPI_Isend` eine Nachricht geschickt.
Zum Schluss wird zunächst darauf gewartet, dass alle Empfangsoperationen abgeschlossen sind, dann wird auf alle Sendeoperationen gewartet.


```{code-block} c
:label: lst:MPI:waitall
:caption: Beispiel für die Verwendung von MPI_Waitall
MPI_Request *srequest = (MPI_Request *)malloc(sizeof(MPI_Request) * world_size);
MPI_Request *rrequest = (MPI_Request *)malloc(sizeof(MPI_Request) * world_size);
for (int i = 0; i < world_size; i++) {
  MPI_Irecv(rbuf + (i * count), count, MPI_INT, i, 0x123, MPI_COMM_WORLD,
            &rrequest[i]);
}
for (int i = 0; i < world_size; i++) {
  MPI_Isend(sbuf + (i * count), count, MPI_INT, i, 0x123, MPI_COMM_WORLD,
            &srequest[i]);
}
MPI_Waitall(world_size, rrequest, MPI_STATUSES_IGNORE);
MPI_Waitall(world_size, srequest, MPI_STATUSES_IGNORE);
free(rrequest);
free(srequest)
```


```{code-block} c
:caption: MPI_Waitany
int MPI_Waitany(
  int count,
  MPI_Request req_array[],
  int *indx,
  MPI_Status *status
)
```

Im Gegensatz zu `MPI_Waitall`, das wartet bis alle Operationen fertig sind, blockiert `MPI_Waitany` solange, bis *genau eine* Anfrage aus der Liste beendet worden ist.
Der Index der beendeten Anfrage wird durch den Parameter `indx` zurückgegeben.

Ist es zu dem Zeitpunkt des Aufrufs von `MPI_Waitany` möglich, mehrere Operationen zu beenden, wird nur einer aus der Liste zufällig ausgewählt und abgeschlossen.
Die übrigen werden erst bei einem erneuten Aufrufen einer Wait-Operation behandelt.

Das Handle für die beendete Anfrage (Request) wird freigegeben und auf `MPI_REQUEST_NULL` gesetzt. Das ermöglicht es, den Aufruf von `MPI_Waitany` in einer Schleife zu wiederholen, bis alle nicht-blockierenden Kommunikationsaufrufe in der Liste beendet worden sind, ohne dass immer wieder die gleiche Anfrage zurückgegeben wird.
Sind alle Anfragen auf `MPI_REQUEST_NULL` gesetzt,   dann wird der Index als `MPI_UNDEFINED` zurückgegeben.

In Quelltext {ref}`lst:MPI:waitany` unten ist dargestellt, wie man dies nutzen kann.
Hier wartet der Prozess 0 in einer `while`-Schleife auf Daten von allen anderen Prozessen, inklusive sich selbst, um sie nacheinander zu verarbeiten.
Erst wenn er Daten von allen Prozessen erhalten hat, verlässt er die Schleife.


```{code-block} c
:caption: Beispiel für die Verwendung von MPI_Waitany
:label: lst:MPI:waitany
MPI_Request *request;
int idx;
if (rank == 0) {
  requests = (MPI_Request *)malloc(sizeof(MPI_Request) * world_size);
  for (int i = 0; i < world_size; i++) {
    MPI_Irecv(rbuf + (i * count), count, MPI_INT, i, 0x123, MPI_COMM_WORLD,
              &request[i]);
  }
}
...
MPI_Send(sbuf, count, MPI_INT, 0, 0x123, MPI_COMM_WORLD);
...
if (rank == 0) {
  MPI_Status status;
  do {
    MPI_Waitany(world_size, request, &idx, status);
    if(idx != MPI_UNDEFINED)
        do_something(idx, rbuf + (idx * count)); // use recevied data
  } while (idx != MPI_UNDEFINED);
  free(request);
}
```


```{code-block} c
:caption: MPI_Waitsome
int MPI_Waitsome(
  int incount,
  MPI_Request req_array[],
  int *outcount,
  int index_array[],
  MPI_Status status_array[]
)
```


Genau wie `MPI_Waitall` und `MPI_Waitany` wartet `MPI_Waitsome` auf mehrere fertige Operationen gleichzeitig. Im Gegensatz zu  `MPI_Waitany` kann er dabei nicht nur eine Operation beenden, sondern mehrere auf einmal.
Er gibt dabei eine Liste von Indexen zurück, welche die beendeten Operationen angibt.
Dies können eine oder mehrere sein.
In dem Parameter `outcount` wird die Anzahl der fertigen Operationen angegeben.

Ansonsten ist das Verhalten ähnlich wie bei `MPI_Waitany`.  Wenn alle Anfragen den Wert  `MPI_REQUEST_NULL` haben, wird für die Anzahl der fertigen Anfragen `MPI_UNDEFINED` zurückgegeben.  Quelltext {ref}`lst:MPI:waitsome` macht dasselbe wie Quelltext {ref}`lst:MPI:waitany`, verwendet nur `MPI_Waitsome` anstatt `MPI_Waitany`.


```{code-block} c
:label: lst:MPI:waitsome
:caption: Beispiel für die Verwendung von MPI_Waitsome
MPI_Request *request = (MPI_Request *)malloc(sizeof(MPI_Request) * world_size);
MPI_Status *status = (MPI_Status *)malloc(sizeof(MPI_Status) * world_size);
int *idx = (int *)malloc(sizeof(int) * world_size);
int outcount;
if (rank == 0) {
  for (int i = 0; i < world_size; i++) {
    MPI_Irecv(rbuf + (i * count), count, MPI_INT, i, 0x123, MPI_COMM_WORLD,
              &request[i]);
  }
}
...
MPI_Send(sbuf, count, MPI_INT, 0, 0x123, MPI_COMM_WORLD);
...
if (rank == 0) {
  do {
    MPI_Waitsome(world_size, request, &outcount, idx, status);
    if (outcount != MPI_UNDEFINED) {
      for (int i = 0; i < outcount; i++) {
        do_something(idx[i], rbuf + (idx[i] * count)); // use received data
      }
    }
  } while (outcount != MPI_UNDEFINED);
}
free(request);
free(status);
```


```{code-block} c
:caption: MPI_Test
int MPI_Test(
  MPI_Request *request,
  int *flag,
  MPI_Status *status)
```


```{code-block} c
:caption: MPI_Testall
int MPI_Testall(
  MPI_Request req_array[],
  int *flag,
  MPI_Status status_array[])
```


### Test, Testall, Testany und Testsome

Die in den vorherigen Abschnitten kennen gelernten Wait-Aufrufe sind alle blockierend.
Das bedeutet, dass sie mindestens so lange warten, bis mindestens ein (bei `MPI_waitall` alle) Kommunikationsaufrufe beendet werden können.
Dies ist jedoch nicht immer notwendig.
Wenn zum Beispiel der empfangende Prozess selber genug andere Aufgaben hat und nur gelegentlich testen möchte, ob bereits Daten von anderen Prozessen da sind, könnte ein blockierender Aufruf das Programm sehr stark ausbremsen.

Daher gibt es neben den Wait-Befehlen noch die Test-Befehle.
Die Syntax der Test-Befehle ist ähnlich der Syntax der entsprechenden Wait-Befehle, sie haben nur einen zusätzlichen Parameter, das `Flag`.
Die Test-Operationen blockieren nicht bis eine Operation abgeschlossen ist, sondern kehren direkt zurück.

Das Flag hat dann den Wert *wahr (True)* oder *falsch (False)*.
Wahr wird zurückgegeben, wenn die entsprechende Wait-Funktion abgeschlossen wäre.
Bei `MPI_Testall`  bedeutet das zum Beispiel, dass alle Anfragen abgeschlossen sind, bei `MPI_Testany` genau eine.
Das bedeutet, dass alle Ausgabe-Parameter (Status, Liste der fertigen Operationen)  nur genau einen gültigen Wert haben, wenn das Flag *wahr* ist und sonst ungültig sind.

```{code-block} c
:caption: MPI_Testany
int MPI_Testany(
  int count,
  MPI_Request req_array[],
  int *indx,
  int *flag,
  MPI_Status * status)
```


```{code-block} c
:caption: MPI_Testsome
int MPI_Testsome(
  int incount,
  MPI_Request req_array[],
  int *outcount,
  int  index_array[],
  int *flag,
  MPI_Status status_array[])
```


In Quelltext {ref}`lst:MPI:test` ist die Verwendung von `MPI_Test` dargestellt.
Prozess $0$ wartet dabei auf eine Nachricht von Prozess $1$, in dem er regelmäßig die Test-Funktion aufruft.
Ist der Aufruf von `MPI_Test` erfolgreich, muss danach auch keine `MPI_Wait`-Funktion mehr aufgerufen werden, da die Operation mit einem erfolgreichen Aufruf von Test beendet ist.

Die Zeit zwischen den Tests kann der Prozess dann nutzen, um etwas anderes zu machen, was nicht von dem Ergebnis der empfangenen Nachricht abhängt.
Die Test-Funktion wird auch häufig genutzt bzw. benötigt , um dafür zu sorgen, dass MPI im Hintergrund weiter arbeitet.


Man sollte sich MPI nicht so vorstellen, dass ein weiterer Thread oder Prozess im Hintergrund eine asynchrone Sende- oder Empfangsoperation weiter bearbeitet, während der Hauptprozess etwas anderes macht.
Zwar gibt es einige MPI Versionen, die einen solchen Thread im Hintergrund starten oder auch Hardware, die in vielen Punkten unabhängig von der CPU Daten übertragen kann (z.B.
Infiniband), aber dies ist nicht garantiert.
Anders ausgedrückt bedeutet das häufig, dass MPI erst weiter arbeitet, wenn eine MPI Funktion aufgerufen wird.
Dafür wird dann `MPI_Test` verwendet, die so sicherstellt, das Kommunikationsaufrufe weiter bearbeitet werden.


```{code-block} c
:label: lst:MPI:test
:caption: Beispiel für die Verwendung von MPI_Test
MPI_Request request;
if (rank == 0) {
  MPI_Irecv(buf, count, MPI_FLOAT, 1, 1, MPI_COMM_WORLD, &request);
  int flag;
  do {
    MPI_Test(&request, &flag, MPI_STATUS_IGNORE)
    ...
  } while (!flag);
} else if (rank == 1) {
  MPI_Send(buf, count, MPI_FLOAT, 0, 1, MPI_COMM_WORLD);
}
```


## Kollektive Operationen
Bisher haben wir nur Kommunikationsaufrufe betrachtet, welche zwischen zwei Prozessen stattfinden.
Daneben gibt es in MPI noch eine große Sammlung von *kollektiven Operationen*, also Kommunikationsaufrufen, bei denen alle Prozesse eines Kommunikators beteiligt sind.
Diese Kollektiven Operationen lassen sich in der Regel auch mit Hilfe von MPI Send- und Recv-Befehlen selbst implementieren, jedoch kann eine Verwendung von Kollektiven Operationen die Entwicklung deutlich vereinfachen.
Außerdem sind in vielen MPI-Implementierungen die kollektiven Operationen optimiert und verwenden auf die Architektur (z.B. das verwendete Netzwerk) und die Datengröße optimierte Algorithmen.
Daher ist es in der Regel ratsam, kollektiven Operationen zu verwenden, anstatt sie selbst mit Send/Recv Befehlen zu implementieren.

### Die Barriere

```{code-block} c
:caption: MPI_Barrier
int MPI_Barrier(
  MPI_Comm comm
)
```

Die einfachste kollektive Operation ist eine Barriere.
Streng genommen ist eine Barriere keine Kommunikations-Funktion, da keine Daten ausgetauscht werden, sie wird jedoch zu den kollektiven Operationen dazu gezählt.
Eine Barriere bekommt als einzigen Parameter den Kommunikator übergeben.
An einer Barriere werden alle Prozesse des Kommunikators synchronisiert.
Das bedeutet, dass kein Prozess die Barriere verlässt, bevor nicht alle anderen Prozesse diese Barriere betreten haben.
Es bedeutet jedoch nicht, dass alle Prozesse die Barriere wieder gleichzeitig verlassen.

Dies ist in Abbildung {ref}`fig:MPI:Barrier` dargestellt.
Hier haben wir sechs Zeitpunkte (T1-T6).
Bei T1 ist nur Prozess $2$ an der Barriere angekommen, bei T2 sind Prozesse $0$ und $2$, bei T3 schließlich alle drei Prozesse.
Bei T4 hat jedoch nur Prozess $0$ die Barriere verlassen.
Erst bei T6 haben alle drei Prozesse die Barriere verlassen.

:::{figure} Bilder/Barrier.png
:figclass: margin
:label: fig:MPI:Barrier

Die Barriere
:::

Das genaue Verhalten der Prozesse hängt dabei von vielen Faktoren ab.
Zum Beispiel der Anzahl der Prozesse, dem Kommunikationsmedium (Netzwerk oder Shared Memory) oder auch der MPI Implementierung, denn es ist der Implementierung freigestellt, wie die Barriere (und alle anderen kollektiven Operationen) genau implementiert ist.

### Broadcast (Bcast)
Bei vielen parallelen Programmen gibt es die Situation, dass ein Prozess die gleichen Daten an alle anderen Prozesse verschicken muss (zum Beispiel nach der Initialisierung). Dies wird auch Broadcast genannt.

Eine einfache Möglichkeit, wenn auch in vielen Fällen nicht die effektivste, dies in MPI mit Send/Recv Befehlen zu implementieren, ist in Quelltext {ref}`lst:MPI:Bcast_send` dargestellt.  Einfacher zu verwenden, und meistens schneller als diese Implementierung ist die Funktion `MPI_Bcast`.   Bei dieser Operation schickt ein Wurzel-Prozess (`root`) seine Daten im Puffer `puffer` an alle anderen Prozesse (vgl. Abbildung {ref}`fig:bcast`), welche diese im Puffer `puffer` empfangen.
Der Puffer ist also für den Root-Prozess ein Sende-Puffer, für alle anderen Prozesse ein Empfangs-Puffer.


```{code-block} c
:label: lst:MPI:Bcast_send
:caption: {Broadcast
int world_size, rank;
MPI_Comm_size(MPI_COMM_WORLD, &world_size);
MPI_Comm_rank(MPI_COMM_WORLD, &rank);
if (rank == root) {
  for (int i = 0; i < world_size; i++)
    if (i != rank) {
      MPI_Send(buf, count, MPI_FLOAT, i, 0xab, MPI_COMM_WORLD);
    }
} else {
  MPI_Recv(buf, count, MPI_FLOAT, root, 0xab, MPI_COMM_WORLD,
           MPI_STATUS_IGNORE);
}
```


```{code-block} c
:caption: MPI_Bcast
int MPI_Bcast(
  void *buffer,
  int count,
  MPI_Datatype datatype,
  int root, MPI_Comm comm)
```


:::{figure} Bilder/MPI_Bcast.png
:figclass: margin
:label: fig:bcast

MPI_Bcast
:::


Eine `MPI_Bcast`-Operation erzwingt keine Synchronisation zwischen den Prozessen. Dies gilt für alle  kollektiven Operationen außer der Barriere.  Wie bei `MPI_Send` bedeutet dies für einen Prozess, der aus der Funktion zurückkehrt nur, dass diese *lokal* beendet ist, nicht aber, dass alle anderen Prozesse die `MPI_Bcast`-Funktion bereits betreten (oder gar beendet) haben.

Stellen wir uns einmal vor, wir würden in Quelltext {ref}`lst:MPI:Bcast_send` anstatt `MPI_Send` ein `MPI_Bsend` verwenden.
In diesem Fall könnte der Wurzel-Prozess die Schleife schon verlassen haben, bevor die anderen Prozesse an der Schleife ankommen, da die Sende-Operationen lokal direkt beendet werden.
In vielen Implementierungen werden zwar die Prozesse durch den Aufruf einer kollektiven Operation synchronisiert - allerdings sollte man dies nicht als Garantie sehen.

### Scatter/Gather

```{code-block} c
:caption: MPI_Scatter
:label: lst:MPI:Scatter
int MPI_Scatter(
  const void *sendbuf,
  int sendcount,
  MPI_Datatype sendtype,
  void *recvbuf,
  int recvcount,
  MPI_Datatype recvtype,
  int root,
  MPI_Comm comm
)
```

Bei der `MPI_Bcast` Operation schickt der Wurzel-Prozess an alle Prozesse die *gleichen* Daten.
Möchte man dagegen unterschiedliche Daten an alle Prozesse gleichmäßig verteilen, kann man die `MPI_Scatter` Funktion verwenden. Dabei stehen alle Daten, die der Wurzelprozess versenden möchte, in einem Puffer. Die ersten *send_count* Elemente werden an Prozess $0$ gesendet, die nächsten *send_count* Elemente an Prozess $1$, und so weiter (vgl.
Abbildung {ref}`fig:MPI:Scatter`).
Obwohl der Wurzel-Prozess alle Daten hat, kopiert `MPI_Scatter` das entsprechende Element auch in den Empfangspuffer des Wurzel-Prozesses, so dass er im weiteren Verlauf keine Sonderbehandlung benötigt.

Quelltext {ref}`lst:MPI:Scatter` zeigt die Syntax der `MPI_Scatter`-Funktion. Die ersten drei Parameter beschreiben die Daten, die der Wurzel-Prozess (root) an jeden Prozess sendet. Dabei ist der  `send_count` die Anzahl der Werte, die an einen Prozess gesendet werden – und nicht die gesamte Menge der Daten.
Der Sende-Puffer sollte daher $n_{procs} \cdot `send_count` \cdot `sizeof(dataType)`$ groß sein.


:::{figure} Bilder/MPI_Scatter.png
:figclass: margin
:label: fig:MPI:Scatter

MPI_Scatter
:::


Für alle anderen Prozesse, außer dem Wurzel-Prozess, können diese Parameter ignoriert werden (sie können also auch gleich NULL sein).
Die nächsten drei Parameter beschreiben die Daten, die alle Prozesse empfangen.
Da der Wurzel-Prozess die Daten auch an sich selbst schickt, müssen hier für alle Prozesse gültige Daten stehen.
Wichtig ist, dass Datentypen und Größe hier zusammenpassen, ähnlich wie bei den Sende- und Empfangsbefehlen beschrieben.
Der nächste Parameter ist der Rang des Wurzelprozesses, welcher die Daten verschickt.


```{code-block} c
:caption: MPI_Gather
:label: lst:MPI:Gather
int MPI_Gather(
  const void *sendbuf,
  int sendcount,
  MPI_Datatype sendtype,
  void *recvbuf,
  int recvcount,
  MPI_Datatype recvtype,
  int root,
  MPI_Comm comm)
```

`MPI_Gather` ist die Umkehrung von `MPI_Scatter`.
Anstatt Elemente von einem Prozess auf viele Prozesse zu verteilen, nimmt `MPI_Gather` Elemente von vielen Prozessen und sammelt sie bei einem einzigen Wurzel-Prozess ein.
Diese Routine ist sehr nützlich für viele parallele Algorithmen, wie z.B. paralleles Sortieren oder Suchen.


:::{figure} Bilder/MPI_Gather.png
:figclass: margin
:label: fig:MPI:Gather

MPI_Gather
:::

Auch bei `MPI_Gather` sendet der Wurzel-Prozess die Daten an sich selbst. Im Empfangs-Puffer sind die Elemente nach dem Rang des Prozesses geordnet, von dem sie empfangen wurden. Der Funktionsprototyp für `MPI_Gather` ist identisch mit dem von `MPI_Scatter`, nur dass in diesem Fall die Empfangs-Parameter von allen Prozessen, außer dem Wurzel-Prozess, ignoriert werden.

In Quelltext {ref}`lst:MPI:glbavg` wird der Durchschnittswert eines Vektors von mehreren parallelen Prozessen gemeinsam bestimmt.
Dabei hat der Wurzel-Prozess einen Vektor mit zufälligen Zahlen(`rand_numbers`)   der Länge `numbers`.

Zunächst verteilt der Wurzel-Prozess diesen Vektor gleichmäßig zwischen den Prozessen mit der `MPI_Scatter` Funktion. Nachdem jeder Prozess den Mittelwert seiner Daten bestimmt hat, wird das Ergebnis an den Wurzel-Prozess mit der `MPI_Gather`-Funktion zurückgesendet, welcher dann das globale Ergebnis aus diesen Teilergebnissen bestimmt.
In diesem Fall hat nur der Wurzel-Prozess am Ende das Ergebnis.


```{code-block} c
:caption: MPI_Allgather
int MPI_Allgather(
  const void *sbuf,
  int scnt,
  MPI_Datatype st,
  void *rbuf,
  int rcnt,
  MPI_Datatype rt,
  MPI_Comm comm)
```


:::{figure} Bilder/MPI_Allgather.png
:figclass: margin
:label: fig:MPI:Allgather

MPI_Allgather
:::


Eine praktische Einschränkung von `MPI_Scatter` und `MPI_Gather` ist, dass alle Prozesse die gleiche Anzahl von Elementen erhalten bzw.
beitragen.
In der Praxis ist die Datenmenge jedoch häufig nicht gleichmäßig auf die Prozesse aufteilbar – zum Beispiel wenn die Problemgröße kein Vielfaches der Prozessanzahl ist.
Für solche Fälle existieren die Varianten `MPI_Scatterv` und `MPI_Gatherv`, bei denen für jeden Prozess individuell angegeben werden kann, wie viele Elemente er senden oder empfangen soll und an welchem Offset im Puffer diese liegen.
Die Schnittstelle ist allerdings deutlich aufwändiger, da statt eines einzelnen `count`-Parameters nun je ein Array mit Anzahlen (`sendcounts`) und Offsets (`displs`) übergeben werden muss.

### Allgather und Alltoall
Bei `MPI_Scatter` und `MPI_Gather` sendet oder empfängt der Wurzel-Prozess von allen andere Prozessen Daten, wir haben also eine $1:N$ oder eine $N:1$ Kommunikation.

Daneben gibt es in MPI aber noch weitere kollektive Operationen, bei denen alle Prozesse zu allen anderen Daten senden, man spricht hier von einer $N:N$ Kommunikation.

`MPI_Allgather` kann man sich wie eine Kombination aus einem Aufruf von `MPI_Gather` und einem nachfolgenden `MPI_Bcast` vorstellen. Das Muster ist in Abbildung {ref}`fig:MPI:Allgather` dargestellt.
Am Ende des `MPI_Allgather`-Aufrufs haben also alle Prozesse alle Daten der anderen Prozesse in dem Empfangspuffer gespeichert. Die Syntax des Befehls ist fast die gleiche wie für `MPI_Gather`, nur dass kein Wurzel-Prozess angeben werden muss.
Den letzten Teil könnte man daher auch wie in Quelltext {ref}`lst:MPI:glbavg2` lösen.
In diesem Fall haben dann alle Prozesse das Ergebnis am Ende.


```{code-block} c
:label: lst:MPI:glbavg
:caption: Bestimmung eines globalen Durchschnitts mit MPI
int get_global_avg(int numbers, int *rand_numbers, int root) {
  int world_size, elements_per_proc, rank;
  MPI_Comm_size(MPI_COMM_WORLD, &world_size);
  MPI_Comm_rank(MPI_COMM_WORLD, &rank);
  int avg;
  elements_per_proc = numbers / world_size;
  int *loc_rand_nums = (int *)malloc(sizeof(int) * elements_per_proc);
  // Verteilen und lokalen Durchschnitt bestimmen
  MPI_Scatter(rand_numbers, elements_per_proc, MPI_INT, loc_rand_nums,
              elements_per_proc, MPI_INT, root, MPI_COMM_WORLD);
  avg = get_average(elements_per_proc, loc_rand_nums);
  // Ergebnis einsammeln und globalen Durchschnitt bestimmen
  int *sub_avgs = NULL;
  if (rank == root) {
    sub_avgs = (int *)malloc(sizeof(int) * world_size);
  }
  MPI_Gather(&avg, 1, MPI_INT, sub_avgs, 1, MPI_INT, root, MPI_COMM_WORLD);
  if (rank == root) {
    avg = get_average(world_size, sub_avgs);
    free(sub_avgs);
  }
  // Aufräumen
  free(loc_rand_nums);
  if (rank == root)
    return avg; // nur Root hat das richtige Ergebnis
  else {
    return 0;
  }
```


```{code-block} c
:label: lst:MPI:glbavg2
:caption: Bestimmung eines globalen Durchschnitts mit MPI_Allgather
...
avg = get_average(elements_per_proc, loc_rand_nums);
// Ergebnis einsammeln und globalen Durchschnitt bestimmen
int *sub_avgs = NULL;
sub_avgs = (int *)malloc(sizeof(int) * world_size);
MPI_Allgather(&avg, 1, MPI_INT, sub_avgs, 1, MPI_INT, MPI_COMM_WORLD);
avg = get_average(world_size, sub_avgs);
// Aufräumen
free(sub_avgs);
free(loc_rand_nums);
return avg; // Alle haben das richtige Ergebnis
}
```


Mit dem `MPI_Allgather`-Befehl werden allen Prozessen von allen anderen Prozessen die  gleichen Daten gesendet. Möchte man stattdessen allen Prozessen unterschiedliche Daten senden, kann man den `MPI_Alltoall` Befehl verwenden.

```{code-block} c
:caption: MPI_Alltoall
int MPI_Alltoall(
  const void *sendbuf,
  int sendcount,
  MPI_Datatype sendtype,
  void *recvbuf,
  int recvcount,
  MPI_Datatype recvtype,
  MPI_Comm comm)
```


:::{figure} Bilder/MPI_Alltoall.png
:figclass: margin
:label: fig:MPI:Alltoall

MPI_Alltoall
:::

Dieser teilt den Sende-Puffer in $N$ gleich große Stücke ein (N= Anzahl der Prozesse) und schickt jedem anderen Prozess dann den n-ten Anteil seiner Daten.
Gleichzeitig empfängt er auch von jedem anderen Prozess den n-ten Teil von dessen Daten.
In dem Beispiel möchte jeder Prozess an jeden Prozess $0$ oder mehr Integer-Werte verschicken.
Die Prozesse wissen jedoch noch nicht, wie viele Daten sie von dem jeweils anderen Prozess bekommen sollen.
Daher wird im ersten Schritt eine `MPI_Alltoall` Operation verwendet, in welcher die Anzahl der Werte ausgetauscht wird, die an den jeweiligen Prozess verschickt werden soll.
Erst im darauf folgenden Schritt werden die eigentlichen Nachrichten ausgetauscht.

:::{exercise} Selbsttestaufgabe 5
- Wie groß muss der Empfangs-Puffer in jedem Prozess jeweils sein, wenn bei einer `MPI_Allgather`
  Operation gilt:
  - sendcount = 5
  - sendtype= MPI_DOUBLE
  - Anzahl der Prozesse: 16
- Wie ist dies bei `MPI_Gather` und `MPI_Alltoall`?
:::


```{code-block} c
:caption: MPI_Reduce
int MPI_Reduce(
  const void *sendbuf,
  void *recvbuf,
  int count,
  MPI_Datatype datatype,
  MPI_Op op,
  int root,
  MPI_Comm comm
)
```


### Reduce und Allreduce
Die wohl am meisten benutzten kollektiven Operationen in vielen Programmen sind `MPI_Reduce` und `MPI_Allreduce`.
Im Unterschied zu den vorher vorgestellten kollektiven Operationen werden hier die Daten nicht nur gesammelt oder verteilt, sondern auch noch zusammengefasst.
Der Befehl ist ähnlich der Reduce-Operation in OpenMP.
So kann ein `MPI_Reduce`-Befehl verwendet werden, um zum Beispiel das Maximum der Werte zwischen allen Prozessen zu finden.

Neben bereits bekannten Parametern wie den Sende- und Empfangspuffer haben die Reduce-Operationen daher auch noch den *OP*-Parameter, welcher angibt, welche Operation auf die Eingabe-Daten angewendet werden soll.
In Tabelle {ref}`tab:MPI:OPS` sind die wichtigsten vordefinierten Operationen zusammengestellt.
Daneben gibt es auch die Möglichkeit, eigene Operationen selbst zu definieren, worauf wir hier im Rahmen des Kurses nicht genauer eingehen.


:::{figure} Bilder/MPI_Reduce.png
:figclass: margin
:label: fig:MPI:Reduce

MPI_Reduce
:::

Es gibt jedoch ein paar Regeln, die für die Reduktions-Operatoren zu beachten sind: Sie sollten assoziativ und kommutativ sein.
Das bedeutet, dass die Reihenfolge, in welcher die Operanden miteinander verknüpft werden, keine Rolle spielen darf und dass die Operanden beliebig miteinander vertauscht werden können.

```{code-block} c
:caption: MPI_Allreduce
int MPI_Reduce(
  const void *sendbuf,
  void *recvbuf,
  int count,
  MPI_Datatype datatype,
  MPI_Op op,
  MPI_Comm comm
)
```


:::{figure} Bilder/MPI_Allreduce.png
:figclass: margin
:label: fig:MPI:AllReduce

MPI_Allreduce
:::


Bei `MPI_Reduce` verfügt nach der Ausführung der Operation nur der Wurzel-Prozess über das Ergebnis, während bei `MPI_Allreduce` das Ergebnis am Ende an alle Prozesse zurück verteilt wird.
Aus diesem Grund werden bei der `MPI_Reduce` Operation, wie Sie es auch schon bei der  `MPI_Gather` Operation gesehen haben, die Daten für den Empfangspuffer bei allen Prozessen außer dem Wurzelprozess ignoriert.


Man kann sich dagegen eine `MPI_Allreduce` Operation vorstellen wie eine `MPI_Reduce`-Operation mit einem anschließenden Aufruf von `MPI_Bcast`.

Wir greifen hier noch einmal die Matrix-Vektor-Multiplikation aus Quelltext {ref}`lst:MPI:matrix` auf, betrachten jedoch diesmal direkt eine Matrix der Größe $m\times n$ und einen Vektor der Größe $n$, wobei $n$ ein Vielfaches der Anzahl parallelen Prozesse ist.
Anstatt jedoch wie in Quelltext {ref}`lst:MPI:matrix` die Matrix zeilenweise auf die Prozesse zu verteilen, verteilen wir hier nun die Matrix spaltenweise auf die Prozesse.
Jeder Prozess bekommt $n/`com_size`$ Spalten der Matrix und $n/`com_size`$ Elemente des Vektors.
Dies wird in Quelltext {ref}`lst:MPI:matrix2` durch die Funktionen `distribute_matrix` und `distribute_vector` sichergestellt, die einen Zeiger auf den lokalen Teil der Daten zurückgibt.
Wir gehen dabei davon aus, dass nur der Prozess $0$ zu Beginn über die vollständige Matrix verfügt.


(tab:MPI:OPS)=
**Liste der MPI Operationen**


| MPI_OP | MPI Operationen |
| --- | --- |
| MPI_MAX | Maximum |
| MPI_MIN | Minimum |
| MPI_SUM | Summe ($+$) |
| MPI_PROD | Produkt ($*$) |
| MPI_LAND | Logisches UND ($\&\&$) |
| MPI_LOR | Logisches ODER ($\|\|$) |
| MPI_LXOR | Logisches XOR |
| MPI_BAND | Binäres UND ($\&$) |
| MPI_BOR | Binäres ODER ($\|$) |
| MPI_BXOR | Binäres XOR (^) |

Nun berechnet jeder Prozess sein Teilergebnis für den gesamten Ergebnisvektor lokal.
Hier ist keine weitere Kommunikation notwendig, da jeder Prozess über alle notwendigen Daten verfügt.
Das endgültige Ergebnis wird dann, zum Schluss, mit der `MPI_Reduce` Operation bestimmt. In diesem Beispiel hat nur der Prozess $0$ am Ende das Ergebnis. Würde man die `MPI_Reduce` Operation durch ein `MPI_Allreduce` Operation ersetzen, hätten alle Prozesse den Ergebnisvektor.

In dieser Version wird, zumindest während der Berechnung, deutlich weniger kommuniziert als in Quelltext {ref}`lst:MPI:matrix2`.
Aus diesem Grund ist der Algorithmus in {ref}`lst:MPI:matrix2` wahrscheinlich in den meisten Fällen schneller als die Implementierung aus Beispiel  {ref}`lst:MPI:matrix`.
Allerdings wird bei dieser Betrachtung die Verteilung der Daten zu Beginn nicht mit in Betracht gezogen.


```{code-block} c
:label: lst:MPI:matrix2
:caption: Matrix-Vektor-Multiplikation mit MPI_Reduce
double *local_erg = (double *)malloc(m * sizeof(double));
size_t local_cols = n / com_size;
double *local_mat = distribute_matrix(matrix, n, m, 0);
double *local_v = distribute_vector(vector, n, 0);

for (int j = 0; j < m; j++) {
  for (int i = 0; i < local_cols; i++) {
    local_erg[j] += local_mat[j * local_cols + i] * local_v[i];
    printf("%d %d %f", j, i, erg[j]);
  }
}
double *erg = NULL;
if (rank == 0) {
  erg = (double *)malloc(m * sizeof(double));
}
MPI_Reduce(local_erg, erg, m, MPI_DOUBLE, MPI_SUM, 0, MPI_COMM_WORLD);
```


:::{exercise} Selbsttestaufgabe 6
Bisher haben wir bei der Matrix-Vektor-Multiplikation nur die Berechnung des Ergebnisses, nicht aber die Verteilung der Daten betrachtet.
- Schreiben Sie eine Funktion, welche die Matrix zeilenweise (wie in Quelltext {ref}`lst:MPI:matrix` benötigt) auf die Prozesse verteilt.
- Schreiben sie eine Funktion, welche die Matrix spaltenweise verteilt.
  Vergleichen Sie hier zwei Möglichkeiten:
  1. Die Matrix wird zunächst im Speicher transponiert, um zusammenhängende Daten zu verschicken
  2. Die Matrix wird zeilenweise verteilt
:::

## Mehr zum Thema Kommunikatoren
Wir waren zu Beginn dieser Kurseinheit schon einmal kurz auf Kommunikatoren eingegangen.
Bisher haben wir jedoch nur einen einzigen Kommunikator, `MPI_COMM_WORLD` verwendet.
Wir wollen an dieser Stelle nicht zu tief in das Thema einsteigen, da es hier in MPI sehr viele Möglichkeiten gibt und beschränken uns daher auf ein paar gängige Funktionen und deren sinnvolle Anwendung.

```{code-block} c
:caption: MPI_Comm_dup
int MPI_Comm_dup(
  MPI_Comm comm,
  MPI_Comm * newcomm
)
```

Die einfachste Möglichkeit, einen neuen Kommunikator zu erstellen, ist `MPI_Comm_dup`, womit ein Kommunikator dupliziert wird. Einen Kommunikator zu duplizieren kann mehrere Gründe haben: Schreibt man zum Beispiel eine Bibliothek, die MPI verwendet, sollte man intern nicht `MPI_COMM_WORLD` verwenden, da dies eventuell zu Konflikten mit den Kommunikationsaufrufen außerhalb der Bibliothek führen könnte.
Man spricht hier auch von Trennung der Anliegen *(engl.
Separation of concerns)*.

Ein anderer Einsatzbereich sind Multi-Threaded Anwendungen, bei denen jeder Thread einen eigenen Kommunikator erhält, mit dem er kommunizieren kann.
Auf diese Weise können Wettlaufsituationen zwischen den Threads vermieden werden.
Auf *hybride* Modelle, also einer Mischung aus MPI und OpenMP wollen wir jedoch hier nicht weiter eingehen, da es den Rahmen des Kurses sprengen würde.

`MPI_Comm_dup` ist eine kollektive Operation.
Das bedeutet, dass jeder Prozess des Mutter-Kommunikators die Funktion aufrufen muss, sonst kommt es zu einem Deadlock.

Verwendet man `MPI_Comm_dup`, sind in dem neuen Kommunikator genau die gleichen Prozesse wie im Mutter-Kommunikator enthalten. Sie haben auch den gleichen Rang wie im Mutter-Kommunikator.  In vielen Fällen kann es jedoch auch interessant sein, einen Kommunikator zu erstellen, in dem nur eine Untermenge von Prozessen enthalten ist. Dies kann mit dem Befehl `MPI_Comm_split` erreicht werden.

```{code-block} c
:caption: MPI_Comm_split
int MPI_Comm_split(
  MPI_Comm comm,
  int color,
  int key,
  MPI_Comm * newcomm
)
```

Diese Funktion unterteilt die mit `comm` verbundenen Prozesse in disjunkte Untergruppen, eine für jeden Wert von `color`.
Dabei ist `color` ein positiver Int-Wert.  Jede Untergruppe enthält alle Prozesse der gleichen Farbe. Innerhalb jeder Untergruppe werden die Prozesse in der durch den Wert des Arguments `key` definierten Reihenfolge geordnet.
Die Prozesse bekommen also in einem neuen Kommunikator auch einen neuen Rang.
Für jede Untergruppe wird ein neuer Kommunikator erstellt und in `newcomm` zurückgegeben. Ein Prozess kann für `color` auch `MPI_UNDEFINED` angeben, in diesem Fall gibt `newcomm MPI_COMM_NULL` zurück.
Auch `MPI_Comm_split` ist ein kollektiver Befehl, d.h. er muss von allen Prozessen des Mutter-Kommunikators aufgerufen werden.
Der alte Kommunikator bleibt dabei erhalten.

In dem folgenden Beispiel wird `MPI_COMM_WORLD` in zwei Kommunikatoren aufgeteilt. Dabei soll der eine Kommunikator die Prozesse mit geraden, der andere alle Prozess mit einem ungeraden Rang in `MPI_COMM_WORLD` enthalten.
Daher bekommen die geraden Prozesse $0$ als Wert für `color`, die ungeraden eine $1$.  In dem neuen Kommunikator ist zudem die Reihenfolge der Ränge umgekehrt. Dies wird durch den Wert von `key` erreicht, bei dem die Prozesse mit einem niedrigen Rank einen hohen Wert bekommen.

```{code-block} c
:caption: MPI_Comm_free
int MPI_Comm_free(
  MPI_Comm * comm
)
```

Wird ein Kommunikator nicht mehr benötigt, sollte man ihn aus Performance-Gründen mit `MPI_Comm_free` wieder freigeben.
Da es jedoch eine sehr teure Operation ist, einen neuen Kommunikator zu erstellen, sollten dieser auch nicht ständig neu erstellt und freigegeben werden (z.B. in einer Schleife), sondern möglichst so lange erhalten bleiben, wie man ihn benötigt.
MPI gibt jedoch einen Fehler zurück, wenn es beendet wird, ohne dass alle Kommunikatoren freigegeben wurden.


```{code-block} c
:caption: Verwendung mehrerer Kommunikatoren
void comm_split() {
  int old_size, old_rank;
  int new_size, new_rank;
  MPI_Comm new_comm;
  MPI_Comm_size(MPI_COMM_WORLD, &old_size);
  MPI_Comm_rank(MPI_COMM_WORLD, &old_rank);
  int color = old_rank % 2;
  int key = old_size - old_rank;
  MPI_Comm_split(MPI_COMM_WORLD, color, key, &new_comm);
  MPI_Comm_size(new_comm, &new_size);
  MPI_Comm_rank(new_comm, &new_rank);
  printf("I am %d of %d in the global world and %d of %d in the new "
  "communicator\n",
  old_rank, old_size, new_rank, new_size);
  MPI_Comm_free(&new_comm);
}
```


Eine mögliche Ausgabe dieses Programms mit acht Prozessen:


```{code-block} c
:caption: Ausgabe
I am 0 of 8 in the global world and 3 of 4 in the new communicator
      I am 1 of 8 in the global world and 3 of 4 in the new communicator
      I am 2 of 8 in the global world and 2 of 4 in the new communicator
      I am 3 of 8 in the global world and 2 of 4 in the new communicator
      I am 4 of 8 in the global world and 1 of 4 in the new communicator
      I am 5 of 8 in the global world and 1 of 4 in the new communicator
      I am 6 of 8 in the global world and 0 of 4 in the new communicator
      I am 7 of 8 in the global world and 0 of 4 in the new communicator
```


## Zeitmessung in MPI

```{code-block} c
:caption: MPI_Wtime und MPI_Wtick
double MPI_Wtime(void)
double MPI_Wtick(void)
```

Um die Laufzeit von MPI-Programmen zu messen, bietet MPI die Funktion `MPI_Wtime` an.
Sie gibt die aktuelle Wanduhrzeit in Sekunden als `double`-Wert zurück.
Dabei ist der absolute Wert nicht von Bedeutung; relevant ist nur die Differenz zwischen zwei Aufrufen.
Die Auflösung der Uhr kann mit `MPI_Wtick` abgefragt werden, welche die kleinste messbare Zeitspanne in Sekunden zurückgibt.

`MPI_Wtime` ist prozesslokal: Jeder Prozess misst seine eigene Zeit.
Bei Leistungsmessungen sollte man daher in der Regel das Maximum über alle Prozesse bestimmen, da die Gesamtlaufzeit durch den langsamsten Prozess bestimmt wird.
Dies lässt sich elegant mit `MPI_Reduce` und der Operation `MPI_MAX` umsetzen.


```{code-block} c
:label: lst:MPI:wtime
:caption: Zeitmessung mit MPI_Wtime
double t_start = MPI_Wtime();

// ... parallele Berechnung ...

double t_end = MPI_Wtime();
double local_time = t_end - t_start;
double max_time;
MPI_Reduce(&local_time, &max_time, 1, MPI_DOUBLE, MPI_MAX, 0,
           MPI_COMM_WORLD);
if (rank == 0) {
  printf("Laufzeit: %.6f s  (Uhrenauflösung: %.2e s)\n",
         max_time, MPI_Wtick());
}
```


## Ein paar abschließende Worte
In diesem Abschnitt des Kurses haben sie einige Grundlagen in MPI kennengelernt, viele Dinge sind jedoch nicht oder nur am Rande angesprochen worden.
Viele weiterführende Themen werden im Kurs „Advanced Parallel Programming“ behandelt.

Vielen mag MPI vielleicht veraltet vorkommen, und es wirkt zugegeben an vielen Stellen etwas „altbacken” und nicht mehr aktuell.
Dabei sollte man sich jedoch auch immer fragen, wo MPI – und auch OpenMP vornehmlich eingesetzt wird.

Hier geht es vor allem um wissenschaftliches (Hochleistungs-)Rechnen.
So ein Rechner mit mehreren Tausend Knoten kommt oft auf mehrere Millionen Rechenkerne und eines der Ziele ist, diese Ressourcen möglichst gut auszunutzen.
Hier macht es bereits einen großen Unterschied, ob der Austausch zwischen zwei Prozessen 100 ns oder 1 us braucht.
Genau dafür ist MPI ausgelegt: Der Overhead eines Kommunikations-Aufrufes soll möglichst gering sein, dabei jedoch ein paar grundlegende Garantien bieten, was z.B. die Reihenfolge der Operationen betrifft, wann Prozesse synchronisiert werden - und hier ist MPI seit vielen Jahren ein bestehender Standard und wird es mit hoher Wahrscheinlichkeit noch ein paar Jahre bleiben.
Bei vielen Konferenzen und Journals ist MPI und seine Erweiterung und Optimierung nach wie vor ein aktuelles Thema.

Es gibt zwar immer mehr Bestrebungen, auch da z.B.
Python, immer populärer wird, hier neue Modelle zu finden (z.B.
UCX und DASK), aber diese Methoden sind in diesem Bereich noch in der Entwicklung und noch nicht so weit verbreitet.
Hier muss man beobachten, wie sich diese Methoden durchsetzen – dann wird dieser Kurs entsprechend angepasst.

Für verteiltes Rechnen oder für die Datenverarbeitung, gibt es andere Programmiermodelle, auf welche an anderer Stelle genauer eingegangen wird.
Wichtig ist es, hier die Unterschiede zu verstehen – die in der Regel darin bestehen, wie viel Kommunikation/Datenaustausch die Prozesse bei der Bearbeitung eines Problems brauchen.

:::{note} Ausblick: Einseitige Kommunikation
Neben der hier vorgestellten zweiseitigen Kommunikation, bei der Sender und Empfänger jeweils aktiv an Send- und Recv-Aufrufen beteiligt sind, bietet MPI mit der *einseitigen Kommunikation* (*Remote Memory Access*, RMA) ein weiteres Kommunikationsmodell. Dabei kann ein Prozess über Operationen wie `MPI_Put` und `MPI_Get` direkt auf den Speicher eines anderen Prozesses zugreifen, ohne dass dieser aktiv an der Kommunikation beteiligt sein muss.
Da dies den Rahmen dieses Kurses sprengen würde, wird die einseitige Kommunikation hier nicht behandelt.
Wer sich dafür interessiert, kann den Kurs *Advanced Parallel Programming* besuchen, in dem einseitige Kommunikation in MPI vertieft behandelt wird.
:::

:::{admonition} Ausblick: Einseitige Kommunikation
Neben der hier vorgestellten zweiseitigen Kommunikation, bei der Sender und Empfänger jeweils aktiv an Send- und Recv-Aufrufen beteiligt sind, bietet MPI mit der *einseitigen Kommunikation* (*Remote Memory Access*, RMA) ein weiteres Kommunikationsmodell. Dabei kann ein Prozess über Operationen wie `MPI_Put` und `MPI_Get` direkt auf den Speicher eines anderen Prozesses zugreifen, ohne dass dieser aktiv an der Kommunikation beteiligt sein muss.
Da dies den Rahmen dieses Kurses sprengen würde, wird die einseitige Kommunikation hier nicht behandelt.
Wer sich dafür interessiert, kann den Kurs *Advanced Parallel Programming* besuchen, in dem einseitige Kommunikation in MPI vertieft behandelt wird.
:::


:::{admonition} Zusammenfassung
In diesem Kapitel wurden die Grundlagen des parallelen Programmierens mit Message Passing und insbesondere mit MPI vorgestellt:
- **Message Passing** ist ein Programmiermodell für parallele Prozesse mit getrennten Adressräumen, bei dem alle Kommunikation explizit durch Senden und Empfangen von Nachrichten erfolgt.
- **MPI** (Message Passing Interface) ist der De-facto-Standard für dieses Programmiermodell und bietet eine umfangreiche Bibliotheksschnittstelle für C, Fortran und weitere Sprachen.
- Die grundlegenden **Punkt-zu-Punkt-Operationen** `MPI_Send` und `MPI_Recv` bilden die Basis der MPI-Kommunikation.
  Wichtig sind die Unterschiede zwischen blockierender, gepufferter und synchroner Kommunikation sowie die Gefahr von Deadlocks.
  `MPI_Sendrecv` kombiniert Senden und Empfangen deadlocksicher in einem Aufruf; `MPI_Probe` ermöglicht das Inspizieren einer Nachricht vor dem eigentlichen Empfang.
- **Nicht-blockierende Kommunikation** mit `MPI_Isend` und `MPI_Irecv` ermöglicht es, Kommunikation und Berechnung zu überlappen und Deadlocks zu vermeiden.
- **Kollektive Operationen** wie Barrier, Broadcast, Scatter/Gather und Reduce vereinfachen häufige Kommunikationsmuster und sind in vielen MPI-Implementierungen effizienter als eine manuelle Umsetzung mit Send/Recv.
- Zur **Leistungsmessung** steht `MPI_Wtime` zur Verfügung; das Maximum der lokalen Laufzeiten über alle Prozesse liefert die Gesamtlaufzeit.
- **Kommunikatoren** ermöglichen die Gruppierung von Prozessen und die Trennung von Kommunikationsbereichen, z. B. in Bibliotheken oder hybriden Programmen.
:::

## Lösungen der Selbsttestaufgaben

:::{dropdown} Lösung Selbsttestaufgabe 1
Siehe Quelltext {ref}`lst:mpisend` und {ref}`lst:mpibsend`.
:::


```{code-block} c
:label: lst:mpisend
:caption: Lösung mit `MPI_Send`
int send_size = 8192;
int rank, size;
MPI_Comm_rank(MPI_COMM_WORLD, &rank);
MPI_Comm_size(MPI_COMM_WORLD, &size);
char *send_buf = (char *)malloc(send_size);
char *recv_buf = (char *)malloc(send_size);
if (rank == 0) {
  MPI_Send(send_buf, send_size, MPI_CHAR, 1, 0xa, MPI_COMM_WORLD);
  MPI_Recv(recv_buf, send_size, MPI_CHAR, 2, 0xc, MPI_COMM_WORLD,
           MPI_STATUS_IGNORE);
}
if (rank == 1) {
  MPI_Recv(recv_buf, send_size, MPI_CHAR, 0, 0xa, MPI_COMM_WORLD,
           MPI_STATUS_IGNORE);
  MPI_Send(send_buf, send_size, MPI_CHAR, 2, 0xb, MPI_COMM_WORLD);
}
if (rank == 2) {
  MPI_Recv(recv_buf, send_size, MPI_CHAR, 1, 0xb, MPI_COMM_WORLD,
           MPI_STATUS_IGNORE);
  MPI_Send(send_buf, send_size, MPI_CHAR, 0, 0xc, MPI_COMM_WORLD);
}
free(send_buf);
free(recv_buf);
}
```


```{code-block} c
:label: lst:mpibsend
:caption: Lösung mit `MPI_Bsend`
int rank, size;
MPI_Comm_rank(MPI_COMM_WORLD, &rank);
MPI_Comm_size(MPI_COMM_WORLD, &size);
int free_size;
char *send_buf = (char *)malloc(send_size);
char *recv_buf = (char *)malloc(send_size);
char *bsend_buffer;
int left = (size - 1 + rank) % size;
int right = (rank + 1) % size;
bsend_buffer = (char *)malloc(
    send_size + MPI_BSEND_OVERHEAD); // Allokiere Speicher zum Senden.
MPI_Buffer_attach(bsend_buffer, size + MPI_BSEND_OVERHEAD);
MPI_Bsend(send_buf, send_size, MPI_CHAR, right, 0xa, MPI_COMM_WORLD);
MPI_Recv(recv_buf, send_size, MPI_CHAR, left, 0xa, MPI_COMM_WORLD,
         MPI_STATUS_IGNORE);
MPI_Buffer_detach(&bsend_buffer, &free_size);
free(send_buf);
free(recv_buf);
free(bsend_buffer);
```


:::{dropdown} Lösung Selbsttestaufgabe 2
Die Ring-Kommunikation mit `MPI_Sendrecv` benötigt einen separaten Empfangspuffer, da Sende- und Empfangspuffer verschieden sein müssen.
Nach dem Sendrecv wird der empfangene Inhalt per `memcpy` in den Vektorpuffer kopiert.
Alternativ lässt sich `MPI_Sendrecv_replace` verwenden, das denselben Puffer für beide Richtungen nutzt und das Kopieren überflüssig macht.

  ```{code-block} c
  :caption: Ring-Kommunikation mit MPI_Sendrecv
  double *recv_buffer = (double *)malloc(n / 4 * sizeof(double));
  erg = 0;
  left  = (4 - 1 + rank) % 4;
  right = (rank + 1) % 4;
  for (runde = 0; runde <= 3; runde++) {
    offset = (rank + runde) % 4;
    for (i = 0; i < n / 4; i++) {
      erg += matrixzeile[offset * n / 4 + i] * vektor[i];
    }
    MPI_Sendrecv(vektor,      n / 4, MPI_DOUBLE, right, runde,
                 recv_buffer, n / 4, MPI_DOUBLE, left,  runde,
                 MPI_COMM_WORLD, MPI_STATUS_IGNORE);
    memcpy(vektor, recv_buffer, n / 4 * sizeof(double));
  }
  free(recv_buffer);
  ```


  ```{code-block} c
  :caption: Ring-Kommunikation mit MPI_Sendrecv_replace
  erg = 0;
  left  = (4 - 1 + rank) % 4;
  right = (rank + 1) % 4;
  for (runde = 0; runde <= 3; runde++) {
    offset = (rank + runde) % 4;
    for (i = 0; i < n / 4; i++) {
      erg += matrixzeile[offset * n / 4 + i] * vektor[i];
    }
    MPI_Sendrecv_replace(vektor, n / 4, MPI_DOUBLE,
                         right, runde, left, runde,
                         MPI_COMM_WORLD, MPI_STATUS_IGNORE);
  }
  ```
:::


:::{dropdown} Lösung Selbsttestaufgabe 3
Wenn wir ein normales `MPI_Send` verwenden würden, würden wir schnell in einen Deadlock kommen.
Eine Möglichkeit, dies zu lösen, wäre ein zirkuläres Senden zu verwenden, wie oben, bei dem nur Prozess 0 das Senden vor dem Empfangen aufruft, oder die Verwendung von asynchronen Operationen.


  ```{code-block} c
  :caption: Funktion zur Matrixmultiplikation mit variablen Größen
  double *matrix_vector_multiply(size_t n, size_t m, double *matrix,
                                 double *vektor) {
    int rank, size;
    MPI_Comm_rank(MPI_COMM_WORLD, &rank);
    MPI_Comm_size(MPI_COMM_WORLD, &size);
    size_t local_n = n / size;
    size_t local_m = m / size;
    double *erg = (double *)malloc(sizeof(double) * local_n);
    int left = (size - 1 + rank) % size;
    int right = (rank + 1) % size;
    void *bsend_buffer =
        malloc(local_n * sizeof(double) +
               MPI_BSEND_OVERHEAD) for (int runde = 0; runde < size; runde++) {
      int offset = (rank + runde) % size;
      for (int j = 0; j < local_m; j++) {
        for (int i = 0; i < local_n; i++) {
          erg[j] += matrix[j * n + offset * local_n + i] * vektor[i];
        }
      }
      MPI_Buffer_attach(bsend_buffer,
                        local_n * sizeof(double) + MPI_BSEND_OVERHEAD);
      MPI_Bsend(vektor, local_n, MPI_DOUBLE, right, runde, MPI_COMM_WORLD);
      MPI_Recv(vektor, local_n, MPI_DOUBLE, left, runde, MPI_COMM_WORLD,
               MPI_STATUS_IGNORE);
      MPI_Buffer_detach(&bsend_buffer, &free_size);

    }
    free(bsend_buffer);
    return erg;
  }
  ```
:::


:::{dropdown} Lösung Selbsttestaufgabe 4
  ```{code-block} c
  :caption: Lösung mit `MPI_Isend`
  double *matrix_vector_multiply(size_t n, size_t m, double *matrix,
                                 double *vektor)
  {
    int rank, size;
    MPI_Comm_rank(MPI_COMM_WORLD, &rank);
    MPI_Comm_size(MPI_COMM_WORLD, &size);
    MPI_Request srequest;
    MPI_Request rrequest;
    size_t local_n = n/size ;
    size_t local_m = m/size;
    double *erg = (double *)malloc(sizeof(double) * local_n);
    for (int i =0; i<local_n; i++) erg[i] =0;
    int left = (size - 1 + rank) % size;
    int right = (rank + 1) % size;
    double *vektor1 = vektor;
    double *vektortmp = (double*)malloc(sizeof(double)*local_n);
    double *vektor2 = vektortmp;

  for (int runde = 0; runde < size; runde++) {
      int offset = (rank + runde) % size;
      for (int j = 0; j < local_m; j++) {
        for (int i = 0; i < local_n; i++) {
          erg[j] += matrix[j * n + offset * local_n + i] * vektor1[i];
        }
      }
      MPI_Irecv(vektor2, local_n, MPI_DOUBLE, left, runde, MPI_COMM_WORLD,
                &rrequest);
      MPI_Isend(vektor1, local_n, MPI_DOUBLE, right, runde, MPI_COMM_WORLD,
                &srequest);
      MPI_Wait(&rrequest, MPI_STATUS_IGNORE);
      MPI_Wait(&srequest, MPI_STATUS_IGNORE);
      double *tmp;
      tmp = vektor2;
      vektor2 = vektor1;
      vektor1 = tmp;
    }
    free(vektortmp);

    return erg;
  }
  ```
:::


:::{dropdown} Lösung Selbsttestaufgabe 5
Für Allgather gilt: $sendcount \cdot sizeof(sendtype) \cdot procs = 5 \cdot 8 \cdot 16 = 640$ Byte.
Für Gather gilt: Der Wurzel-Prozess braucht einen Puffer von 640 Byte, bei allen anderen Prozessen wird kein Puffer benötigt.
Für AlltoAll gilt das gleiche wie für Allgather.
Allerdings muss bei Allgather und bei Gather der Sende-Puffer nur $sendcount \cdot sizeof(sendtype)$= 40 Byte groß sein, während bei Alltoall der Sende- und der Empfangspuffer die gleiche Größe haben.
:::


:::{dropdown} Lösung Selbsttestaufgabe 6
Siehe Quelltext {ref}`lst:matrow`, {ref}`lst:matcol1` und {ref}`lst:matcol2`.
:::


```{code-block} c
:label: lst:matrow
:caption: Die Matrix wird zeilenweise verteilt.
double *distribute_matrix_row(double *&Ain, size_t n, size_t m, int root) {
  int size, rank;
  MPI_Comm_rank(MPI_COMM_WORLD, &rank);
  MPI_Comm_size(MPI_COMM_WORLD, &size);
  size_t local_cols = n / size;
  double *local_part = (double *)malloc(m * local_cols * sizeof(double));
  MPI_Scatter(Ain, local_cols * m, MPI_DOUBLE, local_part, local_cols * m,
              MPI_DOUBLE, root, MPI_COMM_WORLD);
  return local_part;
}
```


```{code-block} c
:label: lst:matcol1
:caption: Die Matrix wird transponiert und spaltenweise verteilt.
double *transpose_matrix(double *Ain, size_t n, size_t m) {
  double *out = (double *)malloc(sizeof(double) * n * m);
  for (int i = 0; i < m; i++) {
    for (int j = 0; j < n; j++) {
      out[i + m * j] = Ain[n * i + j];
    }
  }
  free(Ain);
  return out;
}

double *distribute_matrix_col1(double *&Ain, size_t n, size_t m, int root) {
  int size, rank;
  MPI_Comm_rank(MPI_COMM_WORLD, &rank);
  MPI_Comm_size(MPI_COMM_WORLD, &size);
  size_t local_cols = n / size;
  if (rank == root) {
    Ain = transpose_matrix(Ain, n, m);
  }
  double *local_part = (double *)malloc(m * local_cols * sizeof(double));
  MPI_Scatter(Ain, local_cols * m, MPI_DOUBLE, local_part, local_cols * m,
              MPI_DOUBLE, root, MPI_COMM_WORLD);
  return transpose_matrix(local_part, m, local_cols);
}
```


```{code-block} c
:label: lst:matcol2
:caption: Die Matrix wird spaltenweise verteilt
double *distribute_matrix_col2(double *&Ain, size_t n, size_t m, int root) {
  int size, rank;
  MPI_Comm_rank(MPI_COMM_WORLD, &rank);
  MPI_Comm_size(MPI_COMM_WORLD, &size);
  size_t local_cols = n / size;
  double *local_part = (double *)malloc(m * local_cols * sizeof(double));
  for (int i = 0; i < m; i++) {
    MPI_Scatter(Ain + i * n, local_cols, MPI_DOUBLE,
                local_part + local_cols * i, local_cols, MPI_DOUBLE, root,
                MPI_COMM_WORLD);
  }
  return local_part;
}
```

[^1]: Allerdings ist es so, dass MPI vor allem verwendet wird, wenn Programme nicht auf dem gleichen Knoten eines Clusters laufen
[^2]: Thread-Sicherheit bedeutet, dass das Interface von verschiedenen Threads parallel genutzt werden kann, ohne dass es Konflikte gibt.
[^3]: In diesem Fall versteht man unter einem Wrapper ein Skript, welches den Compiler aufruft, aber vorher und nachher andere Befehle ausführt
[^4]: Das ist besser als NULL, da je nach Implementierung ein NULL zu einem Fehler führen kann.
[^5]: <https://www.open-mpi.org/>
[^6]: <https://www.mpich.org/>
[^7]: <https://software.intel.com/en-us/mpi-library>
[^8]: <http://mvapich.cse.ohio-state.edu/>