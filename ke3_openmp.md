# Programmieren mit gemeinsamem Speicher: OpenMP

:::{admonition} Lernziele
Nach diesem Kapitel können Sie:
- das Fork-Join-Modell von OpenMP erklären und den Unterschied zwischen Threads und Prozessen beschreiben,
- einfache OpenMP-Programme mit der `parallel`- und der `for`-Direktive schreiben und kompilieren,
- die Konstrukte `sections`, `single` und `masked` zur Arbeitsverteilung einsetzen,
- den Unterschied zwischen geteilten (`shared`) und privaten (`private`) Variablen erläutern und die Klauseln `firstprivate`, `lastprivate`, `default` sowie `reduction` korrekt anwenden,
- Wettlaufsituationen (Race Conditions) erkennen und durch Barrieren, kritische Abschnitte oder atomare Operationen vermeiden,
- die Anzahl der Threads über Umgebungsvariable, Bibliotheksfunktion und Klausel steuern,
- die Scheduling-Strategien `static`, `dynamic` und `guided` vergleichen und situationsabhängig auswählen.
:::

Nachdem wir uns mit den Grundlagen und den Gründen für parallele Architekturen und das parallele Programmieren beschäftigt haben, wollen wir uns nun einem parallelen Programmiermodell widmen. OpenMP *(Open Multi-Processing)*.

Die OpenMP-API wurde entwickelt, um eine portable parallele Programmierung für Computerarchitekturen mit gemeinsamem Speicher zu ermöglichen.
Die Entwicklerinnen und Entwickler von OpenMP wollten dabei einen Ansatz bereitstellen, der relativ einfach zu erlernen und anzuwenden ist.
Daher wurde eine API entworfen, die einen *inkrementellen* Ansatz zur Parallelisierung eines bestehenden Codes ermöglicht.
Das bedeutet, dass OpenMP es erlaubt, nur Teile eines Programms zu parallelisieren, während die anderen Teile weiterhin sequenziell ausgeführt werden.

So ist es möglich, auch umfangreiche Programme schrittweise zu parallelisieren.
Dies steht im Gegensatz zur Alles-oder-nichts-Umwandlung eines gesamten Programms in einem einzigen Schritt, wie sie typischerweise von anderen parallelen Programmierparadigmen verlangt wird.

Ein weiteres Ziel war, dass Entwicklerinnen und Entwickler mit einem einzigen Quellcode arbeiten können. Wenn eine einzige Sammlung von Quelldateien den Code sowohl für die serielle als auch für die parallele Version eines Programms enthält, wird die Programmpflege erheblich vereinfacht.
Diese Ziele haben maßgeblich zur aktuellen Form der OpenMP-API beigetragen, auch wenn die Realität paralleler Programme häufig anders aussieht, wie wir später noch sehen werden.

OpenMP ist durch eine Sammlung von *Compiler-Direktiven*, *Bibliotheksroutinen* und *Umgebungsvariablen* definiert, welche die Parallelität in C-, C++- und Fortran-Programmen ermöglichen.
Da sehr viele Compiler die OpenMP-API unterstützen, bietet OpenMP ein Modell für die parallele Programmierung, das über Architekturen verschiedener Hersteller hinweg portabel ist.
Dadurch soll es den Nutzerinnen und Nutzern ermöglicht werden, parallele Programme zu erstellen, zu verwalten, zu debuggen und zu analysieren, die portabel auf verschiedenen Systemen laufen können.

Die *Compiler-Direktiven* (Pragmas) erweitern C, C++ und Fortran um verschiedene Konstrukte, die verschiedene Modelle zur Parallelisierung anbieten.
Gleichzeitig bieten sie Unterstützung für die gemeinsame Nutzung und die Privatisierung von Daten an, auf die wir später noch genauer eingehen werden.

Der Compiler nimmt bei OpenMP  eine sehr wichtige Rolle ein: Er wandelt den Code - mit Hilfe der direktiven - in einen Multi-Threaded Code um, der z.B. in Linux oft mit POSIX-Threads umgesetzt wird. Dies ist jedoch für die Programmiererin transparent. Das bedeutet, dass sich der Programmierer mit vielen Dingen, wie dem Erzeugen von Threads, nicht selbst befassen muss, dies wird durch OpenMP übernommen.

Die *Bibliotheksroutinen* ermöglichen die Abfrage bestimmter Informationen zur Laufzeit und erlauben die Steuerung der OpenMP Laufzeitumgebung.
Viele Einstellungen und das Verhalten können zudem über *Umgebungsvariablen* festgelegt werden.

Die Compiler, die die OpenMP-API unterstützen, enthalten oft Kommandozeilenoptionen, um die Interpretation einiger oder aller OpenMP-Direktiven zu aktivieren oder zu deaktivieren.

Auf diese Punkte werden wir in den folgenden Abschnitten genauer eingehen.

## Eine kurze Geschichte von OpenMP
Da die Entwicklung von parallelen Programmiermodellen auch eng mit der Entwicklung paralleler Architekturen zusammenhängt, geben wir hier ein kurzer Überblick über die Geschichte von OpenMP.

In den 1980er Jahren kamen die ersten sogenannten SMP-Maschinen (*Symmetric Multi Processor*) verschiedener Händler auf den Markt.
Diese Händler stellten dazu jeweils eine spezielle Notation zur Verfügung, um zu spezifizieren, wie die Arbeit eines Programms auf die einzelnen Prozessoren eines SMPs aufgeteilt werden sollte und wie die Zugriffe auf den gemeinsamen Speicher organisiert werden sollten.
Die Notation erfolgte hauptsächlich in Form von speziellen Anweisungen oder Direktiven, die zu bestehenden seriellen Programmen hinzugefügt werden konnten.

Der Compiler verwendete diese Informationen, um den eigentlichen Code für die Ausführung durch jeden Prozessor zu erstellen.
Obwohl diese Strategie funktionierte, hatte sie den offensichtlichen Nachteil, dass ein Programm, das für einen SMP geschrieben wurde, nicht notwendigerweise auf einem anderen Prozessor ausgeführt werden konnte.

Gegen Ende der 1980er Jahre begannen daher Hersteller zusammenzuarbeiten, um diesen Zustand zu verbessern.
Eine informelle Gruppe von Hardwareherstellern namens *Parallel Computing Forum (PCF)* einigte sich auf eine Reihe von Richtlinien zur Spezifikation von *Schleifenparallelität* in Fortran-Programmen; die Arbeit wurde 1991 veröffentlicht.
Dazu wurde ein offizielles ANSI-Unterkomitee namens *X3H5* gegründet, um einen ANSI-Standard auf Basis des PCF zu entwickeln.
Ein Dokument für den neuen Standard wurde 1994 entworfen, aber nie offiziell verabschiedet.
Das Interesse an PCF und X3H5 schwand mit dem Aufkommen anderer Arten von Parallelrechnern, vor allem Rechnern mit verteiltem Speicher, die einen skalierbaren und kostengünstigeren Ansatz für die parallele Programmierung versprachen.

Das war jedoch nur ein vorübergehender Rückschlag, denn SMP-Maschinen gewannen in den 1990ern wieder an Bedeutung.
OpenMP wurde schließlich durch das *OpenMP Architecture Review Board (ARB)* definiert, einer Gruppe von Hardwareanbietern, die sich in der zweiten Hälfte der 1990er Jahre zusammenschlossen, um ein gemeinsames Mittel zur Programmierung eines breiten Bereichs von SMP-Architekturen zu schaffen.
Dabei basiert OpenMP auf der früheren PCF-Arbeit.

Die erste Version, bestehend aus einer Reihe von Direktiven, die mit Fortran verwendet werden konnte, wurde Ende 1997 der Öffentlichkeit vorgestellt.
Kurz darauf erschienen die ersten OpenMP-Compiler.
Seitdem wurden Bindungen für C und C++ eingeführt und der Satz der Funktionen wurde erweitert.
Heute sind Compiler für praktisch alle SMP-Plattformen verfügbar.
Die Anzahl der Anbieter, die an der Pflege und Weiterentwicklung der Funktionen beteiligt sind, ist gewachsen.
Heute gehören fast alle großen Computerhersteller, große Compiler-Firmen, mehrere National Labs und Forschungsgruppen der ARB an.

Einer der größten Vorteile von OpenMP ist, dass die ARB weiterhin daran arbeitet, sicherzustellen, dass OpenMP relevant bleibt, auch wenn sich die Computertechnologie weiterentwickelt.
OpenMP wird behutsam, aber aktiv weiterentwickelt, und es werden weiterhin Funktionen zur Aufnahme in den Standard vorgeschlagen.
Anwendungen leben weitaus länger als Computerarchitekturen und Hardwaretechnologien; und im Allgemeinen sind Anwendungsentwicklerinnen und -entwickler darauf bedacht, Programmiersprachen zu verwenden, von denen sie glauben, dass sie noch viele Jahre lang unterstützt werden.

Der OpenMP-Standard ist inzwischen so umfangreich und vielseitig, dass es den Rahmen dieses Kurses sprengen würde, alles vorzustellen.
Wir wollen daher hier nur auf die wichtigsten und am weitesten verbreiteten Funktionen eingehen.

## Das Fork-Join-Modell von OpenMP
OpenMP parallelisiert in der Regel mit *Threads*, wir wollen im folgenden erläutern, was dies bedeutet.

Zu Beginn eines (parallelen) Programms erstellt das Betriebssystem *einen Prozess* und weist diesem Prozess einige Ressourcen zu, einschließlich Speicher.
Wenn mehrere Threads zusammenarbeiten, um ein Programm auszuführen, teilen sie sich bestimmte Ressourcen, einschließlich des Adressraums (also auch den Speicher) des entsprechenden Prozesses. Dies ist ein wichtiger Unterschied zu parallelen Prozessen, die – zumindest nicht von Haus aus – nicht über einen gemeinsamen Speicherbereich verfügen. Wenn zwei Prozesse auf dem gleichen System arbeiten, greifen diese auch auf die gleiche Speicher-Ressource zu (wenn auch auf Unterschiedliche Bereiche). Durch Konstrukte wie Shared Memory ist es auch möglich, dass zwei Prozesse auf den gleichen Speicherbereich zuzugreifen. Der große Unterschied zu Threads ist jedoch, dass sie hier über getrennte *Adressräume* arbeiten, während sich Threads den gleichen Adressraum teilen.

Ein einzelner Thread benötigt nur sehr wenige eigene Ressourcen, im Gegensatz zu eigenständigen Prozessen: einen Programmzähler und einen Bereich im Speicher zum Speichern von Variablen, die für ihn spezifisch (privat) sind.

Mehrere Threads können über Kontextwechsel auf einem einzigen Prozessor oder Kern ausgeführt werden; sie können aber auch gleichzeitig auf mehreren Prozessoren oder Kernen laufen, um ein paralleles Programm auszuführen.
Wichtig ist jedoch, dass alle Threads eines Prozesses einen gemeinsamen Adressraum haben, d.h. dass der größte Teil des Speicherbereichs zwischen den Threads geteilt wird.
Dabei verwenden die Threads auch die gleichen Adressen für diesen Speicherbereich, anders als es notwendigerweise bei geteilten Speicher zwischen Prozessen der Fall ist.

Sogenannte Multithreading-Programme können auf verschiedene Arten geschrieben werden (z. B. mit POSIX-Threads), von denen einige komplexe Interaktionen zwischen Threads erlauben, dadurch aber auch die Gefahren von *Deadlocks* oder *Race-Conditions* erhöhen [^1].
OpenMP versucht, die Programmierung zu vereinfachen und den Benutzerinnen und Benutzern zu helfen, eine Reihe von möglichen Programmierfehlern zu vermeiden, indem es einen strukturierten Ansatz bietet.

:::{figure} Bilder/forkjoin.png
:figclass: margin
:label: fig:openmp:fork

Fork-Join-Modell von OpenMP
:::

Ein OpenMP-Programm läuft nach dem sogenannten *Fork-Join-Programmiermodell* ab, dargestellt in Abbildung {ref}`fig:openmp:fork`.
Bei diesem Ansatz beginnt das Programm wie ein serielles Programm mit einem einzelnen Thread.
Der Thread, der diesen Code ausführt, wird als initialer Thread bezeichnet.
Wenn ein Thread während der Programmausführung auf ein paralleles OpenMP-Konstrukt trifft, erstellt er ein Team von Threads (dies ist der Fork).
Er selber wird der Master des Teams und arbeitet mit den anderen Mitgliedern des Teams zusammen, um den von dem Konstrukt eingeschlossenen Code auszuführen.
Am Ende des parallelen Konstrukts macht nur der ursprüngliche Thread oder Master des Teams weiter; alle anderen brechen ab (dies ist das Join). Aus Performance-Gründen werden heute im Hintergrund die Threads nicht mehr notwendigerweise abgebrochen, sondern nur Schlafen gelegt, um in der nächsten Phase nicht mehr neu erzeugt werden zu müssen.

Jeder Teil des Codes, der von mehreren Threads bearbeitet wird, wird als parallele Region bezeichnet.

## Ein einfaches Beispiel
Wir wollen nun mit einem einfachen Beispiel beginnen und betrachten dazu das folgende Programm in Quelltext {ref}`lst:OMP:simple`, das mit OpenMP parallelisiert ist.


```{code-block} c
:label: lst:OMP:simple
:caption: Ein einfaches OpenMP-Programm
#include <omp.h>
#include <stdio.h>
int main(int argc, char *argv[]) {
  printf("Master-Thread\n");
#pragma omp parallel
  { printf("Slave-Thread %d\n", omp_get_thread_num()); }
  printf("Wieder Master-Thread\n");
  return 0;
}
```

In der zweiten Zeile wird der Header für OpenMP eingebunden (`omp.h`). Dieser wird benötigt, um die API-Funktionen von OpenMP zu verwenden, wie z.B. die Funktion `omp_get_thread_num()`, welche in der `printf-`Routine aufgerufen wird.
Mit der *Compiler-Direktive* `#pragma omp parallel` wird eine *parallele Region* gestartet. Alles, was in dieser Region steht (in dem Beispiel durch die geschweiften Klammern verdeutlicht), wird von mehreren Threads parallel ausgeführt. Dies wird durch die Direktive `parallel` bewirkt.

Die Funktion `omp_get_thread_num()` wird innerhalb des parallelen Blocks aufgerufen.
Jeder Thread in OpenMP hat eine eindeutige Identifikationsnummer, die durch diese Funktion zurückgegeben wird.
Die OpenMP-Funktionen sind jedoch auch außerhalb von parallelen Regionen aufrufbar.

```{code-block} c
:label: lst:ompout1
:caption: Ausgabe des einfachen OpenMP-Programms
Master-Thread
Slave-Thread 3
Slave-Thread 2
Slave-Thread 0
Slave-Thread 1
Wieder Master-Thread
```

Wird dieses Programm mit vier Threads [^2] ausgeführt, ist eine mögliche Ausgabe in Quelltext {ref}`lst:ompout1` dargestellt.
In welcher Reihenfolge dabei die parallelen Threads etwas ausgeben, kann sich von Ausführung zu Ausführung unterscheiden; daher kann die Ausgabe durchaus etwas anders aussehen.

### Kompilieren von OpenMP-Programmen

(tab:OpenMP:Compiler)=
**Compiler-Flags für OpenMP**


| Compiler | Flag |
| --- | --- |
| gcc | -fopenmp |
| icc | Windows: -Qopenmp<br>Linux/macOS: -qopenmp oder -fiopenmp |
| clang | -fopenmp |
| XLI | -qsmp=omp |

Wie wir in dem Beispiel oben gesehen haben, gibt es in OpenMP Direktiven, welche (in C oder C++) durch `#pragma` `omp` eingeleitet werden, und Bibliotheksfunktionen.

Damit man ein OpenMP-Programm kompilieren kann, muss ein entsprechendes Compiler-Flag gesetzt werden, das bei unterschiedlichen Compilern unterschiedlich aussehen kann.
In der Tabelle {ref}`tab:OpenMP:Compiler` sind die Flags für die verbreitetsten Compiler dargestellt.
[^3]

Um also unser Programm von oben mit dem Gnu-Compiler zu kompilieren (wenn es unter `omp_test.c` abgespeichert ist), muss ich den Compiler wie in Quelltext {ref}`lst:openMPcompile` dargestellt aufrufen.

```{code-block} c
:label: lst:openMPcompile
:caption: Kompilieren des einfachen OpenMP-Programms
gcc -fopenmp -o omp_test omp_test.c
```

Da ein Ziel von OpenMP war, dass man den gleichen Code sowohl für serielle als auch für parallele Programme verwenden kann, werden die Direktiven ignoriert, wenn das Programm ohne das entsprechende Flag kompiliert wird.
In diesem Fall erhält man also ein serielles Programm.

Würden wir aber unser Programm oben versuchen, ohne das Flag zu kompilieren, würden wir einen Fehler bekommen, der z.
B. aussieht wie in Quelltext {ref}`lst:omperror` dargestellt.


```{code-block} c
:label: lst:omperror
:caption: Compiler-Fehler
openmp_test.c:(.text+0x1c): undefined reference to `omp_get_thread_num'
```

Das Problem ist, dass die Bibliotheksfunktion, `omp_get_thread_num()`, nicht gefunden werden kann, also das Linken des Programms nicht funktioniert.

In der Praxis löst man dieses Problem oft, indem man durch das Makro `#ifdef _OPENMP`  ein bestimmtes Verhalten ein- oder ausschaltet. Das Makro ist dann definiert, wenn der Compiler mit dem OpenMP Flag aufgerufen wird. Sonst wird alles, was zwischen dem `#ifdef _OPENMP` und `#endif` steht, vom Compiler ignoriert.  Man könnte also Quelltext {ref}`lst:OMP:simple` so abwandeln, dass die Funktion nur aufgerufen wird, wenn OpenMP durch die Verwendung des Compilerflags aktiviert ist.
Das ist in dem Beispiel in Quelltext {ref}`lst:OMP:Makro1` dargestellt[^4].
Dieses Programm ließe sich sowohl mit als auch ohne das omp-Flag kompilieren.

```{code-block} c
:label: lst:OMP:Makro1
:caption: Ein einfaches OpenMP-Programm mit Makros
#include <omp.h>
#include <stdio.h>
int main(int argc, char *argv[]) {
  printf("Master-Thread\n");
#pragma omp parallel
  {
    int num = 0;
#ifdef _OPENMP
    num = omp_get_thread_num();
#endif
    printf("Slave-Thread %d\n", num);
  }
  printf("Wieder Master-Thread\n");
  return 0;
}
```

Eine andere Möglichkeit, gerade wenn man viele Stellen im Code hat, in welcher die Funktionen aufgerufen werden, ist, diese zu Beginn selbst durch Makros zu definieren.
Man könnte also in dem Beispiel  {ref}`lst:OMP:simple` die zweite Zeile durch die in {ref}`lst:omp:Makro2` ersetzen, um Code zu erhalten, der sich sowohl mit als auch ohne OpenMP-Unterstützung kompilieren lässt.

```{code-block} c
:label: lst:omp:Makro2
:caption: Definition der OpenMP-Funktionen durch Makros
#ifdef _OPENMP
#include <omp.h>
#else
#define omp_get_thread_num() 0
#endif
```

## Direktiven für OpenMP
Nachdem wir ein erstes Beispiel kennengelernt haben, wollen wir nun die einzelnen Elemente von OpenMP noch einmal Schritt für Schritt vorstellen.

Für C- und C++-Programme werden von der OpenMP-API Pragmas bereitgestellt, um die Parallelität zu ermöglichen.
Das erste Pragma, *parallel*, haben wir schon kennengelernt.
In OpenMP werden diese als Direktiven bezeichnet.
Sie beginnen immer mit `#pragma omp`, gefolgt von einem bestimmten Schlüsselwort, das die Direktive identifiziert. Darauf können eine oder mehrere sogenannte *Klauseln* folgen, die jeweils durch ein Komma getrennt sind.
Diese Klauseln werden verwendet, um das Verhalten zu spezifizieren oder die parallele Ausführung zu steuern.
Wir werden einige dieser Klauseln später kennenlernen.
Die Direktive sollte immer in einer eigenen Zeile stehen.
Die allgemeine Form einer Direktive ist in Quelltext {ref}`lst:OMP:pragma` dargestellt.


```{code-block} c
:label: lst:OMP:pragma
:caption: Aufbau eines Pragmas in OpenMP
#pragma omp directive-name [clause[[,] clause]. . . ]
```

Bei sehr langen Direktiven kann das Standardfortsetzungssymbol (Backslash, \) verwendet werden, um in eine neue Zeile zu gehen.
Dies kann auch zu einer besseren Lesbarkeit beitragen, indem lange Pragma-Sequenzen in kleinere Blöcke unterteilt werden.
Leerzeichen (Leerzeichen und Tabulatorzeichen) können vor und nach dem `#` eingefügt werden und sollten zwischen den Wörtern verwendet werden.
OpenMP-Direktiven in C/C++ unterscheiden zwischen Groß- und Kleinschreibung.

### Die Direktive `parallel `
Die wichtigste Direktive haben wir schon kennengelernt: `parallel`.
Alles, was in dem Block unter dieser Direktive steht, wird von mehreren Threads parallel ausgeführt.

Dabei ist es wichtig, dass man die Arbeit zwischen diesen Threads auch richtig aufteilt.
Nehmen wir als  einfaches Beispiel  erneut eine Vektoraddition:

$$
\left[ {
        \begin{array}{c} a_{0} \\ a_{1} \\ \vdots \\ a_{n}
        \end{array}
      }\right] + \left[ {
        \begin{array}{c} b_{0} \\ b_{1} \\ \vdots \\ b_{n}
        \end{array}
      } \right] =\left[ {
        \begin{array}{c} a_{0}+b_{0} \\ a_{1}+b_{1} \\ \vdots \\ a_{n}+b_{n}
        \end{array}
      } \right]
$$

Die **falsche** parallele Implementierung einer solchen Addition könnte z.
B. so aussehen wie in Quelltext {ref}`lst:omp:forfalsch` dargestellt.

```{code-block} c
:label: lst:omp:forfalsch
:caption: Falsche Parallelisierung einer Vektoraddition
#pragma omp parallel
{
  for (int i = 0; i < N; i++) {
    c[i] = a[i] + b[i];
  }
}
```

Wenn man dieses Programm mit mehreren Threads ausführt, ist es sehr wahrscheinlich nicht schneller als mit einem Thread, wahrscheinlich sogar langsamer. Allerdings wäre das Ergebnis in diesem Fall nach wie vor richtig.

Der Grund dafür ist, dass jeder Thread die gesamte Vektoraddition durchführt, da wir die Arbeit *nicht* zwischen den Threads aufgeteilt haben.

```{code-block} c
:caption: Thread-ID
:label: lst:ompnum1
omp_get_thread_num()
```

```{code-block} c
:caption: Anzahl der Threads
:label: lst:ompnum2
omp_get_num_threads()
```

Um dies zu erreichen, brauchen wir zwei Funktionen aus der OpenMP API: Die Funktion `omp_get_thread_num()` kennen wir  bereits; diese gibt aus, welche Thread-ID der aufrufende Thread hat. Die Funktion `omp_get_num_threads()` gibt die Anzahl der Threads, die aktuell aktiv sind, zurück.
Wird diese Funktion außerhalb einer parallelen Region aufgerufen, gibt sie immer $1$ zurück.
Mit diesen beiden Funktionen können wir nun die Arbeit zwischen den Threads aufteilen; dies ist als Beispiel in Quelltext {ref}`lst:omp:forrichtig` dargestellt.
Dabei bekommt der erste Thread die ersten $n$ Elemente, der zweite Thread den zweiten Teil und so weiter.

:::{figure} Bilder/blockwise.png
:figclass: margin
:label: omp:fig:block

Verteilung blockweise
:::

:::{figure} Bilder/clockwise.png
:figclass: margin
:label: omp:fig:clock

Verteilung nacheinander
:::

Dabei muss auch darauf geachtet werden, dass alle Elemente auf die einzelnen Threads verteilt werden und dass die Grenzen des Arrays nicht überschritten werden.
Wäre zum Beispiel $N=10$, und wir hätten vier Threads, würden bei `n_per_thread=2`  nicht alle Elemente berechnet werden. Würde man stattdessen  `n_per_thread=3` setzen, würden die Threads 2 und 3 in ihrer letzten Iteration versuchen, auf nicht existierende Werte zuzugreifen.


```{code-block} c
:label: lst:omp:forrichtig
:caption: Parallele Vektoraddition
#pragma omp parallel
{
  int n_per_thread = N / omp_get_num_threads();
  if (N % omp_get_num_threads() != 0) {
    n_per_thread += 1;
  }
  int start = n_per_thread * omp_get_thread_num();
  int end = min(N, start + n_per_thread);
  for (int i = start; i < end; i++) {
    c[i] = a[i] + b[i];
  }
}
```

Bei einem ausreichend großen Vektor sollte die Performance des parallelen Programms nun schneller sein als die Performance des seriellen Programms.

:::{exercise} Selbsttestaufgabe 1
In Quelltext {ref}`lst:omp:forrichtig` greifen die Threads jeweils blockweise auf die Daten in den Vektoren zu (siehe Abbildung {ref}`omp:fig:block`).
Wie sähe die Schleife aus, wenn die Threads jeweils schrittweise auf die Daten zugreifen würden (siehe Abbildung {ref}`omp:fig:clock`)
:::

:::{exercise} Selbsttestaufgabe 2
Vergleichen sie die Performance der Implementierung aus Quelltext {ref}`lst:omp:forrichtig` und ihre Implementierung aus der ersten Aufgabe.
Welche Version ist schneller?
Warum?


Hinweis: Verwenden Sie ausreichend große Vektoren (z.B. 8192 Elemente), um einen Effekt zu sehen.
:::

### Die Direktive `for`

```{code-block} c
:caption: Direktive for
:label: lst:omp:for1
#pragma omp for
```

In vielen parallelen Programmen, gerade aus dem Bereich des wissenschaftlichen Rechnens, werden `for-`Schleifen verwendet, die parallelisiert werden müssen. Ein typisches Beispiel dafür wurde bereits in Quelltext {ref}`lst:omp:forrichtig` mit der Addition von zwei Vektoren dargestellt.
Um die Parallelisierung solcher Schleifen zu vereinfachen, gibt es die *for*-Direktive, welche automatisch die Elemente einer `for`-Schleife zwischen den Threads verteilt. Dies ist für unser Beispiel in Quelltext {ref}`lst:omp:vec` dargestellt.


```{code-block} c
:label: lst:omp:vec
:caption: Parallele Vektoraddition mit der for-Direktive
#pragma omp parallel
{
#pragma omp for
  for (int i = 0; i < N; i += 1) {
    c[i] = a[i] + b[i];
  }
}
```

Nicht jede `for`-Schleife kann mit OpenMP einfach so parallelisiert werden, da bestimmte Regeln eingehalten werden müssen:

Damit eine `for`-Schleife auf diese Art einfach parallelisiert werden kann, muss sie die folgende Form haben:

```{code-block} c
:caption: for-Schleife
for(var=start;var op end;inkrement)
```

Dabei gilt:
- Die Zählvariable `var` muss vom Typ `(unsigned) int`, `(unsigned) long` oder `(unsigned) long long` sein.
- Die Zählvariable darf sich im Schleifenrumpf nicht ändern.
- Die Anzahl der Schleifendurchläufe muss  sich aus *start*, *end* und *Inkrement*  vorab berechnen lassen.
- `op` darf nur $<$, $<=$, $>$ oder $>=$ sein.
- Das Inkrement darf nur $++$, $--$, $+=$, $-=$ oder $=$ benutzen  und muss die  Variable in jedem Durchlauf um den gleichen Betrag ändern;  Multiplikation und Division sind nicht erlaubt.

Dies ist notwendig, damit die OpenMP-Laufzeit vorher bestimmen kann, wie viele Schleifen durchlaufen werden und welchen Wert die Zählvariable in diesem Schleifendurchlauf hat.
Nur so ist es möglich, die Schleife automatisch auf die Variablen aufzuteilen.
Eine Schleife wie in Quelltext {ref}`lst:omp:notfor` ist daher nicht einfach mit der `for`-Direktive zu parallelisieren, da der Wert von $i$ innerhalb der Schleife verändert wird.


```{code-block} c
:label: lst:omp:notfor
:caption: Diese Schleife ist nicht mit `omp for` parallelisierbar.
for (i = 0; i < N; i++) {
  a[i] += b[i];
  if (a[i] > EPS) {
    i--;
  }
}
```

:::{exercise} Selbsttestaufgabe 3
Warum ist $==$ nicht als Operation für den Vergleich in der for-Schleife erlaubt?
Überlegen Sie dazu, wie wir die Schleife in Quelltext {ref}`lst:omp:forrichtig`  parallelisiert haben.
:::

```{code-block} c
:caption: parallel for
:label: lst:omp:pfor
#pragma omp parallel for
```

Wenn man in einer parallelen Region *nur genau eine* for-Schleife und sonst keine weiteren Code-Abschnitte, die parallel ausgeführt werden sollen, hat, kann man die `for`- und die `parallel`-Direktiven auch einfach mit einer Direktive zusammenfassen.
Dies ist in Quelltext {ref}`lst:omp:pfor2` dargestellt.


```{code-block} c
:label: lst:omp:pfor2
:caption: Parallele Vektoraddition mit der parallel for-Direktive
#pragma omp parallel for
for (int i = 0; i < N; i += 1) {
  c[i] = a[i] + b[i];
}
```

## Weitere Konstrukte zur Arbeitsverteilung
Mit `for`-Schleifen kann man in der Regel nur Probleme parallelisieren, bei denen alle Threads mehr oder weniger das Gleiche, aber auf verschiedenen Daten, zu tun haben. Es gibt jedoch auch Fälle, in denen Threads parallel unterschiedliche, voneinander unabhängige Aufgaben erledigen sollen. Dafür können  *sections* verwendet werden.
Das *sections*-Konstrukt besteht aus zwei Direktiven: Zuerst wird mit `#pragma` `omp` `sections` das Konstrukt eingeleitet, welches parallelisiert werden soll. Danach werden mit der Direktive `pragma` `omp` `section` die einzelnen Abschnitte definiert, welche von den Threads parallel durchgeführt werden können.
[^5]

```{code-block} c
:caption: OpenMP-Sections
:label: lst:omp:section
#pragma omp sections
{
  [#pragma omp section]
  code
    [#pragma omp section
      code ]
}
```

Jeder Abschnitt muss ein strukturierter Codeblock sein, der von den anderen Abschnitten unabhängig ist.
Zur Laufzeit werden die angegebenen Codeblöcke von den Threads im Team ausgeführt.
Jeder Thread führt jeweils einen Codeblock aus, und jeder Codeblock wird genau einmal ausgeführt.
Wenn es weniger Threads als Codeblöcke gibt, führen einige oder alle Threads mehrere Codeblöcke aus.
Wenn es weniger Codeblöcke als Threads gibt, sind die verbleibenden Threads untätig.
Obwohl das Sections-Konstrukt ein allgemeiner Mechanismus ist, der verwendet werden kann, um verschiedene Aufgaben unabhängig parallel voneinander auszuführen, wird es wahrscheinlich am häufigsten verwendet, um Funktions- oder Unterprogrammaufrufe parallel auszuführen.

```{code-block} c
:label: lst:omp:sectionex
:caption: Beispiel für OpenMP-Sections
#pragma omp parallel
{
#pragma omp sections
  {
#pragma omp section
    (void)funcA();
#pragma omp section
    (void)funcB();
  }
}
```

Ein Beispiel dafür ist in Quelltext {ref}`lst:omp:sectionex` gezeigt.
Es fällt sofort auf, dass dadurch die Parallelität auf zwei Threads beschränkt ist.
Wenn zwei oder mehr Threads verfügbar sind, werden die Funktionsaufrufe `funcA` und `funcB` parallel ausgeführt.
Wenn nur ein Thread verfügbar ist, werden auch beide Aufrufe von `funcA` und  `funcB` ausgeführt, allerdings in serieller Reihenfolge.
Beachten Sie, dass nicht festgelegt ist, in welcher Reihenfolge die Abschnitte ausgeführt werden, auch wenn sie seriell ausgeführt werden.
Daher kann `funcB` vor  `funcA` aufgerufen werden.

Je nach der Art der in den verschiedenen Codeblöcken ausgeführten Arbeit und der Anzahl der verwendeten Threads, kann dieses Konstrukt zu einer schlechten Verteilung der Lasten führen.
Dies tritt auf, wenn Threads unterschiedlich viel Arbeit zu erledigen haben und daher unterschiedlich viel Zeit für die Ausführung benötigen.
Ein Ergebnis einer schlechten Verteilung von Lasten ist, dass einige Threads möglicherweise lange auf die nächste Barriere im Programm warten, was bedeutet, dass die Hardwareressourcen nicht effizient genutzt werden.

### Single und Masked

```{code-block} c
:caption: Das Single-Konstrukt
#pragma omp single
```

```{code-block} c
:caption: Das Masked-Konstrukt
#pragma omp masked [filter(thread_nr)]
```

Manchmal kann es notwendig sein, dass in einer parallelen Region ein bestimmter Abschnitt nur genau einmal ausgeführt wird.
In diesem Fall kann das Konstrukt `single` innerhalb einer parallelen Region verwendet werden.
In diesem Fall wird der folgende Codeabschnitt nur von einem einzigen Thread ausgeführt; es steht aber nicht fest, welcher.

Ein Beispiel dafür ist in Quelltext {ref}`lst:omp:single` dargestellt.
Die Idee dahinter ist klar: Nur ein einziger Thread soll ausgeben, wie viele Threads parallel laufen.
Alle anderen Threads warten an einer impliziten Barriere, bis der der Thread, der den Single-Block ausführt, damit fertig ist.


```{code-block} c
:label: lst:omp:single
:caption: Bespiel für das Single-Konstrukt
#pragma omp parallel
{
#pragma omp single
  printf("Derzeit laufen %d Threads \n", omp_get_num_threads());
  // Implizite Barriere
}
```

Als Alternative dazu gibt es das Masked-Konstrukt.
Ohne weitere Angabe wird der folgende Codeabschnitt nur vom primären Thread des Teams (dem Thread mit der ID $0$, früher *Master-Thread* genannt) ausgeführt.
Anders als bei dem Single-Konstrukt gibt es bei `masked` keine implizite Barriere hinter dem Konstrukt; die anderen Threads überspringen den Abschnitt und laufen weiter, ohne zu warten.
Werden die Ergebnisse des Abschnitts danach von anderen Threads benötigt, muss man daher selbst eine Barriere (`#pragma omp barrier`) einfügen.


```{code-block} c
:label: lst:omp:master
:caption: Bespiel für das Masked-Konstrukt
#pragma omp parallel
{
#pragma omp masked
  printf("Ich bin Thread 0, derzeit laufen %d Threads \n",
         omp_get_num_threads());
  // Keine Barriere
}
```

Mit der optionalen Klausel `filter` lässt sich festlegen, welcher Thread den Abschnitt ausführt: Bei `#pragma omp masked filter(2)` ist es der Thread mit der ID $2$.
Ohne `filter` verhält sich `masked` genauso wie `masked filter(0)`.

> **`master` ist veraltet**

In älteren Programmen und Lehrbüchern findet man statt `masked` noch das Konstrukt `#pragma omp master`.
Es entspricht `masked` ohne `filter`-Klausel, gilt aber seit OpenMP 5.1 als veraltet (*deprecated*) und soll in OpenMP 6.0 entfallen.
Für neue Programme sollte daher `masked` verwendet werden; der GCC unterstützt es ab Version 12.

## Wettlaufsituationen

Bevor wir uns mit weiteren Synchronisationsmöglichkeiten und der Gültigkeit von Variablen auseinandersetzen, wollen wir zunächst erläutern, warum dies wichtig ist.
Das Ziel ist es, Wettlaufsituationen um Code zu vermeiden.

Wettlaufsituationen (im Englischen: *race conditions*) sind kritische Situationen in einem parallelen Programm, die vermieden werden sollten, da sie zu einer fehlerhaften Ausführung führen können.
Bei einer Wettlaufsituation ist das Verhalten abhängig von der Reihenfolge, in der die Operationen z .B.
von verschiedenen Threads ausgeführt werden,  oder dem Zeitpunkt anderer unkontrollierbarer Ereignisse (z.B.
Interrupts, die auftreten können).
Sie wird zu einem Fehler, wenn eine oder mehrere der möglichen Verhaltensweisen unerwünscht sind.

:::{figure} Bilder/race1.png
:figclass: margin
:label: fig:omp:race1

Idealer Ablauf bei dem Zugriff auf eine gemeinsame Variable
:::

:::{figure} Bilder/race2.png
:figclass: margin
:label: fig:omp:race2

Falscher, aber möglicher Ablauf beim Zugriff auf eine gemeinsame Variable
:::

Eine Wettlaufbedingung tritt in Software auf, wenn ein Computerprogramm, um richtig zu funktionieren, von der Reihenfolge oder dem Timing der Prozesse oder Threads des Programms abhängt.
Ein Datenrennen (*data race*) ist dabei eine spezielle Art von Wettlaufsituation und ein wichtiger Bestandteil verschiedener formaler Speichermodelle.
Das in den C11- und C++11-Standards definierte Speichermodell legt zum Beispiel fest, dass ein C- oder C++-Programm, das ein Datenrennen enthält, undefiniertes Verhalten aufweist.
Das folgende Beispiel soll verdeutlichen, wann ein solches Datenrennen auftauchen kann:

Angenommen, zwei Threads erhöhen jeweils den Wert einer globalen Integer-Variablen um Eins.
Im Idealfall würde die folgende Abfolge von Operationen ablaufen, wie in Abbildung {ref}`fig:omp:race1` dargestellt.

In dem oben gezeigten Fall ist der Endwert erwartungsgemäß Zwei.
Dieser Ablauf entspricht dem, was wir erwarten würden.

In der Wirklichkeit kann der Ablauf davon jedoch abweichen.
Wenn die beiden Threads tatsächlich gleichzeitig ohne Sperren oder Synchronisierung laufen, könnte das Ergebnis der Operation falsch sein, da eine CPU einen veralteten Wert im Register hat.
Die alternative Abfolge der Operationen ist in Abbildung {ref}`fig:omp:race2` dargestellt.

In diesem Fall ist das Ergebnis offensichtlich falsch und unterscheidet sich von dem Ergebnis, welches wir im ersten Fall gesehen haben.
Daher haben wir hier ein *Datenwettrennen*.
Diese sind eine der häufigsten Fehlerursachen in parallelen Programmen.

In OpenMP gibt es verschiedene Möglichkeiten, mit einer solchen Wettlaufsituation umzugehen, auf die wir im Folgenden eingehen wollen.

## Geteilte und private Variablen
In OpenMP unterscheidet man zwischen geteilten (*shared*) und privaten (*private*) Variablen.
Auf eine geteilte Variable haben alle Threads Zugriff; private Variablen gehören, wie der Name schon andeutet, nur einem Thread.
Sie sind daher außerhalb einer parallelen Region nicht gültig.
Private Variablen sind vor anderen Threads verborgen.
Jeder Thread hat seine eigene private Kopie der Variable und Änderungen, die ein Thread an seiner Kopie vornimmt, sind für andere Threads nicht sichtbar.
Der Standardkontext einer Variablen wird durch die folgenden Regeln bestimmt:
- Variablen mit statischer (static) Speicherdauer werden gemeinsam genutzt.
- Dynamisch allozierte Objekte sind gemeinsam genutzt.
- Variablen mit automatischer Speicherdauer (also nicht dynamisch), die in einer parallelen Region deklariert sind, sind privat.
- Variablen im Heap-allozierten Speicher sind gemeinsam genutzt.
  Es kann nur einen gemeinsam genutzten Heap geben.
- Alle Variablen, die außerhalb eines parallelen Konstrukts definiert sind, werden innerhalb einer parallelen Region gemeinsam genutzt
- Schleifeniterationsvariablen sind innerhalb ihrer Schleifen privat, wenn die Schleife parallelisiert ist.
  Der Wert der Iterationsvariablen nach der Schleife ist derselbe, wie in dem Fall, wenn die Schleife seriell ausgeführt wird.
- Speicher, der innerhalb einer parallelen Schleife dynamisch alloziert  wird, bleibt nur für die Dauer einer Iteration dieser Schleife bestehen und ist für jeden Thread privat.

Dieses automatische Verhalten kann durch Klauseln beeinflusst werden, die wir im Folgenden besprechen werden.

### Shared

```{code-block} c
:caption: Die Shared-Klausel
:label: lst:omp:shared
#pragma omp shared(list)
```

Die Shared-Klausel wird verwendet, um anzugeben, welche Daten von den Threads gemeinsam genutzt werden.
Einfach ausgedrückt: Es gibt eine einzige Instanz dieser Variablen, und jeder Thread kann die Werte frei lesen oder ändern, wenn auch mit der Gefahr von Datenwettrennen.
Die Syntax für diese Klausel ist in Quelltext {ref}`lst:omp:shared` dargestellt.
Alle Elemente in der Liste `list` sind Datenobjekte, die von den Threads im Team gemeinsam genutzt werden.

```{code-block} c
:label: lst:omp:shared1
:caption: Einfaches Beispiel für die shared-Klausel
#pragma omp parallel for shared(a)
for (i = 0; i < n; i++) {
  a[i] += i;
}
```

Das Codefragment in Quelltext {ref}`lst:omp:shared1` veranschaulicht die Verwendung dieser Klausel.
In diesem einfachen Beispiel wird der Vektor `a` als *shared* deklariert.
Dies impliziert, dass alle Threads in der Lage sind, Teile von `a` zu lesen und zu schreiben.  [^6]

Innerhalb der parallelen Schleife greift jeder Thread auf die bereits vorhandenen Werte derjenigen Elemente $a[i]$ von $a$ zu, für deren Aktualisierung er zuständig ist, und berechnet deren neue Werte.
Nachdem der parallele Bereich beendet ist, befinden sich alle neuen Werte für die Elemente von `a` im Hauptspeicher, wo der Master-Thread auf sie zugreifen kann.

Eine wichtige Auswirkung des Attributs `shared` ist, dass mehrere Threads möglicherweise versuchen könnten, denselben Speicherplatz gleichzeitig zu aktualisieren, oder dass ein Thread versuchen könnte, von einer Stelle zu lesen, die ein anderer Thread gerade aktualisiert, also ein klassisches Datenwettrennen.

Besondere Vorsicht muss daher darauf gelegt werden, dass keine dieser Situationen eintritt und dass die Zugriffe auf gemeinsam genutzte Daten in der vom Algorithmus geforderten Reihenfolge erfolgen.
Darauf werden wir später, wenn es um die Synchronisation geht, noch genauer eingehen.

Außerdem sollte einem bewusst sein, dass Änderungen an einer geteilten Variablen eventuell nicht direkt für alle Threads sichtbar sind.
Wenn ein Thread gemeinsame Daten aktualisiert, werden die neuen Werte zunächst in einem Register gespeichert und dann zurück in den lokalen Cache geschrieben.
Die Aktualisierungen sind also nicht unbedingt sofort für andere Threads sichtbar, da Threads, die auf anderen Prozessoren ausgeführt werden, keinen Zugriff auf diese beiden Speicher haben.

Auf einer Cache-kohärenten Maschine wird die Änderung im Cache an andere Prozessoren übertragen, um ihnen die Änderungen mitzuteilen, aber die Details, wie und wann dies geschieht, hängen von der Plattform ab.

Der OpenMP-Standard legt fest, dass alle Änderungen an sogenannten *Synchronisationspunkten* im Programm in den Hauptspeicher zurückgeschrieben werden und somit für alle Threads verfügbar sind. Ein solcher Synchronisationspunkt ist z.B. am Ende einer parallelen `for-` Schleife, da dort alle Threads impliziet synchronisiert werden[^7]. Später werden wir noch weitere Punkte zur Synchronisation kennenlernen.

Zwischen diesen Synchronisationspunkten ist es den Threads erlaubt, neue Werte für gemeinsam genutzte Variablen temporär in ihrem lokalen Speicher und nicht im globalen gemeinsamen Speicher abzulegen.

Folglich hat jeder Thread, der einen OpenMP-Code ausführt, potenziell seine eigene temporäre Sicht auf die Werte von gemeinsam genutzten Daten.
Dieser Ansatz, der als *entspanntes Konsistenzmodell* bezeichnet wird, macht es dem System leichter, eine gute Programmleistung zu bieten.
Wir werden später noch einige Möglichkeiten kennenlernen, eine stärkere Konsistenz einzufordern.

### Private

```{code-block} c
:caption: Die private-Klausel
:label: lst:omp:private
#pragma omp private(list)
```

Was ist mit der Schleifeniterationsvariable $i$ im Beispiel im vorherigen Abschnitt?
Wird sie geteilt?

Die Antwort auf diese Frage ist ein klares **Nein**.
Da die Schleifeniterationen auf die Threads im Team verteilt werden, muss jeder Thread eine eindeutige und lokale Kopie der Schleifenvariablen $i$ erhalten, damit er den Wert sicher ändern kann.
Wäre $i$ geteilt, würde eine Änderung von $i$ durch einen Thread den Wert von $i$ im Speicher eines anderen Threads beeinflussen, wodurch es für den Thread unmöglich wird, seine eigene Reihe von Iterationen zu verfolgen.

Hier kommt uns die Klausel `private` zur Rettung. Die Syntax ist in Quelltext {ref}`lst:omp:private` dargestellt.
Jede Variable in der auf `private` folgenden Liste wird für jeden Thread repliziert, sodass jeder Thread exklusiven Zugriff auf eine lokale Kopie dieser Variable hat.
Änderungen, die ein Thread an den Daten vornimmt, sind nicht sichtbar für andere Threads.
Dies ist genau das, was für $i$ im vorherigen Beispiel benötigt wird.

Wir haben zwar oben festgehalten, dass Schleifenvariablen immer privat sind; im Allgemeinen empfehlen wir jedoch, sich nicht auf die OpenMP-Standardregeln für Attribute zur gemeinsamen Nutzung von Daten zu verlassen.
Wir spezifizieren daher diese Attribute (`shared/private` von hier an immer explizit.[^8]

Ein einfaches Beispiel für die Verwendung der Private-Klausel ist in Quelltext {ref}`lst:omp:private2` dargestellt.


```{code-block} c
:label: lst:omp:private2
:caption: Beispiel für die Verwendung der Private-Klausel
#pragma omp parallel for private(i, a)
for (i = 0; i < n; i++) {
  a = i + 1;
  printf("Thread %d hat den Wert a = %d fuer i = %d\n", omp_get_thread_num(), a,
         i);
} // Ende parallel for
```

Hier werden sowohl die Schleifeniterationsvariable $i$ als auch die Variable $a$ als private Variablen deklariert.
Wenn die Variable $a$ in einer Klausel `shared` angegeben worden wäre, würden mehrere Threads versuchen, dieselbe Variable mit unterschiedlichen Werten unkontrolliert zu aktualisieren. Der endgültige Wert würde also davon abhängen, welcher Thread zufällig zuletzt aktualisiert hat. Dieser Fehler ist eine Daten-Wettrennen-Bedingung. Daher muss $a$ als `private` deklariert sein, um sicherzustellen, dass jeder Thread seine eigene Kopie hat.


```{code-block} c
:label: lst:omp:private3
:caption: Ausgabe von dem Beispiel in Quelltext {ref}`lst:omp:private2` mit drei Threads und {$n= 5$}
Thread 0 hat den Wert a = 1 fuer i = 0
Thread 0 hat den Wert a = 2 fuer i = 1
Thread 2 hat den Wert a = 5 fuer i = 4
Thread 1 hat den Wert a = 3 fuer i = 2
Thread 1 hat den Wert a = 4 fuer i = 3
```

Quelltext {ref}`lst:omp:private3` zeigt die Ausgabe dieses Programms für drei Threads.
Wie wir sehen können, führen die Threads $0$ und $1$ jeweils zwei Iterationen der Schleife aus, wobei jedes Mal ein anderer Wert für $a$ erzeugt wird.
Thread $2$ berechnet nur einen Wert für $a$.
Da jeder Thread seine eigene lokale Kopie hat, gibt es keine Interferenzen zwischen ihnen und die Ergebnisse entsprechen den Erwartungen.
Es ist wichtig zu beachten, dass die Werte der privaten Daten beim Eintritt  und beim Verlassen des parallelen Konstruktes *undefiniert* sind.

Nach Beendigung eines parallel Konstrukts haben Variablen, die innerhalb der parallelen Region definiert wurden, denselben Wert, wie sie vor der parallelen Region hatten. Wenn sie also nicht definiert wurden, sind sie auch nach der Schleife undefiniert.
Dieser Punkt ist nicht intuitiv und sollte daher im Kopf behalten werden.

Wir wollen dies an einem Beispiel verdeutlichen.


```{code-block} c
:label: lst:omp:privateafter
:caption: Private Variablen sind nach der parallelen Region undefiniert
int a = 42;
printf("Vor dem parallelen Abschnitt: a = %d\n", a);
#pragma omp parallel for private(a) num_threads(3)
for (int i = 0; i < 3; i++) {
  a = omp_get_thread_num() * 10;
  printf("Thread %d: a = %d\n", omp_get_thread_num(), a);
}
printf("Nach dem parallelen Abschnitt: a = %d\n", a);
```

Eine mögliche Ausgabe dieses Programms ist:


```{code-block} c
:label: lst:omp:privateafterout
:caption: Ausgabe von Quelltext {ref}`lst:omp:privateafter`
Vor dem parallelen Abschnitt: a = 42
Thread 0: a = 0
Thread 1: a = 10
Thread 2: a = 20
Nach dem parallelen Abschnitt: a = 42
```

Innerhalb der parallelen Region hat jeder Thread seine eigene Kopie von `a` und setzt sie auf einen thread-spezifischen Wert.
Nach dem Ende der parallelen Region hat `a` jedoch wieder den Wert $42$, den es vor der Region hatte – die Änderungen der Threads sind nicht nach außen sichtbar.

Die folgenden beiden Klauseln können hier Abhilfe schaffen.

### Lastprivate

```{code-block} c
:caption: Die lastprivate-Klausel
:label: lst:omp:lastprivate
#pragma omp lastprivate(list)
```

Quelltext {ref}`lst:omp:private2` aus dem vorherigen Abschnitt funktioniert gut, aber was ist, wenn der Wert von $a$ nach dem Ende der Schleife benötigt wird?
Wir haben gerade festgestellt, dass auf die Werte von Variablen, die als private deklariert werden, nicht mehr zugegriffen werden kann, nachdem die entsprechende Region beendet wurde.
OpenMP bietet hier einen Workaround, wenn ein solcher Wert benötigt wird.
Die Klausel `lastprivate` adressiert genau diese Situation.

Sie stellt sicher, dass der letzte Wert eines Datenobjekts zugänglich ist, nachdem das entsprechende parallele Konstrukt seine Ausführung beendet hat.
Dafür müssen wir jedoch erklären, was *letzter* Wert bedeutet.
Im Falle der Verwendung einer parallelen `for`-Schleife hat das Objekt den Wert aus der Iteration der Schleife, die bei einer seriellen Ausführung die letzte wäre.


```{code-block} c
:label: lst:omp:lastprivate2
:caption: Beispiel für die Verwendung der Lastprivate-Klausel
#pragma omp parallel for private(i) lastprivate(a)
for (i = 0; i < n; i++) {
  a = i + 1;
  printf(" Thread %d hat den Wert a = %d fuer i = %d\n ", omp_get_thread_num(),
         a, i);
}
// Ende parallel for
printf("Wert nach dem parallelen Loop: a = %d\n", a);
```

In Quelltext {ref}`lst:omp:lastprivate2` zeigen wir eine leicht modifizierte Version des Quelltexts aus dem vorherigen Abschnitt.
Die Variable $a$ hat jetzt das Attribut `lastprivate` und es gibt eine `printf`-Anweisung nach der parallelen Region, sodass wir überprüfen können, welchen Wert $a$ am Ende hat.
Die Ausgabe ist in Quelltext {ref}`lst:omp:lastprivate3` zu sehen.
Gemäß unserer Definition von *letzte* sollte der Wert der Variablen $a$ nach der parallelen Region dem Wert entsprechen, der berechnet wird, wenn $i = n-1$.
Das ist genau das, was wir erhalten.


```{code-block} c
:label: lst:omp:lastprivate3
:caption: Ausgabe von dem Beispiel in Quelltext {ref}`lst:omp:lastprivate2` mit drei Threads und {$n= 5$}
Thread 0 hat den Wert a = 1 fuer i = 0
Thread 0 hat den Wert a = 2 fuer i = 1
Thread 2 hat den Wert a = 5 fuer i = 4
Thread 1 hat den Wert a = 3 fuer i = 2
Thread 1 hat den Wert a = 4 fuer i = 3
Wert nach dem parallelen Loop: a = 5
```

:::{exercise} Selbsttestaufgabe 4
Die Schleife oben lässt sich auch ohne `lastprivate` und stattdessen mit einer geteilten Variablen implementieren.
Wie sähe das aus?
:::

```{code-block} c
:caption: Die firstprivate-Klausel
:label: lst:omp:firstprivate
#pragma omp firstprivate(list)
```

### Firstprivate

Erinnern wir uns daran, dass private Daten beim Eintritt in das Konstrukt, in dem sie angegeben sind, ebenfalls undefiniert sind, das heißt einen nicht bekannten, zufälligen Wert haben.

Dies könnte ein Problem sein, wenn wir private Variablen mit Werten vorinitialisieren müssen, die vor dem (parallelen) Bereich verfügbar sind, in dem sie verwendet werden.
OpenMP bietet die Klausel `firstprivate`, um in solchen Fällen zu helfen. Variablen, die als  `firstprivate` deklariert werden, sind private Variablen, werden aber mit dem Wert der gleichnamigen Variablen vor dem Konstrukt vorinitialisiert.
Die Initialisierung wird durch den initialen Thread vor der Ausführung des parallelen Konstrukts durchgeführt.

Nehmen wir nun an, dass jeder Thread in einer parallelen Region Zugriff auf einen Thread-spezifischen Abschnitt eines Vektors benötigt, der Zugriff aber an einem bestimmten (von null verschiedenen) Offset beginnen soll.
Quelltext {ref}`lst:omp:firstprivate2` zeigt eine Möglichkeit, dies zu implementieren.


```{code-block} c
:label: lst:omp:firstprivate2
:caption: Beispiel für die Verwendung der Firstprivate-Klausel
for (i = 0; i < vlen; i++) {
  a[i] = -i - 1;
}
indx = 4;
#pragma omp parallel firstprivate(indx) private(i, TID) shared(n, a)
{
  TID = omp_get_thread_num();
  indx += n * TID;
  for (i = indx; i < indx + n; i++)
    a[i] = TID + 1;
} // Ende der parallelen Region
printf("Nach der parallelen Region:\n");
for (i = 0; i < vlen; i++) {
  printf("a[%d] = %d\n", i, a[i]);
}
```

Der Anfangswert von $indx$ wird auf den gewünschten Wert initialisiert.
Die Länge des Abschnitts eines jeden Threads des Arrays ist durch $n$ gegeben.
Der Startindex in den Thread-spezifischen Bereich ergibt sich dann aus $indx += n \cdot TID$, wobei der Anfangswert von $indx$ der Offset ist, der als `firstprivate` den einzelnen Threads übergeben wird.
Zu Demonstrationszwecken wird der Vektor $a$ mit negativen Werten initialisiert.
Ein Teil dieses Vektors wird mit positiven Werten gefüllt, wenn der parallele Bereich ausgeführt wird; so kann man leichter erkennen, welche Werte geändert worden sind.

Wir haben dieses Programm für $indx = 4$ mit drei Threads und mit $n = 2$ ausgeführt.
Die Ausgabe ist in Quelltext {ref}`lst:omp:firstprivate3` zu sehen.
Es ist zu erkennen, dass die ersten vier Elemente von $a$ nicht verändert werden (wie es der Fall sein sollte).
Jeder Thread hat zwei Elemente mit einem Thread-spezifischen Wert initialisiert.


```{code-block} c
:label: lst:omp:firstprivate3
:caption: Ausgabe des Programms aus Quelltext {ref}`lst:omp:firstprivate2` mit drei Threads und {$n=2$}
Nach der parallelen Region:
a[0] = -1
a[1] = -2
a[2] = -3
a[3] = -4
a[4] = 1
a[5] = 1
a[6] = 2
a[7] = 2
a[8] = 3
a[9] = 3
```

:::{exercise} Selbsttestaufgabe 5
Auch das Beispiel kann implementiert werden, indem eine gemeinsam genutzte Variable verwendet wird, z. B.
`offset`, die den anfänglichen Offset im Vektor $a$ enthält.
Wie sieht dies aus?
:::

### Default
Die `default`-Klausel wird verwendet, um einen Standard für die Variable festzulegen.
Verwendet man z.
B. `default(shared)`, sind allen Variablen, die in dem Konstrukt referenziert werden, standardmäßig geteilt. Die Klausel `default(private)`, welche alle Variablen standardmäßig privat mache würde, wird in C/C++ nicht unterstützt.
Es gibt in C/C++ daher nur zwei mögliche Werte: `(none | shared)`.

Diese Klausel wird am häufigsten verwendet, um die Mehrzahl der Variablen als geteilt zu deklarieren.
Dann müssen nur Ausnahmen explizit aufgeführt werden: `#pragma` `omp` `for` `default(shared)` `private(a,b,c)` zum Beispiel deklariert alle Variablen als gemeinsam genutzt, mit Ausnahme von a, b und c.

Wenn stattdessen `default(none)` angegeben wird, ist die Entwicklerin oder der Entwickler gezwungen,  für jede Variable in dem Konstrukt anzugeben, ob sie privat oder geteilt sein soll.  Obwohl Variablen, die automatisch geteilt werden, eigentlich nicht in einer der Klauseln aufgeführt werden müssen, wird dringend empfohlen, für alle Variablen explizit anzugeben, ob sie geteilt oder privat sind. Hier kann `default(none)` helfen, da so der Compiler auf Variablen aufmerksam machen kann, die noch nicht deklariert sind.

Im weiteren Verlauf dieses Kapitels wird daher `default(none)` in den Beispielen verwendet.

### Reduce
Die Reduktionsklausel ist eine weitere Möglichkeit, eine Variable zwischen den Threads in OpenMP zu teilen.
In vielen parallelen Programmen ist es erforderlich, einen bestimmten Wert auf einen gemeinsamen Wert zu reduzieren, z.
B. die Summe aller Werte zu bestimmen oder das Maximum.
OpenMP bietet die Reduktionsklausel zur Spezifizierung einiger Formen von Rekursionsberechnungen, sodass sie ohne Codeänderung parallel ausgeführt werden können.
Für die Reduktionsoperationen muss dabei gelten, dass sie assoziativ und kommutativ sind.

```{code-block} c
:caption: Reduktionsklausel
:label: lst:omp:reduce
reduction(operator :list )
```

Der Programmierer oder die Programmiererin muss die Operationen und die Variablen, welche die Ergebniswerte enthalten sollen; identifizieren, der Rest der Arbeit kann dann dem Compiler überlassen werden.
Die Ergebnisse werden gemeinsam genutzt und es ist nicht notwendig, die entsprechenden Variablen ausdrücklich als *gemeinsam genutzt* zu kennzeichnen.
Im Allgemeinen empfehlen wir, diese Klausel zu verwenden, anstatt eine Reduktionsoperation manuell zu implementieren.
Die Syntax der Reduktionsklausel ist in Quelltext {ref}`lst:omp:reduce` dargestellt.
In dem einfachen Beispiel in Quelltext {ref}`lst:omp:euk` wird auf diese Weise die euklidische Distanz zwischen zwei Vektoren ermittelt.


```{code-block} c
:label: lst:omp:euk
:caption: Beispiel der Reduktionsklausel für die euklidische Distanz
#pragma omp parallel for default(none) \
private(i) shared(n,a,b) reduction(+:sum)
for (i = 0; i < n; i++) {
  sum += (a[i] - b[i]) * (a[i] - b[i]);
}
d = sqrt(sum);
```

Es ist zu beachten, dass je nach verwendetem Operator der Anfangswert der Variablen für die Reduktion (wie Summe in unserem Beispiel) aktualisiert und nicht überschrieben wird.
Wäre z.
B. `sum` zu Beginn der Schleife mit $10$ initialisiert, dann wäre der Endwert gegeben durch $sum = 10 +\sum_{i=0}^n{(a_i-b_i)^2}$.
Mit anderen Worten: Bei diesem Operator wird der ursprüngliche Wert mit dem neuen Betrag aktualisiert, nicht überschrieben.


(tab:OpenMP:reduce)=
**Operatoren und initiale Werte, welche von der Reduktionsklausel in OpenMP unterstützt werden**


| Operator | initialer Wert |
| --- | --- |
| `+` | 0 |
| `*` | 1 |
| `-` | 0 |
| `&` | ~0 |
| `\|` | 0 |
| `^` | 0 |
| `&&` | 1 |
| `\|\|` | 0 |
| min | der größte darstellbare Zahlenwert des Variablentyps |
| max | der kleinste darstellbare Zahlenwert des Variablentyps |


Die Reihenfolge, in der die threadspezifischen Werte kombiniert werden, ist nicht spezifiziert.
Daher kann es bei Fließkommadaten zu numerischen Unterschieden zwischen den Ergebnissen eines seriellen und eines parallelen Laufs oder sogar zweier paralleler Läufe mit der gleichen Anzahl von Threads kommen.
Dies ist auf die begrenzte Genauigkeit zurückzuführen, mit der Computer Fließkommazahlen darstellen: Die Ergebnisse können je nach der Reihenfolge, in der die Operationen ausgeführt werden, leicht variieren.
Das ist kein Grund zur Besorgnis, wenn die Werte alle ungefähr die gleiche Größenordnung haben.
Es gibt jedoch keine Garantie, dass bit-identische Ergebnisse erzielt werden oder dass die Seiteneffekte gleich sind, wenn die Reduktionsklausel verwendet wird.
In Tabelle {ref}`tab:OpenMP:reduce` sind die möglichen Operationen für die Reduktionsklausel und der initiale Wert für die lokale(!
) Kopie der Variable dargestellt.

## Synchronisation Neben der Vermeidung von Datenwettrennen durch die Verwendung von privaten Variablen ist die Möglichkeit der Synchronisation zwischen den Threads sehr wichtig, um auch bei der Parallelisierung ein richtiges Ergebnis zu erhalten.
Ein Algorithmus kann es z.B. erforderlich machen, die Aktionen mehrerer Threads zu koordinieren, um sicherzustellen, dass Aktualisierungen einer gemeinsamen Variablen in einer bestimmten Reihenfolge erfolgen.
In anderen Algorithmen muss sichergestellt werden, dass nicht zwei Threads gleichzeitig versuchen, ein gemeinsames Objekt zu schreiben; nicht alle Probleme lassen sich hier über eine Reduktion lösen.
Die hier besprochenen Funktionen können verwendet werden, wenn die implizite Barriere, die z.B. am Ende einer parallelen Region bereitgestellt wird, nicht ausreicht, um die erforderlichen Interaktionen zu spezifizieren, oder aber zu ineffizient wäre.
### Barrierekonstrukt

```{code-block} c
:caption: Das Barrierekonstrukt
:label: lst:omp:barrier
#pragma omp barrier
```

Eine Barriere ist ein Punkt in der Ausführung eines Programms, an dem Threads aufeinander warten: Kein Thread in der Gruppe von Threads darf über eine Barriere hinausgehen, bis alle Threads in der Gruppe diesen Punkt erreicht haben.
Wir haben bereits gesehen, dass viele OpenMP-Konstrukte eine Barriere implizit ergänzen.
Das bedeutet, der Compiler fügt automatisch eine Barriere am Ende des Konstrukts ein, sodass alle Threads dort warten, bis die gesamte mit dem Konstrukt verbundene Arbeit abgeschlossen ist.
Daher ist es oft nicht notwendig, dass der Programmierer oder die Programmiererin explizit eine Barriere in den Code einfügt.
Wenn eine solche jedoch erforderlich ist, bietet OpenMP ein Konstrukt, das dies ermöglicht.
Die Syntax in C/C++ ist in Quelltext {ref}`lst:omp:barrier` dargestellt.

Für die Barriere gelten zwei wichtige Einschränkungen:
- Jede Barriere muss von allen Threads in einem Team angetroffen werden oder von gar keinem.
- Die Reihenfolge der arbeitsteiligen Regionen und der angetroffenen Barrieren muss für jeden Thread im Team gleich sein.

Ohne diese Einschränkungen könnte man Programme schreiben, in denen einige Threads ewig warten (oder bis jemand den Prozess abbricht), bis andere Threads eine Barriere erreichen.
C/C++ erlegt eine zusätzliche Beschränkung hinsichtlich der Platzierung einer Barriere: Das Barrierekonstrukt darf im Programm nur an einer Stelle stehen, an der das Ignorieren oder Löschen zu einem Programm mit korrekter Syntax (nicht Ausführungslogik) führen würde.


```{code-block} c
:label: lst:omp:barrier2
:caption: Beispiel einer Barriere
#pragma omp parallel
{
  int id = omp_get_thread_num();
  if (id < omp_get_num_threads() / 2) {
    system("sleep 3");
  }
  drucke_zeitstempel(id);
#pragma omp barrier
  drucke_zeitstempel(id);
}
```


Das Beispiel im Quelltext {ref}`lst:omp:barrier2` veranschaulicht das Verhalten der Barriere.
Um sicherzustellen, dass einige Threads im Team, die die parallele Region ausführen, länger brauchen als andere, führt die Hälfte der Threads den Befehl `sleep(3)` aus, wodurch sie für drei Sekunden im Leerlauf sind.
Dann lassen wir jeden Thread die Thread-Nummer und die Uhrzeit im Format hh:mm:ss ausgeben.
Dann wird die Barriere erreicht.
Nach der Barriere gibt jeder Thread erneut diese Zeile aus.


```{code-block} c
:label: lst:omp:barrieraus
:caption: Ausgabe des Programms {ref}`lst:omp:barrier2` mit 4 Threads
ID: 2, Zeit: 13:81:13
      ID: 3, Zeit: 13:81:13
      ID: 0, Zeit: 13:81:16
      ID: 1, Zeit: 13:81:16
      ID: 0, Zeit: 13:81:16
      ID: 1, Zeit: 13:81:16
      ID: 3, Zeit: 13:81:16
      ID: 2, Zeit: 13:81:16
```


In Quelltext {ref}`lst:omp:barrieraus` ist die Ausgabe dieses Programms für einen Lauf mit vier Threads dargestellt.
Die Threads 2 und 3 erreichen die Schranke 3 Sekunden vor den Threads 0 und 1, da die letzteren beiden durch den Systemaufruf verzögert wurden.
Die nachfolgenden Zeitstempel zeigen, dass alle Threads die Ausführung fortsetzen, sobald die letzten beiden die Barriere erreicht haben.

```{code-block} c
:caption: Kritische Abschnitte
:label: lst:omp:critical
#pragma omp critical [(name)]
strukturierter Code
```

### Kritische Abschnitte
Das kritische Konstrukt stellt sicher, dass nicht mehrere Threads versuchen, gemeinsame Daten gleichzeitig zu aktualisieren.
Der zugehörige Code wird als kritische Region oder kritischer Bereich bezeichnet.
Die Syntax ist in Quelltext {ref}`lst:omp:critical` dargestellt.


Einem kritischen Konstrukt kann optional ein Name gegeben werden.
Dieser Name ist global und sollte daher eindeutig sein.
Andernfalls ist das Verhalten der Anwendung undefiniert.
Wenn ein Thread auf ein kritisches Konstrukt stößt, wartet er, bis kein anderer Thread einen kritischen Bereich mit demselben Namen ausführt.
Mit anderen Worten: Es besteht nie die Gefahr, dass mehrere Threads den im selben kritischen Bereich enthaltenen Code gleichzeitig ausführen.
Quelltext {ref}`lst:omp:euk`, in dem wir die Reduktion verwendet haben, kann also auch wie in Quelltext {ref}`lst:omp:euk2` implementiert werden.


```{code-block} c
:label: lst:omp:euk2
:caption: Euklidische Distanz mit einer kritischen Region
double sum = 0.0;
int i;
#pragma omp parallel default(none) shared(a, b, n, sum) private(i)
{
  double local_sum = 0;
#pragma omp for
  for (i = 0; i < n; i++) {
    local_sum += (a[i] - b[i]) * (a[i] - b[i]);
  }
#pragma omp critical
  sum += local_sum;
}
d = sqrt(sum);
```


Innerhalb der parallelen Region initialisiert jeder Thread `local_sum`. Die Iterationen der  `for`-Schleife werden auf die Threads verteilt.
Dieser Prozess führt dazu, dass jeder Thread eine Teilsumme berechnet, die in `local_sum` gespeichert wird.
Wenn die Threads mit ihrem Teil der for-Schleife fertig sind, treten sie in die kritische Region ein, wo nur jeweils ein Thread die Summe aktualisiert

### Atomic-Konstrukt
In vielen Fällen ist das atomic-Konstrukt eine gute Alternative zur kritischen Region, da es ermöglicht, kritische Daten ohne Unterbrechung durch einen anderen Thread zu aktualisieren.
Anders als beim `critical`-Konstrukt schützt `atomic` dabei keinen beliebigen Codeblock, sondern ausschließlich den Zugriff auf eine einzelne skalare Speicherstelle.
Dafür kann diese Operation auf den meisten Architekturen direkt durch eine einzelne atomare Hardware-Instruktion (z. B. *fetch-and-add* oder *compare-and-swap*) realisiert werden, was deutlich effizienter als eine kritische Region ist.
Die Syntax ist in Quelltext {ref}`lst:omp:atom1` dargestellt.

```{code-block} c
:caption: Atomic-Konstrukt
:label: omp:lst:atomic
#pragma omp atomic
Zuweisungsanweisung
```

Der aktuelle OpenMP-Standard unterscheidet fünf Varianten des atomic-Konstrukts, die über eine optionale Klausel direkt nach `atomic` ausgewählt werden:

- **`update`** (Standardfall, wenn keine Klausel angegeben wird): aktualisiert eine Speicherstelle atomar. Dies ist die ursprüngliche, seit OpenMP 2.5 vorhandene Form.
- **`read`** (seit OpenMP 3.1): liest eine Speicherstelle atomar.
- **`write`** (seit OpenMP 3.1): schreibt eine Speicherstelle atomar.
- **`capture`** (seit OpenMP 3.1): aktualisiert eine Speicherstelle atomar und liest dabei zusätzlich, in einem einzigen ununterbrechbaren Schritt, den alten oder neuen Wert in eine zweite Variable ein.
- **`compare`** (seit OpenMP 5.1): aktualisiert eine Speicherstelle nur dann atomar, wenn ein zuvor spezifizierter Vergleich erfüllt ist -- die klassische *Compare-and-Swap*-Operation (CAS).

#### Die update-Form
Im Gegensatz zu anderen Konstrukten gilt das atomare Konstrukt in der update-Form nur für eine einzige Zuweisungsanweisung, die direkt nach dem Konstrukt kommt.
Diese Anweisung muss zudem eine besondere Form haben, damit der Ausdruck gültig ist: entweder `x = x binop expr`, `x binop= expr` (z. B. `x += expr`) oder eine Inkrement-/Dekrementanweisung wie `x++`, `++x`, `x--` bzw. `--x`.
Das atomic-Konstrukt ermöglicht so ein effizientes Aktualisieren von Werten auf Systemen, welche eine Hardwareunterstützung für atomare Operationen haben.
Aus diesem Grund wird die Zuweisungsanweisung so gewählt, dass sie nur eine einzige Speicherstelle auf der linken Seite der Zuweisung betrifft, welche dann geschützt wird.
Wenn die Hardware dies unterstützt, ist es so möglich, einen Wert aus dem Speicher zu lesen, zu aktualisieren und wieder zurückzuschreiben, ohne dass die Instruktion unterbrochen werden kann.
Diese Einschränkung gilt dann für alle Threads, die das Programm ausführen.


```{code-block} c
:label: lst:omp:atom1
:caption: Beispiel einer atomaren Operation in OpenMP
#pragma omp parallel shared(n, ic) private(i)
for (i = 0; i < n; i++) {
#pragma omp atomic
  ic = ic + 1;
}
printf("Zaehler = %d\n", ic);
```


Ein einfaches Beispiel ist in Quelltext {ref}`lst:omp:atom1` gegeben.
Hier aktualisieren alle Threads eine gemeinsame Zählvariable.
Die für `binop` zulässigen Operatoren sind: `+`, `-`, `*`, `/`, `&`, `^`, `|`, `<<`, `>>`.
Logische Operatoren wie `&&` oder `||` sind dabei nicht zulässig.

:::{exercise} Selbsttestaufgabe 6
Wie sieht die Ausgabe des in Quelltext {ref}`lst:omp:atom1` dargestellten Beispiels für $n=4$ und vier Threads aus?
:::

#### Die read-, write- und capture-Form
Mit `read` und `write` lässt sich eine einzelne Speicherstelle atomar lesen bzw. beschreiben, ohne dass ein anderer Thread dabei einen nur teilweise geschriebenen ("zerrissenen") Wert beobachten kann.
Dies ist z. B. auf Systemen relevant, auf denen der verwendete Datentyp größer ist als eine atomare Zugriffseinheit der Hardware.
Die `capture`-Form kombiniert eine Aktualisierung mit dem Auslesen des alten oder neuen Werts in einem einzigen atomaren Schritt -- ein Muster, das z. B. gebraucht wird, um nebenläufig eindeutige, fortlaufende Indizes zu vergeben (*fetch-and-add*).
Quelltext {ref}`lst:omp:atomcapture` zeigt ein Beispiel dafür.


```{code-block} c
:label: lst:omp:atomcapture
:caption: Die capture-Form des atomic-Konstrukts
int old_index;
#pragma omp atomic capture
{
  old_index = next_index;
  next_index = next_index + 1;
}
/* old_index enthaelt nun einen fuer diesen
   Thread eindeutigen, alten Wert von next_index */
```


Innerhalb der geschweiften Klammern stehen dabei genau zwei Anweisungen: eine Lese- und eine Aktualisierungsanweisung.
Alternativ kann bei `capture` auch eine einzelne Ausdrucksanweisung wie `old_index = next_index++;` verwendet werden.

#### Die compare-Form (seit OpenMP 5.1)
Bis einschließlich OpenMP 5.0 musste ein *Compare-and-Swap* -- also eine Aktualisierung, die nur unter einer Bedingung stattfinden soll, wie etwa das atomare Berechnen eines Maximums -- entweder über eine kritische Region oder über eine Schleife aus `capture`-Operationen nachgebildet werden.
Seit OpenMP 5.1 stellt die `compare`-Klausel dieses Muster direkt zur Verfügung.
Quelltext {ref}`lst:omp:atomcompare` zeigt, wie sich so z. B. ein globales Maximum ohne kritische Region berechnen lässt.


```{code-block} c
:label: lst:omp:atomcompare
:caption: Die compare-Form des atomic-Konstrukts: atomares Maximum
#pragma omp atomic compare
if (max_value < local_max) {
  max_value = local_max;
}
```

Der Vergleich und die anschließende Zuweisung werden hier als eine einzige, ununterbrechbare Operation ausgeführt, sodass kein anderer Thread zwischen Vergleich und Zuweisung einen anderen Wert schreiben kann.
Wird `compare` zusätzlich mit `capture` kombiniert (`#pragma omp atomic compare capture`), lässt sich so eine vollständige atomare Compare-and-Swap-Operation inklusive Rückgabe des alten oder neuen Wertes realisieren, wie man sie z. B. von `std::atomic::compare_exchange` in C++ kennt.

#### Speicherordnung
Standardmäßig garantiert `atomic` nur, dass die einzelne Operation selbst nicht unterbrochen werden kann, nicht jedoch, in welcher Reihenfolge ihre Effekte für andere Threads sichtbar werden.
Seit OpenMP 4.0 kann dies über eine zusätzliche Speicherordnungs-Klausel wie `seq_cst` (sequentielle Konsistenz) explizit verschärft werden, z. B. `#pragma omp atomic seq_cst update`.
Dies ist insbesondere dann wichtig, wenn ein atomic-Konstrukt nicht nur zum Schutz eines Zählers, sondern auch zur Synchronisation zwischen Threads (etwa als einfaches Flag) verwendet wird.

## Weitere wichtige Funktionen und Pragmas
Wir wollen nun zum Abschluss von OpenMP noch ein paar weitere wichtige Funktionen vorstellen, die verwendet werden können, um das Verhalten eines parallelen Programms zu beeinflussen.

### Die Anzahl der Threads
Bisher haben wir die Anzahl der Threads immer als gegeben von dem Programm betrachtet.
OpenMP evaluiert in der Regel, wie viele (Hardware-)Threads dem System zur Verfügung stehen und startet entsprechend viele Threads.
Allerdings ist diese Anzahl nicht immer die beste Wahl.
Dafür kann es verschiedene Gründe geben:
- Hardwareseitiges Multithreading: Viele CPUs unterstützen heute hardwareseitiges Multithreading.
  Dies erlaubt es, auf einem Prozessorkern parallel mehrere Prozesse, d.
  h. mehrere Programme oder Programmteile, gleichzeitig ausführen.
  Dies wird erreicht, indem bestimmte Bestandteile eines Prozessorkerns (z.
  B. der Registerspeicher) verdoppelt werden.
  Dem Betriebssystem erscheint dann ein weiterer CPU-Kern und OpenMP startet dann direkt entsprechend viele neue Threads.
  Wir haben dieses Hypertreading schon im ersten Kapitel des Kurses vorgestellt.
  In vielen Programmen aus dem HPC-Bereich ist diese weitere Parallelisierung jedoch nicht lohnend, sodass es wirklich nur Sinn macht, genau so viele Threads zu starten, wie wirklich Kerne vorhanden sind.
- Overhead: Der Overhead, welcher zur Parallelisierung gebraucht wird, steigt mit der Anzahl der Threads an.
  Daher kann es passieren, dass dieser Overhead so groß wird, dass eine weitere Parallelisierung das Programm verlangsamt.
- Rauschen und andere Nutzerinnen und Nutzer: Häufig ist es so, dass Sie nicht der einzige Nutzer oder die einzige Nutzerin auf einem System sein werden, sodass es passieren kann, dass sich die Programme von Ihnen und anderen Leuten überschneiden und dass viele Cores mehrfach genutzt werden.
  Diese Probleme wirken sich stärker aus, wenn man mehr Threads verwendet.
  Aber auch, wenn sie völlig allein auf einem Computer arbeiten, wird das parallele Programm nie das einzige sein, das ausgeführt wird.
  So kann es gut sein, dass das Betriebssystem die Ausführung eines Threads kurz unterbricht.
  Da häufig synchronisiert wird, kann dies zu einer Verlangsamung des Prozesses führen.
- Wartezeiten etc.: In einigen Fällen kann es auch sein, dass es Sinn macht, mehr Threads zu starten, als man Prozessoren hat.
  Dies ist in der Regel der Fall, wenn es viele Wartezeiten (z.
  B. durch IO etc.) gibt, zu welchen einzelnen Threads schlafen gelegt werden können.
  Für die Art der Parallelisierung, die wir in diesem Kurs besprechen, ist dies in der Regel jedoch nicht der Fall, da es hier das Ziel ist, vor allem rechenintensive Teile einer Applikation zu parallelisieren!

```{code-block} c
:caption: omp_set_num_threads
omp_set_num_threads(int n);
```


```{code-block} c
:caption: num_threads
#pragma omp num_threads(n)
```

Die erste Möglichkeit ist die Verwendung der Umgebungsvariable `OMP_NUM_THREADS`.[^9]
Die OpenMP-Laufzeit liest diese Variable ein und verwendet diese dann.
Die Variable gilt daher für alle Programme, die in der Umgebung ausgeführt werden.
[^10]

Alternativ kann die Funktion `omp_set_num_threads` verwendet werden.
Mit dieser kann festgelegt werden, wie viele Threads in den folgenden parallelen Regionen gestartet werden sollen.
Dabei wird der Wert, welcher gegebenenfalls durch die Umgebungsvariable festgelegt worden ist, überschrieben.

Die letzte Möglichkeit ist die Klausel `num_threads`, welche für die folgende parallele Region die Anzahl der Threads festlegt.  Dabei wird auch hier der Wert der Variable, die mit  `omp_set_num_threads()` gesetzt wurde, für diese parallele Region überschrieben.
In der nächsten parallelen Region gilt dann jedoch wieder der vorherige Wert.
Der Ablauf der Entscheidung, wie viele Threads verwendet werden, ist in Abbildung {ref}`fig:numfig` zu sehen.

:::{figure} Bilder/numthread.png
:label: fig:numfig

Wie wird die Anzahl der Threads festgelegt?
:::


:::{exercise} Selbsttestaufgabe 7
Wie viele Threads werden für die parallelen Regionen in Quelltext {ref}`lst:ompnum` jeweils gestartet?

  ```{code-block} c
  :label: lst:ompnum
  :caption: Beispiele für die Anzahl der Threads
  omp_set_num_threads(4);
  #pragma omp parallel num_threads(2)
  {
  #pragma omp single
    printf("Run with %d\ threads\n", omp_get_num_threads());
  }
  #pragma omp parallel
  {
  #pragma omp single
    printf("Now run with %d\ threads\n", omp_get_num_threads());
  }
  ```
:::

### Scheduling
Mit der Direktive `#pragma omp for` werden, wie wir bereits gelernt haben, die Iterationen einer for-Schleife auf die einzelnen Threads aufgeteilt.
Die Frage, die wir hier noch nicht geklärt haben, ist *wie* die Iterationen auf die Threads aufgeteilt werden, d.h. welche Iterationen von welchem Thread ausgeführt werden.
Diese Aufteilung der Iterationen kann durch das Scheduling festgelegt werden.

Die einfachste Art, das Scheduling festzulegen, ist durch die Schedule-Klausel bei der for-Direktive.
Alternativ gibt es `omp_set_schedule` als Funktion. Dabei gilt das Gleiche wie für die Anzahl der Threads: Die Klausel überschreibt den Wert, der mit `omp_set_schedule` festgelegt worden ist für die dann folgende parallele Region.

Es gibt zwei Parameter, welche die Lastaufteilung zwischen den Threads bestimmen: Die Scheduling-Strategie und die Blockgröße (`chunk_size`).
Wir werden im Folgenden die Scheduling-Strategien beschreiben:
- **static:** Bei der Verwendung einer statischen Strategie werden die Iterationen zu Beginn der Ausführung *statisch* verteilt.
  Dabei werden die Iterationen in Blöcke der Größe `chunk_size` aufgeteilt und dann reihum an die einzelnen Threads verteilt.
- **dynamic:** Auch bei einer *dynamischen*
  Verteilung werden die Iterationen in Blöcke der Größe `chunk_size` aufgeteilt.
  Allerdings wird hier die Verteilung nicht statisch vorher festgelegt, sondern dynamisch zur Laufzeit.
  Wenn ein Thread mit einem Block fertig ist, bekommt er einen neuen zugewiesen.
  Auf diese Weise kann, bei einer ungleichen Lastverteilung, die Arbeit besser aufgeteilt werden.
- **guided:** Beim *guided*
  Scheduling werden die Blöcke dynamisch an die Threads verteilt.
  Allerdings ändert sich hier die Anzahl der Iterationen pro Block proportional mit dem Quotienten aus Anzahl der verbleibenden Iterationen und Anzahl der Threads.
  Mit `chunk_size` kann in diesem Fall angegeben werden, wie klein die Blöcke minimal werden.


:::{figure} Bilder/schedule.png
:label: fig:schedule

Verschiedene Scheduling-Strategien
:::

In Abbildung {ref}`fig:schedule` ist dargestellt, wie sich das Scheduling bei drei Threads und 24 Iterationen für verschiedene Scheduling-Strategien unterscheiden kann.
Da bei `dynamic` und `guided` die Aufteilung dynamisch zur Laufzeit festgelegt wird, ist es in diesem Fall nur eine mögliche Verteilung.
Außer diesen Optionen gibt es noch die Optionen `auto`  und `runtime`.

Bei `auto` wird die Entscheidung über das Scheduling an den Compiler und/oder das Laufzeitsystem delegiert. Die Verwendung von `runtime` verschiebt die Entscheidung über das Scheduling auf die Laufzeit, entweder durch die Umgebungsvariable `OMP_SCHEDULE` oder die OpenMP-Implementierung.

### collapse
Die Klausel `collapse(n)` erweitert die Iterationsgröße von perfekt verschachtelten Schleifen, indem die ersten $n$ Schleifen zu einem einzigen *produktförmigen* Iterationsraum zusammengefasst werden. Dadurch kann OpenMP die Arbeit feiner auf Threads verteilen und Lastungleichgewichte einzelner innerer Schleifen vermeiden. Ohne `collapse` bezieht sich eine for-Direktive nur auf die direkt folgende Schleife. Mit `collapse(2)` werden zum Beispiel eine Außen- und Innenschleife gemeinsam verteilt. Formal schreibt der Standard, dass die Semantik der Direktive auf die angegebene Schachtelungstiefe angewandt wird; fehlt die Zahl,  entspricht dies collapse(1). Das Beispiel {ref}`ch3:colabs` zeigt dies für eine einfache verschachtelte Schleife. Anstatt nun nur $NI$ Iterationen auf die Threads aufzuteilen, können so $NI*NJ$ Iterationen verteilt werden.

```{code-block} c
:label: ch3:colabs
:caption: Beispiel mit `collapse`
#pragma omp parallel for collapse(2) schedule(static)
for (int i = 0; i < NI; ++i) {
  for (int j = 0; j < NJ; ++j) {
    A[i*NI+j] = f(i,j);
  }
}
```

Die Operation hat jedoch wichtige Voraussetzungen und Grenzen:  Die verschachtelten Schleifen  müssen „rechteckig“ und perfekt geschachtelt sein: keine Codezeilen zwischen den `for`-Köpfen, keine Abbruchsprünge, und die Grenzen/Schrittweiten der inneren Schleifen dürfen nicht von laufzeitvariablen äußeren Indizes abhängen. Andernfalls ist `collapse` nicht erlaubt oder führt zu undefiniertem Verhalten.

Nutzen Sie `collapse(n)`, wenn viele Threads verfügbar sind und die äußere Schleife zu wenige Iterationen hat oder stark ungleichmäßig verteilt ist; prüfen Sie aber, ob die neue Iterationsordnung zur Datenlokalität Ihres Problems passt.
### Nowait
Die letzte Klausel, die wir kennenlernen ist die Klausel `nowait`. Hinter den parallelen Konstrukten wie einer parallelen for-Schleife ist eine implizite Barriere. Um diese zu umgehen, kann die Klausel `nowait` verwendet werden.
Dies ist z.B. dann nützlich, wenn nacheinander zwei (voneinander unabhängige) for-Schleifen parallelisiert werden sollen.

:::{note} Ausblick: Tasks
Neben den hier vorgestellten Konstrukten bietet OpenMP mit `task` noch ein sehr mächtiges Konstrukt, um unregelmäßige und dynamische Parallelität abzubilden, z. B. bei rekursiven Algorithmen oder der Bearbeitung von Baum- und Graphenstrukturen, bei denen die Anzahl der parallel auszuführenden Arbeitseinheiten vorher nicht bekannt ist.
Da dies den Rahmen dieses Kurses sprengen würde, werden Tasks hier nicht behandelt.
Wer sich dafür interessiert, kann den Kurs *Advanced Parallel Programming* besuchen, in dem OpenMP-Tasks vertieft behandelt werden.
:::

## Zusammenfassung

Dieses Kapitel hat die wichtigsten Konzepte der parallelen Programmierung mit OpenMP eingeführt.

**OpenMP und das Fork-Join-Modell:** OpenMP parallelisiert C-, C++- und Fortran-Programme durch Compiler-Direktiven, Bibliotheksroutinen und Umgebungsvariablen. Das Programm startet mit einem einzigen initialen Thread; beim Erreichen einer parallelen Region wird ein Team von Threads erzeugt (*Fork*), die gemeinsam den parallelen Code ausführen. Am Ende der Region werden alle Threads bis auf den Master beendet (*Join*).

**Direktiven zur Arbeitsverteilung:** Die `parallel`-Direktive öffnet eine parallele Region. Die `for`-Direktive verteilt Schleifeniterationen automatisch auf die Threads – vorausgesetzt, die Schleife erfüllt die OpenMP-Anforderungen (feste Grenzen, keine Modifikation der Zählvariable im Rumpf). Mit `sections` lassen sich voneinander unabhängige Codeblöcke parallel ausführen. Die Konstrukte `single` und `masked` (früher `master`, seit OpenMP 5.1 veraltet) sorgen dafür, dass ein bestimmter Abschnitt nur von einem Thread ausgeführt wird.

**Variablengültigkeit:** OpenMP unterscheidet zwischen geteilten (`shared`) und privaten (`private`) Variablen. Außerhalb einer parallelen Region deklarierte Variablen sind standardmäßig geteilt; Schleifeniterationsvariablen sind privat. Die Klauseln `firstprivate` und `lastprivate` erlauben es, private Variablen mit dem Wert vor der Region zu initialisieren bzw. ihren letzten Wert nach der Region verfügbar zu machen. Die `reduction`-Klausel fasst thread-lokale Teilresultate mit einem assoziativen Operator zusammen.

**Wettlaufsituationen und Synchronisation:** Wenn mehrere Threads gleichzeitig auf dieselbe gemeinsame Variable schreiben, entstehen Datenwettrennen (*data races*), die zu undefiniertem Verhalten führen. OpenMP bietet drei Mechanismen zur Synchronisation: Barrieren (`barrier`) lassen alle Threads aufeinander warten; kritische Abschnitte (`critical`) schützen einen Codeblock vor gleichzeitigem Zugriff; atomare Operationen (`atomic`) sichern einzelne Zuweisungsanweisungen effizient ab.

**Thread-Anzahl und Scheduling:** Die Anzahl der Threads lässt sich über die Umgebungsvariable `OMP_NUM_THREADS`, die Funktion `omp_set_num_threads()` oder die `num_threads`-Klausel steuern. Die Verteilung von Schleifeniterationen auf Threads wird durch die Schedule-Klausel geregelt: `static` verteilt Blöcke fest im Voraus, `dynamic` und `guided` verteilen Blöcke dynamisch zur Laufzeit und eignen sich besser für ungleichmäßige Lastverteilung.


## Lösungen der Selbsttestaufgaben


:::{dropdown} Lösung Selbsttestaufgabe 1
Der Code für den schrittweisen Zugriff sieht so aus:

  ```{code-block} c
  :caption: Schrittweiser Zugriff
  #pragma omp parallel
  {
    for (int i = omp_get_thread_num(); i < N; i += omp_get_num_threads()) {
      c[i] = a[i] + b[i];
    }
  }
  ```
:::


:::{dropdown} Lösung Selbsttestaufgabe 2
Diese Version sollte langsamer sein als die im Kurstext vorgestellte Version.
Der Grund dafür sind die Caches.
Da, bei den meisten modernen Computerarchitekturen, jeder Core einen eigenen L1-Cache hat, sollte ein Thread auch auf Daten zugreifen, die nacheinander im Cache liegen.
:::


:::{dropdown} Lösung Selbsttestaufgabe 3
Die $==$ Grenze wird nur von einem Thread tatsächlich *getroffen*; für alle anderen Threads würde die Zählvariable nur Werte annehmen, die größer oder kleiner sind.
Dies würde also eine komplizierte Analyse der for-Schleife erfordern, um für alle anderen Threads auch eine passende Abbruchbedingung zu finden.
:::


:::{dropdown} Lösung Selbsttestaufgabe 4
Für eine Lösung mit einer geteilten Variable sähe der Loop z.B.
so aus:

  ```{code-block} c
  :caption: Lösung mit geteilter Variable
  #pragma omp parallel for private(i) private(a) shared(a_shared)
  for (i = 0; i < n; i++) {
    a = i + 1;
    printf("Thread %d hat den Wert a = %d fuer i = %d\n", omp_get_thread_num(), a,
           i);
    if (i == n - 1) {
      a_shared = a;
    }
    printf("Wert nach dem parallelen Loop: a = %d\n", a_shared);
  }
  ```
:::


:::{dropdown} Lösung Selbsttestaufgabe 5
Eine mögliche Lösung sähe z.B.
so aus:

  ```{code-block} c
  :caption: Lösung
  #pragma omp parallel default(none) private(i, TID, indx) shared(n, offset, a)
  {
    TID = omp_get_thread_num();
    indx = offset + n * TID;
    for (i = indx; i < indx + n; i++) {
      a[i] = TID + 1;
    }
  } // Ende der parallelen Region
  ```
:::


:::{dropdown} Lösung Selbsttestaufgabe 6
Die Ausgabe ist `Zaehler = 16` (Achtung: Jeder Thread führt die gesamte Schleife aus!
).
:::


:::{dropdown} Lösung Selbsttestaufgabe 7
Der erste Abschnitt wird von zwei Threads ausgeführt, der zweite von vier!
:::

[^1]: Auf diese werden wir später noch eingehen
[^2]: Wie die Anzahl der Threads festgelegt werden kann, wird später erläutert.
[^3]: Einen Überblick über alle Compiler findet man unter <https://www.openmp.org/resources/openmp-compilers-tools/>
[^4]: Damit der Code richtig funktioniert, ist es wichtig, dass `num` innerhalb des parallelen Abschnitts definiert wird.
Warum, werden wir genauer in dem Abschnitt über die Gültigkeit von Variablen erläutern
[^5]: Hier ist es sehr wichtig, zwischen Singular, section, und Plural, sections, zu unterscheiden!
[^6]: In den bisherigen Beispielen sind wir immer von den Standardwerten ausgegangen; der Code oben würde genauso gut ohne die `shared` Klausel funktionieren.
Um die Gefahr von Wettlaufsituationen zu verringern, ist es aber gut, immer explizit anzugeben, ob eine Variable geteilt ist oder nicht!
[^7]: Wir werden später noch möglichkeiten kennen lernen, diese Synchronisation zu vermeiden.
[^8]: Natürlich kann es auch sein, dass wir dies einmal Vergessen. Sollte ihnen ein Beispiel/ eine Musterlösung etc. auffallen, geben sie uns gerne Bescheid.
[^9]: Umgebungsvariablen kann Linux z.B.
mit `env OMP_NUM_THREADS=4` setzen.
[^10]: Umgebungsvariablen funktionieren in Jupyter-Umgebungen, wie wir sie auf Hopper verwenden, nicht.
Daher kann dort diese Möglichkeit nicht genutzt werden.