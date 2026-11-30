# Grundlagen

:::{admonition} Lernziele
Nach diesem Kapitel können Sie:
- erklären, warum parallele Programmierung heute unverzichtbar ist („The Free Lunch is Over"),
- die Begriffe Nebenläufigkeit, Parallelität und Concurrency präzise voneinander abgrenzen,
- den absoluten Speedup, die parallele Effizienz und das Prozessor-Zeit-Produkt berechnen und interpretieren,
- Amdahls Gesetz und Gustafsons Gesetz anwenden und deren unterschiedliche Annahmen erläutern,
- die Begriffe Strong Scaling und Weak Scaling einordnen.
:::

Dieses Kapitel legt die konzeptionellen Grundlagen für den gesamten Kurs. Zunächst klären wir die Begriffe Nebenläufigkeit und Parallelität, bevor wir uns der Frage widmen, warum parallele Hardware heute allgegenwärtig ist. Anschließend beleuchten wir, warum parallele Programmierung trotzdem nicht automatisch vom Compiler übernommen werden kann. Den Abschluss bildet eine Einführung in die quantitative Bewertung paralleler Programme durch Speedup, Effizienz und verwandte Maße.

Normalerweise machen Studierende ihre ersten Erfahrungen im (imperativen) Programmieren und arbeiten dabei mit seriellen Programmen.
In diesen Programmen gibt es einen seriellen Kontrollfluss, das heißt ein Statement wird nach dem anderen ausgeführt.
Man beachte, dass dies auf der Ebene der Hardware so nicht stimmt, aber zumindest die Semantik von Programmen in Pascal oder C ist so definiert.

Dabei ist uns die gleichzeitige, also parallele Verarbeitung von Aufträgen aus dem Alltag durchaus bekannt: Im Supermarkt gibt es mehrere Kassen, um eine größere Anzahl von Kassiervorgängen pro Stunde zu erreichen; und beim Hausbau arbeiten mehrere Maurer oder Maurerinnen gleichzeitig, um ein Haus schneller zusammenzubauen.

Diese Beispiele illustrieren bereits unterschiedliche Arten der Parallelverarbeitung.
Im ersten Beispiel wird die Geschwindigkeit zur Verarbeitung einer größeren Zahl von Aufträgen erhöht, ein konkreter Kassiervorgang dauert allerdings immer gleich lang, egal wie viele Kassen offen sind.
[^2]

Im zweiten Beispiel wird zwar das Erstellen einer Mauer beschleunigt, allerdings müssen hierzu Vorkehrungen getroffen werden, denn die verschiedenen Maurerinnen und Maurer dürfen sich nicht gegenseitig behindern, und ihre jeweiligen Mauerstücke müssen am Ende zueinander passen.
Schließlich: Schon die Wahl der vermeintlich *schnellsten* Kassenschlange ist ein nicht-triviales Problem.
Alle diese Aspekte werden wir auch bei der parallelen Programmierung wiederfinden.

Wir können also festhalten, dass man paralleles Rechnen benutzt, um Probleme mit Computern schneller als seriell zu lösen.
Alternativ setzt man paralleles Rechnen auch dazu ein, in der gegebenen Zeit größere Probleminstanzen lösen zu können
Teilweise setzt man paralleles Rechnen  auch ein, um den Energieverbrauch für die Berechnung der Lösung zu verringern, denn vier Kerne, die mit 1 GHz Taktfrequenz laufen, verbrauchen weniger Energie als ein Kern, der mit 4 GHz Taktfrequenz läuft, und etwa die gleiche Menge an Arbeit verrichtet.

Große Probleme, die Parallel Computing benötigen, gibt es viele.
Bekannt sind Simulationen aus den Naturwissenschaften.
Will man etwa Wind- oder Wettereinflüsse simulieren, so diskretisiert man die entsprechenden Differenzialgleichungen im Ort und in der Zeit: So kann man die Lufthülle der Erde in (genähert) kubische Einheiten (Zellen) der Größe 1 km$^3$ unterteilen und aktualisiert den Zustand jeder Zelle in 10-Minuten-Schritten.
Hierzu braucht man für jede Zelle etwa 200 Gleitkommarechnungen (*FLOP=Floating Point Operation*), d.h. eine 10-Tages-Vorberechnung benötigt etwa $10^{16}$ FLOP, was auf einem Hochleistungs-PC auch heutzutage noch mehrere Tage benötigt.

Möchte man die Lösung genauer haben, könnte man die Seitenlänge der Zellen auf 0,5 km verringern, was die Anzahl der Zellen um den Faktor 8 erhöht.
Die Simulation von Proteinfaltung in der Bioinformatik (mit der Hoffnung, bessere Medikamente in kürzerer Zeit entwickeln zu können) kostet schnell $10^{25}$ FLOP.
Die Erzeugung komplexer, computergenerierter Szenen gelingt heute wieder in Echtzeit, allerdings sind die dazu benötigten Grafikprozessoren (*GPU=Graphics Processing Unit*) massiv-parallele Rechner auf einem Chip.

Daneben gibt es vielfältige Anwendungen in der Analyse großer Datenmengen, die in kurzer Zeit anfallen können (*Big Data*) oder das Durchsuchen großer Datenbestände in kurzer Zeit ("googeln").
Auch der Bereich des maschinellen Lernen, gerade des *Deep Learning*, hat Entwickler von parallelen Algorithmen vor neue Herausforderungen gebracht.
Die effiziente Nutzung vieler paralleler Rechneneinheiten, um z.
B. ein neuronales Netz effizient zu trainieren, ist alles andere als eine triviale Aufgabe.

## Nebenläufigkeit, Parallelität und Concurrency

Die Begriffe Nebenläufigkeit und Parallelität werden häufig synonym verwendet, bezeichnen jedoch unterschiedliche Konzepte. Eine präzise Unterscheidung ist besonders wichtig, wenn es um die Strukturierung und Optimierung von Programmen für moderne Hardware geht.

Nebenläufigkeit beschreibt zunächst die Fähigkeit eines Systems, mehrere Aufgaben *scheinbar* gleichzeitig auszuführen. Dabei ist es nicht notwendig, dass wirklich zwei Recheneinheiten gleichzeitig arbeiten, auch ein Einkernprozessor kann durch schnelles Umschalten zwischen Prozessen den Eindruck erwecken, dass mehrere Programme *nebeneinander* laufen. Das Ziel von Nebenläufigkeit ist also in erster Linie die Strukturierung von Programmen mit mehreren gleichzeitig aktiven Abläufen: etwa wenn eine grafische Benutzeroberfläche Eingaben des Nutzers entgegennimmt, während im Hintergrund Dateien geladen werden.

Parallelität hingegen bezeichnet die gleichzeitige physische Ausführung mehrerer Aufgaben auf verschiedenen Recheneinheiten. Dies setzt Mehrkernprozessoren oder andere parallele Hardware (z. B. GPUs) voraus. Parallelität wird in der Regel eingesetzt, um Berechnungen zu beschleunigen, indem Aufgaben tatsächlich gleichzeitig bearbeitet werden.

Der englische Begriff *Concurrency* wird meist mit Nebenläufigkeit übersetzt, ist jedoch im internationalen Sprachgebrauch etwas weiter gefasst. Concurrency beschreibt allgemein die Fähigkeit eines Systems, mit vielen Dingen gleichzeitig umzugehen, unabhängig davon, ob diese wirklich parallel ausgeführt werden. Parallelism hingegen bezeichnet streng die gleichzeitige Ausführung. Ein oft zitiertes Bonmot von Rob Pike (einem der Entwickler der Programmiersprache Go) fasst es prägnant zusammen:
> Concurrency is about dealing with lots of things at once.
>
> Parallelism is about doing lots of things at once.

Die Unterscheidung lässt sich gut durch eine Küchenmetapher veranschaulichen: Nebenläufigkeit bedeutet, dass zwei Personen abwechselnd die gleiche Küche benutzen, beide Gerichte werden vorbereitet, aber nicht zur selben Zeit gekocht. Parallelität hingegen liegt vor, wenn beide Personen gleichzeitig kochen, weil zwei Kochplatten oder zwei Küchen zur Verfügung stehen.

Zusammenfassend gilt: Nebenläufigkeit/Concurrency ist ein Programmierkonzept zur Strukturierung von Aufgaben, Parallelität ist eine Eigenschaft der tatsächlichen Ausführung. Beide Konzepte sind eng miteinander verwoben – oft wird Nebenläufigkeit als Voraussetzung gesehen, um Parallelität überhaupt effizient nutzen zu können.

(sec:haube)=
## Parallelität "unter der Motorhaube"

Schon unser heutiger PC benutzt Parallelverarbeitung, allerdings ohne dass wir dazu explizit parallele Programme erstellen müssen.
Dieser Parallelismus findet sich auf verschiedenen Ebenen.
Jeder Kern arbeitet superskalar, d.h. mehrere unabhängige Maschinenbefehle des gleichen Instruktionsstroms können sich gleichzeitig in der Ausführung (in verschiedenen Ausführungseinheiten) befinden, s. Kurs *Computersysteme 2*.
Ein multithreaded (oder hyperthreaded) Kern hat mehrere Registersätze für verschiedene Threads, die sich die Ausführungseinheiten des Kernes teilen.
Ein Multi-Kern-Prozessor umfasst mehrere Kerne, auf die das Betriebssystem verschiedene laufende Prozesse verteilt.
In Spezialprozessoren wie den bereits erwähnten GPUs finden sich bis zu mehrere Tausend Kerne, die gleichzeitig ein Bild berechnen.

All dies berührt die Anwendungsprogrammiererinnen und -programmierer allerdings nicht, denn Programme werden weiterhin in seriellen Programmiersprachen geschrieben.
Die Parallelität ist also "unter der Motorhaube" versteckt.

## Warum gibt es überhaupt parallele Rechner? – „The Free Lunch is Over"

Während lange Zeit die Prozessorfrequenzen kontinuierlich stiegen, nimmt seit mehr als 15 Jahren die Anzahl der durch einen Kern pro Sekunde ausgeführten Instruktionen kaum noch zu.

In den 1980er und 1990er Jahren konnte Software fast jedes Jahr schneller werden, ohne dass Programmierer oder die Programmiererin etwas ändern mussten. Der Grund dafür waren zum einen die immer höhere Taktfrequenzen der Prozessoren und zum anderen andere Hardware-Techniken wie Out-of-order Execution, Pipelining oder schnellere und größere Caches.

Das bedeutete: Wer *schlampig* programmiert hatte, konnte trotzdem davon ausgehen, dass sein Programm in zwei Jahren auf neuer Hardware deutlich schneller läuft, also ein *Free Lunch* (kostenloses Mittagessen).
Anfang der 2000er Jahre kam diese Entwicklung jedoch an ihre Grenzen.
Gründe sind unter anderem im Ende des sog. Dennard-Scaling zu finden: Über lange Zeit konnten Transistoren verkleinert und Schaltzeiten reduziert werden, ohne dass die Energiedichte auf dem Chip anstieg (die Schaltspannung konnte proportional reduziert werden).
Bei neueren Chipgenerationen ist dies nicht mehr möglich.
Eine Verringerung der Schaltzeiten würde die Energiedichte des Chips erhöhen, so dass die Wärme nicht mehr abgeführt werden könnte.

:::{admonition} Begriffsklärung: Moores Gesetz vs. Dennard-Scaling
Diese beiden Begriffe werden häufig verwechselt – sie beschreiben jedoch unterschiedliche Phänomene:

**Moores Gesetz** (Gordon Moore, 1965) besagt, dass sich die Anzahl der Transistoren auf einem Chip etwa alle zwei Jahre verdoppelt.
Dies ist eine empirische Beobachtung zur *Transistordichte* und gilt in abgeschwächter Form bis heute – moderne Chips enthalten tatsächlich Milliarden von Transistoren.
Moores Gesetz sagt *nichts* darüber aus, ob diese Transistoren schneller oder energieeffizienter werden.

**Dennard-Scaling** (Robert Dennard, 1974) beschreibt, warum kleinere Transistoren auch *schneller und effizienter* werden: Wenn Transistoren proportional verkleinert werden, kann die Versorgungsspannung ebenfalls reduziert werden, sodass die Leistungsdichte auf dem Chip konstant bleibt.
Dieses Scaling ist Anfang der 2000er Jahre zum Erliegen gekommen, weil die Spannung nicht weiter gesenkt werden konnte, ohne zu viel Leckstrom zu erzeugen.

Die häufige Fehlannahme lautet: *„Transistoren können nicht mehr kleiner werden."*
Die korrekte Aussage ist: *Transistoren werden zwar weiterhin kleiner (Moores Gesetz), aber kleinere Transistoren bringen keine proportionale Steigerung von Taktfrequenz und Energieeffizienz mehr (Ende des Dennard-Scalings).*
Die Konsequenz ist nicht das Ende der Integrationsdichte, sondern das Ende der *kostenlosen* Performancesteigerung.
:::

Auch die Anzahl von Transistoren pro Kern wächst kaum noch, da weitere Ausführungseinheiten oder größere Caches kaum noch Leistungszuwachs bringen.
Stattdessen bringt man immer mehr Kerne in einem Chip unter.
Diese Entwicklung wird durch Abbildung {ref}`fig:processortrend` illustriert.

:::{figure} Bilder/42-years-processor-trend.png
:label: fig:processortrend

Zeitliche Entwicklung von Prozessor-Parametern
:::

Dieser Bruch führte dazu, dass Software nicht mehr automatisch schneller wurde; nur wer in der Lage war, seine Programme parallel auszuführen, konnte die neue Hardwareleistung nutzen. Dies führte zu der bekannten Aussage
> The free Lunch is over!

von Herb Sutter, einem bekannten C++-Experten und Mitglied des C++ Standards Komitees. Diese Aussage ist heute das Schlagwort dafür, dass die Ära der kostenlosen Performancegewinne vorbei ist.

Da das Betriebssystem kaum mehr als 10 Prozesse gleichzeitig ausführungsbereit [^1] hat, muss zur Nutzung eines Chips mit mehr als 10 Kernen ein Anwendungsprogramm parallelisiert sein, um die Hardware komplett nutzen zu können.
Damit betrifft die Erstellung paralleler Programme plötzlich eine Vielzahl von Anwendungsprogrammiererinnen und -programmierern.

Es sei angemerkt, dass die Kerne, die ein paralleles Programm ausführen, sich nicht notwendigerweise in einem Chip befinden müssen, sondern über mehrere Prozessorchips eines Rechners, oder sogar über mehrere Rechner, verteilt sein können.
Genauso müssen die parallelen Prozesse oder Threads, die zu diesem parallelen Programm gehören, nicht notwendigerweise zu einer Betriebssysteminstanz gehören.
Darauf werden wir im Abschnitt über parallele Computerarchitekturen genauer eingehen!

## Warum also paralleles Programmieren?

Seit ca. 50 Jahren untersuchen Wissenschaftlerinnen und Wissenschaftler, ob Programme in einer seriellen Programmiersprache durch einen Compiler in ein paralleles Programm verwandelt werden können.
Man spricht hierbei von *automatischer Parallelisierung*.
So könnten die Nutzung mehrerer Prozessoren und die dabei erwartete Leistungssteigerung ohne Zutun des Anwendungsprogrammierers oder der Anwendungsprogrammiererin erreicht werden.
Allerdings sind die Erfolge hierbei stets bescheiden geblieben.
Bei regelmäßigen Strukturen, wie in Quelltext {ref}`lst:gnd:regular` dargestellt, ist es leicht, die Arbeit auf mehrere Kerne eines Prozessors zu verteilen (solange alle Kerne die gleiche Sicht auf den Speicher haben).


```{code-block} c
:label: lst:gnd:regular
:caption: Regelmäßige Struktur in einem Programm
double a[N], b[N];
init(a, N);
for (int i = 0; i < N; i++) {
  b[i] = a[i];
}
```

Bei $p$ Kernen führt Kern $j$ die Iterationen $j\cdot N/p$ bis $(j+1)\cdot N/p -1$ durch, wobei wir annehmen, dass $N$ durch $p$ teilbar ist.
Dadurch wird die zeitliche Abfolge der Iterationen verändert (es finden jetzt zunächst die Iterationen $0$, $N/p$, $2N/p$, usw.
gleichzeitig statt), was aber erlaubt ist, da es keine Abhängigkeiten zwischen den Iterationen gibt.

Bei komplizierteren Programmstrukturen, wie etwa *Sortieren eines Arrays*, sind allerdings spezielle parallele Algorithmen notwendig, um mehrere Kerne effizient nutzen zu können.
Der Compiler müsste also die Muster des Programms erkennen.
Solange dies nicht zuverlässig gelingt, muss der Anwendungsprogrammierer dies übernehmen.
Das kann er oder sie allerdings nur in dem Rahmen, in dem ihm oder ihr, zum Beispiel in Form einer Programmbibliothek, entsprechende Routinen zur Verfügung gestellt werden.

Die Bibliothek enthält parallele Varianten von Algorithmen, und die Programmierer  ruft diese auf, sodass der Programmfluss selbst seriell bleibt, und nur die Ausführung einzelner, aufwändiger Operationen parallelisiert abläuft, aber erneut *unter der Motorhaube*, also unsichtbar für die Programmiererin.

Im Bereich des numerischen Rechnens gibt es mit PBLAS eine solche Bibliothek.
Auch im Bereich des maschinellen Lernens gibt es viele Frameworks, welche scheinbar automatisch schnell auf große Rechner portiert werden können.
Dies ist aber nur möglich, weil viele Entwicklerinnen und Entwickler lange parallele Codes entwickelt und optimiert haben, die nun durch Anwenderinnen und Anwender einfach verwendet werden können.

Ein serielles Programm zu verwenden und dies einfach auf einem Parallelrechner laufen zu lassen, funktioniert nicht.
[^3]

## Bewertung von Parallelen Programmen
Das Ziel bei der Parallelisierung eines Programms ist es in der Regel, ein vorhandenes Programm schneller zu machen und die vorhandene Hardware möglichst effizient auszunutzen.

Bei der Bewertung paralleler Programme spielt daher die *Laufzeit* eines Programms eine wichtige Rolle.
Wir nehmen hierbei zunächst an, dass die *serielle* Laufzeit $t_s$ eines Programms fest ist, d.h.
unabhängig von den Eingabedaten und bezogen auf eine feste Maschine.
Ein solches Verhalten gilt zum Beispiel für ein Programm, das eine dicht besetzte Matrix $A$ mit einem Vektor $b$ multipliziert, dargestellt in Quelltext {ref}`lst:gnd:matrix`.


```{code-block} c
:label: lst:gnd:matrix
:caption: Matrix-Vektor Multiplikation
for (i = 0; i < N; i++) {
  c[i] = 0;
  for (j = 0; j < N; j++) {
    c[i] += A[i][j] * b[j];
  }
}
```

Wird nun eine parallele Version des Programms erstellt und auf einer Maschine mit $p$ Kernen ausgeführt, dann sei $t(p)$ die Laufzeit des parallelen Programms.
Die Beschleunigung, die ein serielles Programm durch die Parallelisierung erfährt, nennt man (absoluten) *Speedup*:

(speedupeq)=
$$
S(p) = t_s / t(p)
$$

Man beachte, dass in einer Reihe von Publikationen nicht $t_s$, sondern $t(1)$ benutzt wird, also die Zeit, die das parallele Programm mit einem Kern benötigt.
Man nennt $t(1)$ auch den *relativen* Speedup.
Allerdings ist dies unfair, da das parallele Programm oft zusätzlichen Code enthält, der bei nur $p=1$ Core keine Auswirkung erzielen kann.
In diesem Fall gilt $t(1) > t_s$ und der relative Speedup ist somit größer als der absolute Speedup.
Insbesondere ist in dieser Situation der absolute Speedup $S(1) < 1$, d.h.
das parallele Programm auf einem Kern ist langsamer als das serielle Programm.
Das minimale $p$, für das $S(p)>1$ wird, nennt man den *Break-Even-Point*.

Im Fall der Matrix-Vektor-Multiplikation können in einer Shared-Memory-Maschine die Iterationen blockweise auf die verschiedenen Kerne verteilt werden.
In einer Message-Passing-Maschine müssen auch die Matrix auf die verschiedenen Rechenknoten aufgeteilt und der Vektor auf alle Knoten repliziert werden, damit jeder Knoten die für seine Berechnungen benötigten Daten vorliegen hat.
In beiden Fällen wird die eigentliche Arbeit gleichmäßig auf die Recheneinheiten verteilt, allerdings führt die Koordination bzw.
Datenverteilung zu zusätzlichem Aufwand.

:::{exercise} Selbsttestaufgabe 1
Gegeben ist ein Programm mit serieller Laufzeit $t_s = 100\,\mathrm{s}$ und parallelen Laufzeiten gemäß der Tabelle unten.

Bestimmen Sie den absoluten Speedup für jeden Wert von $p$ und bestimmen Sie den Break-Even-Point.


| $p$ | $t(p)$ |
| --- | --- |
| 2 | 110 |
| 4 | 90 |
| 6 | 70 |
:::

Intuitiv geht man davon aus, dass $S(p) \leq p$ sein muss, denn mit $p$ Cores kann man nicht mehr als $p$-mal so schnell sein wie mit einem Core.
Dies stimmt, solange man nur die Rechenleistung betrachtet.
Allerdings enthalten Cores auch Speicherelemente, wie zum Beispiel Caches.
Da man mit der Anzahl der Cores auch die Gesamtgröße der Caches erhöht, kann es sein, dass die Hitrate höher wird, und so gibt es Beispiele, bei denen $S(p) > p$ erreicht wird.
Man nennt dies *superlinearen* Speedup.

Neben dem Speedup gibt es als abgeleitetes Maß die parallele Effizienz

(effizienz)=
$$
E(p) = S(p) / p \;
$$

Unter der Annahme, dass $S(p) \leq p$, ist die Effizienz auf das Intervall $[0:1]$ beschränkt.
Je näher an 1 die Effizienz bleibt, insbesondere bei wachsender Core-Anzahl $p$, desto besser skaliert das parallele Programm.

:::{exercise} Selbsttestaufgabe 2
Berechnen Sie die parallelen Effizienzen für die parallele Version des Programms aus Selbsttestaufgabe 1.
:::

### Amdahls Gesetz und Gustafsons Gesetz
Bei vielen Anwendungen ist der Speedup aber noch nicht einmal linear, d.h.
proportional zur Anzahl der Kerne.
Denn die Koordination der verschiedenen Rechenressourcen kostet ebenfalls Zeit.

Nehmen wir an, dass das Aufsummieren von 10 Zahlen $1\mu s$ dauert.
Seriell dauert dann das Aufsummieren von 100 Zahlen $t_s=10\mu s$.
Beschäftigen wir $p=10$ Kerne, so kann jeder 10 Zahlen innerhalb $1\mu s$ addieren, sodass nur noch 10 Teilergebnisse vorliegen.
Diese können von einem der Kerne in einer weiteren Mikrosekunde aufaddiert werden.
Es gilt also $t(10)=2\mu s$.
Damit beträgt der Speedup lediglich $S(10)=10 \mu s / 2 \mu s=5$ und nicht 10.

Gene Amdahl hat ein Programm mit einer festen seriellen Laufzeit $t_s$ so modelliert, dass es einen Anteil $f$ der seriellen Laufzeit hat, der nicht parallelisierbar ist, zum Beispiel für Koordination oder Initialisierung.
Der Rest der seriellen Laufzeit soll auf $p$ Cores optimal parallelisierbar sein.
Damit ergibt sich:

(Amdahl1)=
$$
t(p) = f\cdot t_s + \frac{(1-f)t_s}{p}
$$

Hiermit kann man nun den Speedup berechnen:

(Amdahl2)=
$$
S(p) = \frac{t_s}{t(p)} = \frac{f\cdot t_s +(1-f)t_s}{f \cdot t_s+\frac{(1-f)t_s}{p}} = \frac{f + (1-f)}{f+\frac{(1-f)}{p}} = \frac{1}{f+\frac{1-f}{p}}
$$

Abbildung {ref}`fig:amdahl` zeigt den Verlauf des Speedups $S(p)$ für verschiedene $f$.

:::{figure} Bilder/amdahl.png
:label: fig:amdahl

Speedup für verschiedene serielle Anteile $f$.
:::

Bildet man nun den Grenzwert des Speedups, so erhält man:

(Amdahl3)=
$$
\lim_{p\to\infty} \frac{t_s}{t(p)} = \lim_{p\to\infty} \frac{1}{f+\frac{1-f}{p}} = \frac{1}{f}
$$

Man nennt dies *Amdahls Gesetz*.

:::{exercise} Selbsttestaufgabe 3
Berechnen Sie eine Obergrenze für den maximal möglichen Speedup eines Programms mit einem seriellen Anteil von 2 %.
:::

Amdahls Gesetz ist pessimistisch, denn es geht davon aus, dass man für eine *gleichbleibende* Arbeitsmenge immer mehr Ressourcen investiert.
Dies entspricht nicht der Realität, denn um einen Zaun von 10 Metern Länge zu streichen, lässt man nicht 100 Malerinnen und Maler kommen.
Bei einem Zaun von 1000 Metern Länge sieht das schon anders aus, und für einen Zaun von 10000 Metern Länge sind vielleicht 500 Malerinnen und Maler adäquat.
Diese Erfahrung hat Gustafson mit dem skalierbaren Speedup formalisiert.

> **Gustafsons Law**

Wie auch Amdahl geht Gustafson davon aus, dass ein Programm nie vollständig parallel ausgeführt werden kann, da einige Teile, wie Prozessinitialisierung oder Speicherallokation nur einmalig auf einem Prozessor ablaufen.
Allerdings beobachteten er und seine Kollegen, dass dieser serielle Anteil nicht anstieg, wenn das Problem und das System skaliert wurden.

Wie auch Amdahl zerlegt Gustafson den Programmlauf in Abschnitte, die entweder vollständig seriell oder vollständig parallel ablaufen und fasst sie zu jeweils einer Gruppe zusammen.
Die Laufzeit des parallelen Teils bleibt jedoch konstant, da mit der Anzahl der Prozessoren auch das Problem skaliert wird.

Sei $t(p)$ die Laufzeit auf einem parallelen System mit $p$ Prozessoren. Davon laufen ein Anteil $f$ seriell auf einem Prozessor und der Anteil $(1-f)$ gleichmäßig auf allen $p$ Prozessoren – wobei das Problem so skaliert wird, dass dieser parallele Anteil konstant bleibt.
Auf einem seriellen System dauert der parallele Teil $p$-mal länger, daher gilt: $t(1) = f \cdot t(p) + p \cdot (1-f) \cdot t(p)$.
Damit ergibt sich für den skalierten Speedup nach Gustafson:

(Gustavson2)=
$$
S(p) = \frac{f+p(1-f)}{ f+ (1-f)} = f+p(1-f)
$$

Da der serielle Teil bei größer werdenden Problemen und mehr Prozessoren immer unbedeutender wird (also f gegen null geht), geht bei Gustafson der Speedup gegen die Anzahl der Prozessoren.

> **Strong und Weak Scaling**

In (wissenschaftlichen) Veröffentlichungen, die sich mit dem Speedup von neuen Algorithmen, Methoden zur Parallelisierung oder parallelen Computerarchitekturen befassen, spricht an in diesem Zusammenhang häufig auch von *Strong Scaling* und *Weak Scaling*.
Beim Strong Scaling wird die Problemgröße konstant gehalten, während die Anzahl der parallelen Prozesse erhöht wird, beim Weak Scaling dagegen wird die Problemgröße gemeinsam mit der Anzahl der Prozesse skaliert.

### Overhead
Es gibt noch einen weiteren Grund, warum ein paralleles Programm keinen guten Speedup erreicht: den Overhead.
Es gibt eine Menge Ursachen von Overhead, die sich je nach Programmiermodell und Architektur unterscheiden.

Das Erstellen paralleler Regionen, das Laden spezieller Laufzeitbibliotheken, die Synchronisierung von Threads oder Prozessen, die Kommunikation zwischen Threads oder Prozessen - all dies erfordert Zeit.
In einer seriellen Version eines Programms müssen wir dafür keine Zeit aufwenden.
Die zusätzliche Ausführungszeit, die durch die Parallelisierung entsteht, nennen wir *Parallelisierungsoverhead*.
In vielen Fällen ist daher eine Parallelisierung nur bei größeren Problemgrößen sinnvoll, da sonst der Overhead schnell den Nutzen übertrifft.
Man kann die Ausführungszeit eines Programms in folgende Zeiten unterteilen:
- $t_{comp}$: Berechnungen (unter Verwendung von Daten im lokalen Speicher der Prozessoren)
- $t_{comm}$: Austausch von Daten zwischen Prozessoren
- $t_{wait}$: Wartezeit (z.B. aufgrund ungleicher Auslastung der verschiedenen Prozessoren)
- $t_{sync}$: Synchronisierung der Prozessoren
- $t_{place}$: Zuweisung von Aufgaben an einzelne Prozessoren
- $t_{start}$: Starten der parallelen Aufgaben auf allen Prozessoren

Damit kann man Folgendes definieren:
- Setup-Zeit: $t_{place} + t_{start}$
- Overhead: $t_{comm} + t_{wait} + t_{sync}$

Die Setup-Zeit trägt zum Parallelisierungsoverhead bei, wenn sie Arbeit beschreibt, die im seriellen Programm nicht auftritt.

### Prozessor-Zeit-Produkt
Ein weiteres Maß zur Bewertung eines parallelen Programms ist das *Prozessor-Zeit-Produkt*:

$$
PTP(p) = t(p) \cdot p
$$

Man stelle sich dabei vor, dass $p$ Cores jeweils in der Zeit $t(p)$ Arbeit verrichten.
Die dahinter liegende Annahme ist, dass keiner der Cores jemals idle wird, d.h. auf einen anderen Core warten muss oder vorzeitig seine Mitarbeit beendet.
Unter der Annahme, dass $S(p) \leq p$ und unter Zuhilfenahme des absoluten Speedups (Gleichung ({ref}`speedupeq`)) folgt $PTP(p) \geq t_s$.
Dies erscheint natürlich, denn die durch das serielle Programm auszuführende Arbeit wird ja nicht dadurch weniger, dass es parallelisiert ist.
Daneben gibt es auch die sogenannte *Work*, die dem Prozessor-Zeit-Produkt abzüglich der idle-Zeiten entspricht.
Auch sie ist mindestens so groß wie $t_s$.

Oft ist man nicht an den exakten Werten für Speedup und Effizienz interessiert, sondern an der asymptotischen Entwicklung.
Wir betrachten als Beispiel ein Programm, das die Summe der Elemente eines Arrays berechnet, wobei wir davon ausgehen, dass das Array bereits mit Werten initialisiert ist.


```{code-block} c
:label: lst:gnd:array
:caption: Berechnung der Summe aller Elemente eines Arrays
int A[N];
int summe = 0;

for (int i = 0; i < N; i++) {
  summe += A[i];
}
```

Die serielle Laufzeit ist $t_s=O(N)$.
Bei der Parallelisierung des Programms summiert zunächst jeder der $p$ Cores ein Teilarray der Länge $N/p$ auf, danach schreiben die Cores die Teilergebnisse in ein Array der Länge $p$ und ein Core[^4] bildet die Summe in Zeit $O(p)$.
Abbildung {ref}`fig:parsum` illustriert den Ablauf.
Die parallele Laufzeit beträgt also $t(p)= O(N/p) + O(p)$.
Solange $p=O(\sqrt{N})$, gilt $t(p)=O(N/p)$ und der Speedup beträgt $S(p)=O(p)$.

:::{figure} Bilder/parsum.png
:label: fig:parsum

Ablauf der parallelen Summierung eines Arrays.
:::

Wird $p$ allerdings asymptotisch größer als $\sqrt{N}$, so dominiert das serielle Aufsammeln der Teilergebnisse durch einen Core die parallele Laufzeit.
Damit beträgt der Speedup asymptotisch weniger als $O(p)$.
Auch das PTP ist nicht mehr optimal, denn es beträgt asymptotisch mehr als $N$.
Die Work hingegen bleibt optimal bei $O(N)$, denn im ersten Teil arbeiten $p$ Cores für $O(N/p)$ Zeiteinheiten, im zweiten Teil arbeitet ein Core für $O(p)=O(N)$ Zeiteinheiten.

Im Fall $p>\sqrt{N}$ ist es besser, wenn in einem ersten Schritt $p/2$ Cores jeweils zwei Teilergebnisse aufsummieren, sodass ein Array der Länge mit $p/2$ mit Teilergebnissen resultiert.
Nun können $p/4$ Cores je zwei Teilergebnisse aufsummieren und diese Reduktion wird insgesamt $\log_2(p)$ mal durchgeführt, bis nur noch das Gesamtergebnis übrig ist.
Wenn man die Berechnung zeichnet, ergibt sich die Struktur eines balancierten Binärbaums.
Der letzte Schritt der Berechnung erfordert also nicht mehr Zeit $O(p)$, sondern nur noch Zeit $O(\log p)$ und somit die Gesamtzeit $O(N/p)+O(\log p)$, womit der Speedup bis $p=O(N/\log N)$ optimal bleibt.

:::{exercise} Selbsttestaufgabe 4
Bestimmen Sie PTP und Work für die Binärbaumaddition von $p$ Zahlen durch $p$ Cores.
:::

Da parallele Prozesse häufig miteinander synchronisiert werden oder Daten austauschen müssen, muss man zusätzlich unterscheiden zwischen der Zeit $T_{comp}$, die für Berechnung, und der Zeit $T_{comm}$, die für Kommunikation verbraucht wird.
Außerdem muss betrachtet werden, ob sich Kommunikationen und Berechnungen überlappen können oder ob sie wegen Abhängigkeiten nacheinander ausgeführt werden müssen.

Ist $T_{comp}\gg T_{comm}$, so nennt man die Anwendung *computation-bound*, d.h. begrenzt durch die Berechnungen.
Ist hingegen $T_{comp}\ll T_{comm}$, so nennt man die Anwendung *communication bound*, d.h.
sie ist begrenzt durch die Kommunikationen.

## Parallele Computerarchitekturen

:::{figure} Bilder/SIMD.png
:figclass: margin
:label: fig:Flynn

Einteilung paralleler Rechner nach Flynn
:::

Die *klassische* Einteilung von Computerarchitekturen geht auf Michael Flynn in den 1970ern zurück, der die Anzahl von Instruktionsströmen und Datenströmen betrachtete.
Eine schematische Darstellung der Taxonomie nach Flynn ist in Abbildung {ref}`fig:Flynn` dargestellt.
An einigen Punkten durchmischen sich Programmiermodelle und Computerarchitekturen.
Das hat den einfachen Grund, dass nicht alle Programmiermodelle für alle Arten von Architekturen geeignet sind.
Wir verstehen hier die Einteilung erst einmal nach Computerarchitektur.

Ein einzelner Core wird als SISD (*Single Instruction Single Data*) bezeichnet, da es nur einen einzelnen Kontroll- und Instruktionsfluss gibt und jede Instruktion nur auf einem Datum ausgeführt wird.
Bei Vektorprozessoren (oder Vektoreinheiten heutiger Cores, z.
B.
AVX oder SSE) wird eine Instruktion auf eine Vielzahl von Daten gleichzeitig angewendet.
Solche Architekturen nennt man SIMD (*Single Instruction Multiple Data*).
Auch Multicore-Prozessoren, bei denen die Cores alle die gleiche Instruktion erhalten, fallen in diese Kategorie.

Eine weitere Architektur, die häufig hier zugerechnet wird, sind GPUs.
Auch bei GPUs führt eine Vielzahl von parallelen Threads die gleiche Instruktion auf unterschiedlichen Daten aus.
Arbeiten mehrere Cores (entweder mit gemeinsamem Speicher oder mit getrenntem Speicher pro Core, und Kommunikation zwischen den Cores) an einem Problem, so spricht man von MIMD (*Multiple Instruction Multiple Data*).
Als Spezialfall von MIMD gilt SPMD (*Single Program Multiple Data*), bei dem jeder Core seinen eigenen Programmzähler hat, allerdings alle Programmzähler sich innerhalb des gleichen Executable bewegen.
Die Klasse MISD gilt als leer.
Die Unterteilung nach Flynn, mit der Ausnahme von SIMD, hat heute in der Praxis nur noch eine geringe Bedeutung, mittlerweile unterscheidet man Maschinen eher nach der Speicherstruktur.
### Gemeinsamer und getrennter Speicher

:::{figure} Bilder/sharedvsdist.png
:figclass: margin
:label: fig:sharedvsdistr

Struktur von Shared-Memory- und Message-Passing-Systemen
:::

Haben alle Cores Zugriff auf den gleichen Speicher, so spricht man von *Shared-Memory-Systemen*.
Hat jeder Core seinen eigenen Speicher, und ist der Austausch zwischen den Cores nur mittels expliziter Kommunikation möglich, so spricht man von *Distributed Memory-* oder *Message-Passing-Systemen*.
Eine schematische Darstellung der unterschiedlichen Ansätze ist in Abbildung {ref}`fig:sharedvsdistr` zu sehen.

Allerdings fordert Shared Memory nicht, dass tatsächlich physikalisch ein gemeinsamer Speicher vorhanden ist, der von allen Cores gleich angesprochen werden kann.
Erweitert man Caches und die Speicherverwaltung so, dass sie auch Daten aus anderen Speichern (mittels Netzwerkkommunikation) abrufen können, spricht man von *Virtual Shared Memory* oder *Distributed Shared Memory*, je nachdem, ob die Caches in Soft- oder Hardware realisiert sind.

Da der Zugriff auf eine Speicherzelle nun verschieden lange dauert, abhängig davon, wo das Datum gespeichert ist, spricht man von *Non-Uniform Memory Access (NUMA)* im Gegensatz zu *Uniform Memory Access (UMA)* innerhalb eines Rechners.
Werden in NUMA-Systemen auch nicht-lokale Daten in konsistenten Caches gehalten, so spricht man von CC-NUMA (CC=cache coherent), ansonsten von NCC-NUMA.
Heutige Systeme, die über mehrere CPUs (oder Sockel) verfügen, sind klassische CC-NUMA Systeme, da der Zugriff eines CPU-Kerns auf die jeweiligen Speicher unterschiedlich lange dauert.

Die Unterscheidung in Shared- und Distributed-Memory-Maschinen findet sich nicht nur in der Architektur der Maschine, sondern auch bei der Struktur der Programmiersichtweise.

Natürlich ist es am einfachsten, wenn die Programmiersichtweise zur Struktur der Hardware passt.
Allerdings haben auch Mischformen ihre Berechtigung, da sie die Portierbarkeit erhöhen.
So kann beispielsweise ein Message-Passing-System auch auf Shared-Memory-Multicore-Hardware aufgebaut werden.
Die Kommunikation zwischen den Prozessen findet dann nicht über ein Netzwerk, sondern sehr viel schneller über den Shared Memory statt.
Im umgekehrten Fall (Shared-Memory-Programmierung auf einer Message-Passing-Hardware) spricht man von *User-Space-Virtual-Shared-Memory*.

### Cluster-Computing
Cluster ist ein englischer Begriff, der übersetzt *Anhäufung* bedeutet.
Entsprechend besteht ein Cluster aus vielen einzelnen Computersystemen, die entweder gleichzeitig ein paralleles Programm oder viele voneinander unabhängige serielle Programme abarbeiten oder durch Redundanz die Verfügbarkeit erhöhen.

> **Arten von Clustern**

Im ersten Fall wird der Cluster als sogenannter HPC-Cluster betrieben (High-Performance-Computing).
Das primäre Ziel besteht dabei darin, die Verarbeitungszeit (*makespan*) eines parallelen Programms zu minimieren.
Im zweiten Fall will man möglichst viele Programme pro Zeiteinheit abarbeiten, d.h.
den Cluster möglichst gut ausnutzen.
Man spricht dann vom High-Throughput-Computing (kurz HTC), weil hier der Durchsatz maximiert wird.
Im dritten Fall eines High-Availability-Clusters (kurz HA) erhöht man die Verfügbarkeit von Rechenleistung, indem man beim Ausfall von Computern schnell auf ein Ersatzsystem umschaltet.

:::{figure} Bilder/beowolf.png
:figclass: margin
:label: fig:beowulf

Aufbau eines einfachen Beowulf Clusters
:::

Wir wollen uns zunächst vor allem auf HPC-Systeme konzentrieren, da hier das *parallele Programmieren*, also die Entwicklung eines Programms, dass effizient auf einem parallelen Cluster ausgeführt werden kann, die eigentliche Herausforderung ist.
Das gleiche Programm in mehreren Instanzen gleichzeitig auszuführen, oder viele Programme parallel auf einem solchen System, erfordert keine parallele Programmierung im eigentlichen Sinn.

Cluster können sehr leicht und preiswert mit Standard PC-Komponenten realisiert werden, aber gerade im HPC Bereich kommt oft Spezial-Hardware zum Einsatz.

Der erste Cluster wurde 1994 bei der NASA entwickelt.
Die beiden Väter des sogenannten Beowulf Clusters waren Thomas Sterling und Donald Becker.
Der erste derartige Parallelrechner bestand aus 16 Standard-PCs, mit 100 MHz getakteten Intel DX-4 Prozessoren.
Die Knoten liefen unter dem Linux-Betriebssystem und waren über ein 10 MBit/s Ethernet vernetzt.
Als Programmierschnittstelle zur parallelen Programmierung wurde PVM (Parallel Virtual Machine) eingesetzt.
Als Anwendung wurden zweidimensionale kompressible Strömungen berechnet.
Dabei wurde ein Speedup von $13,33$ und eine Effizienz von $83\,\%$ erreicht.
Der Name Beowulf wurde von Thomas Sterling nach einem englischen Heldenepos ausgewählt.
Ein Epos ist eine weitläufige und ausschweifende Erzählung in Gedichtform.
Der Held der Erzählung ist Beowulf.
Der Name wurde gewählt, weil Beowulf einen äußerst festen Händedruck hatte.
Zitat: *"Beowulf .
.. has thirty men’s heft of grasp in the gripe of his hand"*.
Beowulf Cluster waren Mitte bis Ende der 90er Jahre das Vorbild für viele Eigenbau-Cluster.

Ein Beowulf-Cluster besteht in der Regel aus einem Server-Knoten und einem oder mehreren Client-Knoten, die über Ethernet oder ein anderes Netzwerk verbunden sind.
Der Server-Knoten oder auch Head-Node steuert das gesamte Cluster und stellt den Client-Knoten Dateien zur Verfügung.
Er ist auch die Konsole des Clusters und das Tor zur Außenwelt, die Client-Knoten sind häufig nicht direkt zu erreichen.
Große Beowulf-Maschinen können mehr als einen Server-Knoten haben, und möglicherweise weitere Knoten, die für bestimmte Aufgaben zuständig sind, z.
B.
Konsolen oder Überwachungsstationen oder Server, die sich nur um die Ein- und Ausgabe großer Datenmengen kümmern.

In den meisten Fällen sind die Client-Knoten in einem Beowulf-System stumm, je stummer, desto besser.
Das bedeutet, dass dort keine Dienste laufen, welche den Ablauf der rechnenden Programme stören könnten.
Die Systeme sind rein passiv und bekommen Anfragen vom Server-Knoten.
Die Knoten werden vom Server-Knoten konfiguriert und kontrolliert und tun nur das, was ihnen aufgetragen wird.
In einer plattenlosen Client-Konfiguration kennt ein Client-Knoten nicht einmal seine IP-Adresse oder seinen Namen, bis der Server es ihm mitteilt.

Bei vielen Beowulf Clustern verfügen die Clients nicht über ein eigenes Dateisystem, sondern holen alle Daten, die benötigt werden, über ein paralleles oder Netzwerkdateisystem.

Einer der wichtigsten Unterschiede zwischen Beowulf und einem *Cluster of Workstations (COW)* besteht darin, dass sich Beowulf eher wie ein einzelner Rechner verhält als viele Workstations.
In den meisten Fällen haben die Client-Knoten weder Tastaturen oder Monitore und werden nur über eine Fernanmeldung (z.
B. ssh)  oder möglicherweise ein serielles Terminal angesprochen, wenn sie überhaupt direkt erreichbar sind.
In Abbildung {ref}`fig:beowulf` ist das Schema eines solchen Clusters dargestellt.
### Heutige HPC-Cluster

Heutige HPC-Cluster bestehen aus vielen parallelen Knoten, welche mit einem Hochgeschwindigkeitsnetzwerk miteinander verbunden sind.
Auf der Top500 Liste[^5] werden zweimal im Jahr die schnellsten Rechner der Welt gekürt.
Im Juni 2022 wurde das weltweit erste Exascale-System, *Frontier*, dort zum schnellsten System der Welt gekürt.
Allerdings meldet China seit 2022 wegen der amerikanischen Technologiesanktionen keine Systeme mehr an die TOP500 und es gibt Hinweise darauf, dass China bereits vorher ein Exascale-System hatte. Auch viele Hyperscaler wie Amazon, Google, Microsoft und Meta  lassen ihre Supercomputer nicht mehr aufnehmen.

:::{figure} Bilder/Performance_croped.png
:label: fig:performance

Entwicklung der Performance der Top500 Systeme, Quelle: www.top500.org
:::

Exascale-Computing bezeichnet Rechensysteme, die mindestens 1 exaFLOPS, d.h. $10^{18}$ IEEE754 Double-Precision Operationen pro Sekunde berechnen können.

Das Aktuell (Juni 2025) schnellste System ist El Capitan, welcher am Lawerence Livermore National Lab in den USA steht. Sowohl bei *EL Capitan*[^6] als auch bei *Frontier*[^7] handelt es sich, wie bei den meisten Systemen auf den vorderen Plätzen der Top 500 Liste, um heterogene Systeme, also Systeme, welche ihre Geschwindigkeit aus sogenannten Beschleunigern, in diesem Fall GPUs, bekommen.
El Capitan besteht aus insgesamt 11.136 Rechnern, Nodes oder Knoten genannt.
Jeder Knoten hat eine AMD-EPYC-MI300A CPU mit je 96 Kernen und vier MD MI300A-GPUs.

Vernetzt sind die GPU mit *Slingshot*, einem Ethernet-kompatiblen Netzwerk, das von HPE-Cray speziell für das Hochleistungsrechnen entwickelt wurde.

Das derzeit schnellste europäische/deutsche System ist der *Jupiter Booster *[^8] am Forschungszentrum in Jülich (Juni 2025, Platz 4).
Der Jupiter Booster kommt auf eine theoretische Leistung 930.00 PFLOPS = 930,00e15 FLOPS.
Wir wollen im Folgenden etwas genauer auf den Aufbau von Jupiter eingehen.

Das Jupiter System in Jülich  soll in Zukunft aus aus zwei Systemen bestehen: Dem klassischen Cluster Modul und dem Booster Modul, derzeit ist nur das Booster Modul lauffähig. Dazu sind noch weitere Module, wie ein Quanten-Modul oder ein Neuromorphes Modul, geplant.

Die Idee hinter dieser Architektur ist, dass nicht alle Computerarchitekturen für alle Probleme gleich gut geeignet sind, welches das Forschungszentrum Jülich schon länger verfolgt (Modular Supercomputing).
So lassen sich bestimmte Algorithmen besonders gut auf GPUs berechnen, für andere Aufgaben dagegen sind sie ungeeignet und man bevorzugt starke CPUs oder gar FPGAs.

Die $\approx 6000$ Knoten des Booster-Moduls verfügen  über  jeweils vier  NVIDIA GH200 Grace-Hopper Superchips.  Die CPU ist eine NVIDIA Grace-Prozessorarchitektur, die auf Arm Neoverse-V2-Kernen basiert. Sie verfügt über 72 Rechenkerne mit einer Basistaktfrequenz von 3,1 GHz. Für die Speicheranbindung wird moderner LPDDR5X-Speicher eingesetzt, der eine Kapazität von 120 GB pro Knoten bietet und mit einer Bandbreite von 512 GB/s arbeitet.

Als Beschleuniger kommt eine NVIDIA Hopper-GPU zum Einsatz. Diese besitzt 132 Streaming Multiprocessors und ist mit 96 GB HBM3-Speicher ausgestattet. Der Hochbandbreitenspeicher erreicht eine Datenrate von 4 TB/s, was die GPU besonders für speicherintensive numerische Simulationen und KI-Anwendungen prädestiniert.

:::{figure} Bilder/JupiterNode.drawio.pdf
:label: fig:Jnode

Jupiter Booster-Knoten
:::

Eine zentrale Rolle spielt die Verbindung zwischen CPU und GPU: Hier wird NVIDIA NVLink-C2C verwendet, das einen Datendurchsatz von 900 GB/s ermöglicht. Damit können CPU und GPU sehr viel enger zusammenarbeiten als in herkömmlichen Systemen mit PCIe-Anbindung, wodurch Speicher und Daten praktisch ohne Engpässe geteilt werden können.

Jeder Nvidia-Superchip verfügt zudem über eine eigene Infiniband Connect-X7 Netzwerkkarte.

Infiniband ist eine Netzwerktechnologie, welche in vielen HPC-Systemen verwendet wird.
Infiniband ist besonders performant und ermöglicht es durch Techniken wie direkten entfernten Speicherzugriff (*remote direct memory access* (RDMA)) Daten ohne viel CPU-Einsatz und ohne das Betriebssystem einzubeziehen, zwischen zwei Knoten zu übertragen.
Dies ist im HPC-Bereich sehr wichtig, da versucht wird, jeden CPU-Zyklus einzusparen.

Nach GigaBit Ethernet ist Infiniband das am weitesten verbreitete Netzwerk in HPC-Systemen
In den Top20 Systemen finden sich nur Systeme mit Infiniband oder einem händlerspezifischen/proprietären Netzwerk wie HPE Slingshot (welches als GigaBit Ethernet gezählt wird) oder das japanische Tofu-Interconnect.

Der Grund dafür ist, dass die verwendeten Netzwerktechnologien oft um ein Vielfaches langsamer sind als bei klassischen HPC-Systemen.
Die vergleichsweise hohe Latenz und geringe Bandbreite der Verbindung zwischen den Knoten sorgt dafür, dass solche Systeme für die in den Top500 betrachteten Aufgaben nicht geeignet sind.

:::{figure} Bilder/interconnects.pdf
:figclass: margin
:label: fig:Network

Anteil der Netzwerk-Technologien in der Top500 Liste Quelle: www.top500.org
:::

Bei HPC-Systemen spielt das Netzwerk, also die Verbindung zwischen einzelnen Knoten, für die Performance eine große Rolle und macht oft auch einen großen Teil der Kosten aus.
Neben der richtigen Technologie ist daher auch die *Topologie*, also in welcher Weise die einzelnen Rechner miteinander verbunden sind, oft entscheidend für die gesamte Performance.
Darauf werden wir noch genauer eingehen.

Das Jupiter System nutzt ein gemeinsames Hochgeschwindigkeitsnetzwerk auf Basis von NVIDIA Mellanox Quantum InfiniBand NDR, das in einer Dragonfly+-Topologie organisiert ist. Diese Architektur ermöglicht besonders kurze Kommunikationswege und eine sehr hohe Gesamtkapazität.

Insgesamt sind 27 Dragonfly-Gruppen vorgesehen. Davon werden 25 Gruppen für den Booster genutzt, während eine Gruppe dem Jupiter-Cluster und eine weitere den administrativen Subsystemen zugeordnet ist. Durch die Dragonfly+-Struktur kann das Netzwerk adaptive Routingverfahren einsetzen, die die Last dynamisch über mehrere Pfade verteilen und so Kommunikationsengpässe vermeiden.

Ein Booster-Dragonfly-Gruppe umfasst 240 Rechenknoten, die sich auf fünf physische Racks verteilen. Innerhalb einer Gruppe sind 15 Switches der Ebene 1 (L1) und 16 Switches der Ebene 2 (L2) installiert, wobei das dritte Rack jeweils über einen zusätzlichen L2-Switch verfügt. Die Knoten sind über InfiniBand-Split-Kabel mit den L1-Switches verbunden; dabei stehen 200 Gbit/s pro Knoten zur Verfügung. Die Verbindungen zwischen den Switches sind nochmals leistungsfähiger ausgelegt und ermöglichen eine Bandbreite von 400 Gbit/s pro Link.

Durch diese Architektur können die Booster-Knoten mit sehr geringer Latenz und hoher Bandbreite miteinander kommunizieren

> **Energieeffizienz**

Diese kurze Darstellung von Jupiter soll zeigen, dass ein moderner Hochleistungs-Cluster oft viel mehr ist, als eine Verbindung von verkabelten PCs.
In die Planung und die Realisierung solcher Cluster wird viel Zeit (und natürlich auch Geld) investiert.
Dabei muss heutzutage nicht nur auf eine möglichst hohe Performance geachtet werden, sondern auch auf eine gute Energieeffizienz.
Daher gibt es seit einigen Jahren nicht nur die Top500 Liste, sondern auch die Green500 Liste[^9], welche die Leistung pro Watt anhand der TOP500-Messung verwendet.

Derzeit belegt das JEDI-System aus Jülich, welches ein Test-System für Jupiter ist, mit 72,73 GFlops/Watt Platz 1. Der Jupiter-Booster selbst ist auf Platz 21, während El Capitan den  Platz 26. belegt.

### Aufgaben von HPC-Systemen
Möglicherweise fragen Sie sich, welche Aufgaben eigentlich auf einem solchen System ausgeführt werden.
Es sei zunächst angemerkt, dass nur sehr wenige Programme einen gesamten Cluster nutzen.
Viele Programme verwenden lediglich einige hundert Knoten, und selbst Jobs, die nur eine geringe Anzahl von Knoten erfordern, werden auf solchen Systemen durchgeführt.

Die traditionellen Anwendungsfelder umfassen Simulationen aus den Natur- und Ingenieurwissenschaften.
Dies reicht von der Simulation von Strömungsgeschwindigkeiten für den Entwurf von Formel-1-Komponenten über umfangreiche Wettersimulationen für Klimamodelle und Wettervorhersagen bis hin zur Simulation von Quantenbewegungen.
Es gibt zahlreiche Bereiche, in denen diese Systeme eingesetzt werden, und durch die ständig wachsende Leistungsfähigkeit der Rechner können immer präzisere und verbesserte Modelle entwickelt werden.
In den letzten Jahren sind durch Machine Learning und den Einsatz von künstlichen neuronalen Netzen auch neue Anwendungen hinzugekommen, die insbesondere von Grafikkarten profitieren.

> **Programmiersprachen**

Als Informatiker oder Informatikerin könnten Sie sich auch fragen, welche Entwicklungsumgebung auf diesen Systemen verwendet wird.
Heutzutage sind fast alle Cluster Unix/Linux-Systeme.
Die Programme, die diese Systeme nutzen, sind oft noch in FORTRAN verfasst, während neue Codes in der Regel in C oder C++ entwickelt werden.

Der Grund dafür liegt darin, die Hardware möglichst effizient zu nutzen, und viele Werkzeuge und Bibliotheken bieten Schnittstellen für diese Sprachen.
Daher basieren die in diesem Kurs behandelten Programmiermodelle in erster Linie auf C (und C++). Sollten Sie hier noch keine Erfahrung haben, finden Sie am Ende des Skripts eine kurze Einführung in C.

In den letzten Jahren hat Python, insbesondere im Bereich des maschinellen Lernens, an Bedeutung gewonnen.
Dennoch weist Python, insbesondere im Hinblick auf hoch skalierbare Programme, noch einige Schwächen auf.
Zudem wird Python konkurrenzfähig, indem es vor-kompilierte Methoden verwendet, die wiederum in C oder C++ geschrieben sind.

Eine vielversprechende Kandidatin für eine neue Programmiersprache ist Julia, die beeindruckende Ergebnisse in Bezug auf Parallelität auf einzelnen Knoten (mit und ohne GPUs) erzielt.
Wenn jedoch ein Programm über mehrere Knoten *effizient* skaliert werden soll, gibt es derzeit nur wenige weit verbreitete Programmiermethoden und Modelle, die an Message-Passing (MPI) vorbeikommen.
Über MPI werden wir in einem späteren Kapitel sprechen.
Derzeit ist MPI nur für C und FORTRAN im Standard definiert.
Aus diesem Grund werden wir in dem Teil des Kurses, der sich auf paralleles Programmieren konzentriert, auch C verwenden.

## Performance: Grenzen und Messungen
Um zu verstehen, ob Parallelisierung etwas bringt und ob das entwickelte Programm eine *gute* Performance hat, ist es zunächst einmal wichtig zu verstehen, wodurch die Performance eigentlich beschränkt wird.

Viele Informatiker und Informatikerinnen betrachten Gleitkommaoperationen pro Sekunde (FLOPS) immer noch als die wichtigste Leistungsgrenze.
Wie wir gesehen haben, wird dies auch bei den Top500 Rechnern als Grundlage für das Ranking genommen.
Die FLOPS-Zahl als Leistungsgrenze zu sehen mag zwar vor Jahren zutreffend gewesen sein, doch in Wirklichkeit sind FLOPS in modernen Architekturen nur noch selten die Leistungsgrenze.
Daher gibt es häufig auch einen großen Unterschied zwischen der *theoretischen* und der *erreichten* Performance.
Die Grenzen der Performance werden heute häufig durch die *Latenz* oder die *Bandbreite* des Speichers bestimmt.

Die Latenz ist die Zeit, die benötigt wird, um das erste Byte oder Wort der Daten zu übertragen.

Die Bandbreite ist die Rate, mit der Daten durch einen bestimmten Pfad im System bewegt werden können.
Damit die Bandbreite die Grenze darstellt, sollte der Code einen sogenannter *Streaming-Ansatz* verwenden.
Das bedeutet, dass im Programm vor allem auf aufeinanderfolgende Speicherbereiche zugegriffen wird.
Wenn ein Streaming-Ansatz nicht möglich ist, ist die Latenz häufig die geeignetere Grenze.

Den Unterschied zwischen Bandbreite und Latenz kann man sehr schön durch folgendes Beispiel veranschaulichen:

Stellen Sie sich vor, Sie möchten 100 Terabyte Daten, welche Sie auf 10 Festplatten gespeichert haben, von Hagen nach Jülich transportieren.
Sie haben das Glück und verfügen über eine 100 Mbit Leitung auf beiden Seiten, sowohl zum Upload als auch zum Download.
Um die gesamten Daten zu übertragen, werden Sie ungefähr *2222 Stunden* brauchen [^10].
Da Ihnen das zu lange dauert, nehmen Sie die Festplatten, packen diese in ein Auto und fahren von Hagen nach Jülich.
Dort packen Sie die Festplatten aus und schließen diese an das Zielsystem an.
Der gesamte Prozess wird, inklusive Fahrzeit, maximal 5 Stunden dauern.
Sie erreichen so eine Bandbreite von etwa 44 Gbit/s.
Bei dieser Menge an Daten ist also die große Bandbreite unseres Autos von Vorteil (Wie viele Festplatten kann man wohl gleichzeitig transportieren?
).

Möchten Sie aber nur ein Bild mit etwa 400 KByte verschicken, werden die Daten über das Internet wahrscheinlich in weniger als einer Sekunde übertragen sein.
Der Weg mit dem Auto wird, weil nur eine Festplatte mitgenommen wird, vielleicht etwas schneller sein, aber wahrscheinlich dennoch mindestens 2h betragen.
Hier ist also die Latenz entscheidend.
Diese ist für unser Auto, aufgrund des Ein- und Auspacken der Daten und der Fahrzeit, sehr groß.
Kommen wir aber zurück zu unserem Computer und etwas alltäglichen Aufgaben.
[^11].

Folgende Hardware-Leistungsgrenzen spiele häufig eine Rolle, wenn es um die Performance eines Systems geht:
- FLOPS (Gleitkommaoperationen pro Sekunde)
- Ops (Operationen), die alle Arten von Computeranweisungen umfassen
- Speicherbandbreite
- Speicherlatenz
- Befehlswarteschlange (Befehls-Cache)
- Netzwerke
- Festplatte

All diese Beschränkungen können in zwei Hauptkategorien eingeteilt werden: Geschwindigkeit und Datenfluss (engl.
"speed and feed").
Unter Geschwindigkeit versteht man, wie rasch Operationen durchgeführt werden können.
Dies betrifft alle Arten von Computeroperationen.
Doch um die Operationen auszuführen, müssen Daten dorthin transportiert werden, wo sie verarbeitet werden sollen.

Hier kommt der Datenfluss ins Spiel.
Er beinhaltet die Speicherbandbreite durch die Cache-Hierarchie sowie die Bandbreite von Netzwerk und Festplatten.
Bei Anwendungen ohne Streaming-Verhalten sind die Latenzzeiten von Speicher, Netzwerk und Festplattenzugriffen wichtiger.
Die Latenz kann um Größenordnungen höher sein als die Bandbreite, wie unser oben genanntes Auto-Beispiel verdeutlicht hat.

Um die Performance Ihres Systems und der von Ihnen entwickelten Software zu beurteilen, sollten Sie mit der Charakterisierung der Hardware beginnen.
Sie könnten ein konzeptionelles Modell für die Hardware erstellen, um die Leistung besser zu verstehen.
Die Leistung kann durch verschiedene Metriken charakterisiert werden:

- Die Rate, mit der Gleitkommaoperationen ausgeführt werden können (FLOPS)
- Die Geschwindigkeit, mit der Daten zwischen verschiedenen Speicherebenen bewegt werden können (GB/s)
- Die Rate, mit der Ihre Anwendung Energie verbraucht (Watt)

### Theoretische Performance von Systemen
Hilfreiche Befehle zur Untersuchung von Hardware-Details sind `lscpu` auf Linux-Systemen, `wmic` auf Windows und `sysctl` oder `system_profiler` auf Mac.
Der Linux-Befehl `lscpu` gibt einen  Bericht mit den Informationen aus der Datei `/proc/cpuinfo` aus.

Sie können so die vollständigen Informationen für jeden logischen Kern sehen, indem Sie `/proc/cpuinfo` direkt aufrufen. Die Informationen aus dem Befehl `lscpu` und der Datei `/proc/cpuinfo` helfen bei der Bestimmung der Anzahl der Prozessoren, des Prozessormodells, der Cache-Größen und der Taktfrequenz des Systems.

Die Flags enthalten zudem wichtige Informationen über den Vektorbefehlssatz des Chips.
In Quelltext {ref}`lst:HopperCPU` sehen wir die Ausgabe für das Hopper-System, welches Sie in den Übungsaufgaben verwenden können.

Wir wollen nun einmal mithilfe der Informationen, die wir von Hopper haben, berechnen, was die theoretische Peak-Flop-Zahl von Hopper ist.
Es handelt sich um ein System mit zwei $16$-Kern-Prozessoren, die mit einer Frequenz von 3,9 GHz und Hyperthreading laufen.

Die theoretische maximale Anzahl der Flops ($F_T$) kann wie folgt berechnet werden:

$$
\begin{split}
    F_T & = C_v \cdot f_c \cdot I_c \\ & = \text{Virtuelle Kerne} \cdot \text{Taktrate} \cdot \text{Instruktionen pro Zyklus}
  \end{split}
$$

Bei der Anzahl der Kerne werden die Auswirkungen von Hyperthreading berücksichtigt, die die physischen Kerne ($C_h$) als eine größere Anzahl virtueller oder logischer Kerne ($C_v$) erscheinen lassen.
Hier haben wir zwei Threads pro Core, also 32 physische Kerne und 64 virtuelle Kerne.

Die Anzahl der Flops pro Zyklus oder allgemeiner die Anzahl der Instruktionen pro Zyklus ($I_c$) gibt schließlich die Anzahl der gleichzeitigen Operationen an, die von der Vektoreinheit ausgeführt werden können.
Um die Anzahl der durchführbaren Operationen zu bestimmen, nimmt man die Vektorbreite ($V_W$) und teilt sie durch die Wortgröße in Bits ($W_{bits}$).
Wir beachten den fusionierten Multiplikations- und Additionsbefehl (FMA) als weiteren Faktor von zwei Operationen pro Zyklus.
Wir bezeichnen dies als fusionierte Operationen ($F_{ops}$) in der Gleichung.


```{code-block} c
:label: lst:HopperCPU
:caption: CPU-Infos von Hopper
Architecture:                    x86_64
CPU op-mode(s):                  32-bit, 64-bit
Address sizes:                   46 bits physical, 48 bits virtual
Byte Order:                      Little Endian
CPU(s):                          64
On-line CPU(s) list:             0-63
Vendor ID:                       GenuineIntel
Model name:                      Intel(R) Xeon(R) Gold 6242 CPU @ 2.80GHz
CPU family:                      6
Model:                           85
Thread(s) per core:              2
Core(s) per socket:              16
Socket(s):                       2
Stepping:                        7
CPU max MHz:                     3900.0000
CPU min MHz:                     1200.0000
BogoMIPS:                        5600.00
Flags:                           fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush dts acpi mmx fxsr sse sse2 ss ht tm pbe syscall nx pdpe1gb rdtscp lm constant_tsc art arch_perfmon pebs bts rep_good nopl xtopology nonstop_tsc cpuid aperfmperf pni pclmulqdq dtes64 monitor ds_cpl vmx smx est tm2 ssse3 sdbg fma cx16 xtpr pdcm pcid dca sse4_1 sse4_2 x2apic movbe popcnt tsc_deadline_timer aes xsave avx f16c rdrand lahf_lm abm 3dnowprefetch cpuid_fault epb cat_l3 cdp_l3 invpcid_single intel_ppin ssbd mba ibrs ibpb stibp ibrs_enhanced tpr_shadow vnmi flexpriority ept vpid ept_ad fsgsbase tsc_adjust bmi1 avx2 smep bmi2 erms invpcid cqm mpx rdt_a avx512f avx512dq rdseed adx smap clflushopt clwb intel_pt avx512cd avx512bw avx512vl xsaveopt xsavec xgetbv1 xsaves cqm_llc cqm_occup_llc cqm_mbm_total cqm_mbm_local dtherm ida arat pln pts pku ospke avx512_vnni md_clear flush_l1d arch_capabilities
Virtualization:                  VT-x
L1d cache:                       1 MiB (32 instances)
L1i cache:                       1 MiB (32 instances)
L2 cache:                        32 MiB (32 instances)
L3 cache:                        44 MiB (2 instances)
NUMA node(s):                    2
NUMA node0 CPU(s):               0-15,32-47
NUMA node1 CPU(s):               16-31,48-63
...
```

Unser System Hopper hat einer Vektorbreite von 512 Bit (das erkennt man daran, dass AVX512 unterstützt wird).
Für dieses spezielle System erhalten wir also:

$$
I_c = \frac{V_W}{W_{bits}} \cdot F_{ops} = \frac{512}{64}\cdot 2\,\mathrm{FMA} = 16\,\mathrm{\frac{Flops}{Cycle}}
$$

$$
C_v = C_h \cdot HT = 16 Cores \cdot 2 CPUs \cdot 2 Hyperthreads = 64
$$

$$
F_T= 64 \cdot 16\,\mathrm{\frac{Flops}{Cycle}} \cdot 3{,}9\,\mathrm{GHz} = 3993{,}6\,\mathrm{\frac{GFlops}{s}}
$$

Die Hauptplatine ist die wichtigste Systemplatine des Computers und der Sockel ist der Ort, an dem der Prozessor eingesetzt wird.
Die meisten Hauptplatinen haben einen Sockel, in dem nur ein Prozessor eingesetzt werden kann.
Hauptplatinen mit zwei Sockeln sind in Hochleistungscomputersystemen häufiger anzutreffen, auch Hopper ist ein solches System.
Auf einer Dual-Sockel-Hauptplatine können zwei Prozessoren installiert werden, wodurch wir mehr Rechenkerne und eine größere Speicherbandbreite erhalten.
Diese Systeme sind jedoch auch klassische NUMA-Systeme, da die Zugriffszeiten auf den Speicher über Sockelgrenzen oft messbar langsamer sind.

Bei den meisten großen Berechnungsproblemen können wir davon ausgehen, dass große Arrays vorhanden sind, die über die Cachehierarchie aus dem Hauptspeicher geladen werden müssen.
Diese Hierarchie ist im Laufe der Jahre durch die Hinzufügung weiterer Cache-Ebenen tiefer geworden, um den Anstieg der Verarbeitungsgeschwindigkeit im Vergleich zu den Zugriffszeiten auf den Hauptspeicher zu kompensieren.
Wir können die theoretische Speicherbandbreite des Hauptspeichers anhand der Spezifikationen der Speicherchips berechnen.
Die allgemeine Formel lautet:

$$
\begin{split}
    B_T & = MTR \cdot M_c \cdot T_w \cdot N_s \\ & = \text{Übertragungsrate} \cdot \text{Kanäle} \cdot \text{Transferbreite} \cdot \text{Sockel}
  \end{split}
$$

Die Daten- oder Speicherübertragungsrate (MTR) wird gewöhnlich in Millionen von Übertragungen pro Sekunde (MT/s) angegeben.
Der DDR-Speicher (Double Data Rate) führt Übertragungen am Anfang und am Ende des Zyklus für zwei Transaktionen pro Zyklus durch.
Das bedeutet, dass die Speicherbus-Taktrate die Hälfte der Übertragungsrate in MHz beträgt.
Die Speichertransferbreite ($T_w$) beträgt in der Regel 64 Bits, und da 8 Bits pro Byte vorhanden sind, werden 8 Bytes übertragen.

Bei den meisten Desktop- und Laptop-Architekturen gibt es zwei Speicherkanäle ($M_c$).
Wenn Sie Speicher in beide Speicherkanäle einbauen, erhalten Sie eine bessere Bandbreite, aber das bedeutet, dass Sie nicht einfach ein weiteres DRAM-Modul kaufen und einbauen können.
Sie müssen alle Module durch größere Module ersetzen.

Hoppers DDR4 Speicher hat eine MTR von 2933 MT/s.
Die beiden Sockel haben derzeit jeweils vier Speicherbänke.
Das bedeutet, dass sich die theoretische Speicherbandbreite auf Hopper wie folgt berechnen lässt:

$$
B_T = 2933\,\mathrm{MT/s} \cdot 4\,\text{Kanäle} \cdot 8\,\text{Bytes} \cdot 2\,\text{Sockel} = 187{,}7\,\mathrm{GiB/s}
$$

Die erreichbare Speicherbandbreite ist aufgrund der Auswirkungen der übrigen Speicherhierarchie häufig deutlich geringer als die theoretische Bandbreite.
Es gibt komplexe theoretische Modelle zur Abschätzung der Auswirkungen der Speicherhierarchie, aber das geht über das hinaus, was wir in unserem vereinfachten Prozessormodell berücksichtigen wollen.
Hierfür werden wir im nächsten Abschnitt empirischen Messungen der Bandbreite an der CPU betrachten.
### (Empirische) Modelle zur Bestimmung der Speicherbandbreite und maximalen Leistung von Programmen

Wir werden im Folgenden zwei verbreitete Methoden vorstellen, mit denen in der Praxis und in der wissenschaftlichen Forschung empirisch die Speicherbandbreite gemessen wird und die maximal mögliche Performance von Programmen bestimmt werden kann.
In den zusätzlichen Materialien zu diesem Kurs können Sie die Möglichkeit nutzen, Experimente selbst auszuführen, um ein besseres Verständnis zu erlangen.

Die empirische Bandbreite gibt an, mit welcher maximalen Geschwindigkeit Daten vom Hauptspeicher in den Prozessor geladen werden können.
Wenn ein einzelnes Byte aus dem Speicher abgerufen wird, dauert es einen Zyklus, um es aus einem CPU-Register zu lesen.
Ist es nicht im CPU-Register vorhanden, wird es aus dem L1-Cache geholt.
Befindet es sich auch nicht dort, lädt der L1-Cache es aus dem L2-Cache.
Dies setzt sich so fort bis zum Hauptspeicher.
Das Abrufen eines einzelnen Bytes direkt aus dem Hauptspeicher kann etwa 400 Taktzyklen beanspruchen.

Diese Zeit, die benötigt wird, um das erste Datenbyte von jeder Speicherstufe zu lesen, wird als *Speicherlatenz* bezeichnet.
Befindet sich der Wert in einem höheren Cache-Level, kann er schneller abgerufen werden, bis er aus dieser Cache-Ebene verdrängt wird.

Statt jedes einzelne Byte getrennt zu laden, was sehr ineffizient wäre, werden beim Laden eines Bytes automatisch mehrere benachbarte Daten (eine sogenannte Cache-Zeile) in den Cache geladen.
Dadurch sind aufeinanderfolgende Daten bereits in den Cache-Ebenen verfügbar, was den Zugriff beschleunigt.

Cache-Zeilen, Cache-Größen und die Anzahl der Cache-Ebenen sind so gestaltet, dass sie möglichst viel von der theoretischen Bandbreite des Hauptspeichers ausnutzen.
Beim schnellen Laden zusammenhängender Daten, um die Caches optimal zu nutzen, wird die höchstmögliche Datenübertragungsrate der CPU erreicht.

Zur Messung der Bandbreite wenden wir zwei Methoden an: den STREAM-Benchmark[^12] und das Empirical Roofline Toolkit (ERT)[^13].
Der STREAM-Benchmark, ursprünglich von John McCalpin um 1995 entwickelt, diente dazu, die Wichtigkeit der Speicherbandbreite gegenüber maximalen FLOPs zu betonen.

Der Stream-Benchmark misst die Zeit, die für das Lesen eines großen Datenarrays benötigt wird.
Dabei gibt es vier Varianten, abhängig von den Operationen, die die CPU beim Datenlesen ausführt: Kopie, Skalierung, Addition und Triade.

**Die vier Stream-Benchmarks**

|  |  | Bytes/iter | FLOPS/iter |
| --- | --- | --- | --- |
| Copy | $a(i)=b(i)$ | 16 | 0 |
| Scale | $a(i) = q \cdot b(i)$ | 16 | 1 |
| Sum | $a(i)=b(i)+c(i)$ | 24 | 1 |
| Triad | $a(i) = b(i)+q \cdot c(i)$ | 24 | 2 |

*Die vier Stream-Benchmarks*

Während bei der Kopie keine Gleitkommaoperationen durchgeführt werden, erfolgt bei der Skalierung und Addition je eine arithmetische Operation, und bei der Triade sind es zwei.
Jede Variante liefert unterschiedliche Einsichten darüber, wie schnell Daten aus dem Hauptspeicher unter verschiedenen Bedingungen geladen werden können.
In diesen Tests ist die FLOP-Rate durch die Geschwindigkeit begrenzt, mit der Daten aus dem Speicher geladen werden.

Die Ergebnisse für den STREAM-Benchmark auf Hopper gemessen sind in Tabelle {ref}`tab:STREAM` dargestellt.

(tab:STREAM)=
**STREAM-Ergebnisse auf Hopper**

| Function | Best Rate MB/s | Avg time | Min time | Max time |
| --- | --- | --- | --- | --- |
| Copy: | 109155.6 | 0.015078 | 0.014658 | 0.016362 |
| Scale: | 92207.8 | 0.017623 | 0.017352 | 0.021669 |
| Add: | 102214.9 | 0.023593 | 0.023480 | 0.023885 |
| Triad: | 102836.2 | 0.023632 | 0.023338 | 0.024694 |


Im Vergleich dazu bestimmt das Roofline-Modell sowohl die Grenze der Speicherbandbreite als auch die Spitzenfloprate und erzeugt dann ein einziges Diagramm mit Regionen, die verschieden Leistungsgrenzen anzeigen.

Das Roofline-Modell ist ein innovatives Leistungsmodell, konzipiert, um die Performance von Rechenkernen oder Anwendungen einzuschätzen, die auf Multi-Core-, Many-Core- oder Beschleuniger-Architekturen laufen.
Es kombiniert Aspekte wie Lokalität, Bandbreite und diverse Parallelisierungsmethoden zu einer übergreifenden Leistungskennzahl.
Dies ermöglicht eine umfassende Bewertung der Applikationseffizienz.
Vereinfacht ausgedrückt hilft das Roofline-Modell zu bestimmen, ob eine Anwendung primär durch ihre Speicherbandbreite oder durch die Geschwindigkeit des Prozessors limitiert ist.

Dazu müssen wir uns zunächst ein paar verwandte Maßzahlen ansehen: Die *Arbeit* $W$ bezeichnet die Anzahl der von einem gegebenen Kernel oder einer Anwendung ausgeführten Operationen.
Diese Metrik kann sich auf jede Art von Operation beziehen, von der Anzahl der aktualisierten Array-Punkte über die Anzahl der Integer-Operationen bis hin zur Anzahl der Gleitkommaoperationen (FLOPs).
Die Wahl der einen oder anderen Metrik wird jedoch durch die Bequemlichkeit bestimmt.
In den meisten Fällen wird $W$ jedoch als FLOPs ausgedrückt.

Die Arbeit $W$ ist eine Eigenschaft des gegebenen Kernels oder der Anwendung und hängt daher nur teilweise von den Plattform ab.

Der *Speicherzugriff* $Q$ bezeichnet die Anzahl der Bytes, die vom Speicher während der Ausführung des Kernels oder der Anwendung übertragen werden.
Im Gegensatz zu $W$ hängt $Q$ stark von den Eigenschaften der gewählten Plattform ab, wie zum Beispiel der Struktur der Cache-Hierarchie.

Wir unterscheiden Lese- und Schreibvorgänge als $Q_r$ und $Q_w$:

$$
Q = Q_r + Q_w.
$$

Der Lese-Datenverkehr $Q_r(n)$ für Größen, bei denen die Daten in den Cache passen, entspricht der Anzahl der obligatorischen Cache-Misses, d.h.
dem Lesen der Eingabedaten.

Für größere Größen gibt es auch Lesevorgänge, die mit Daten verbunden sind, die aus dem Cache verdrängt wurden, aber diese Anzahl kann nicht analytisch bestimmt werden.

In der Regel gehen wir von einem kalten Datencache aus, wenn nicht anders angegeben.

Die *Rechenintensität* $I$, auch als operationelle Intensität bezeichnet, ist das Verhältnis der Arbeit $W$ zum Speicherzugriff $Q$:

$$
I = \frac{W}{Q}
$$

und gibt die Anzahl der Operationen pro Byte des Speicherzugriffs an.
Wenn die Arbeit $W$ als FLOPs ausgedrückt wird, ist die resultierende Rechenintensität $I$ das Verhältnis von Gleitkommaoperationen zur gesamten Datenbewegung (FLOPs/Byte).

Als Beispiel nehmen wir die daxpy-Routine, die

$$
y \leftarrow \alpha x+y
$$

implementiert, wobei $x$ und $y$ Vektoren von Doubles der Länge $n$ sind und $\alpha$ ein Skalar ist.
Die Arbeit beträgt $W(n)= 2n$, da pro Wert zwei Operationen, eine Multiplikation und eine Addition, durchgeführt werden.
Da in der Berechnung keine Wiederverwendung stattfindet, wird der Datenverkehr durch die zwangsläufigen Cache-Misses und das Zurückschreiben des Ergebnisses bestimmt.
Wir haben zwei Vektoren, in denen jeweils $n$ Double Werte stehen, die gelesen werden, während nur ein Vektor zurück geschrieben wird.
Ein Double ist 8 Byte groß.
Es gilt also $Q_r(n)\ge 16n$ und $Q_w(n) \ge 8n$.
Somit gilt $Q(n) \ge 24n$.

Diese Analyse liefert eine untere Grenze, da sie z.B.
den Speicherzugriff durch das Laden des Codes und das Cache-Kohärenzprotokoll im Falle von Threading ausschließt.

Damit können wir die Intensität dieser Operation wie folgt bestimmen:
$$
I = \frac{W}{Q} \le \frac{2n}{24n} = \frac{1}{12}
$$

Die daxpy-Routine hat also eine Intensität von höchstens $\frac{1}{12}$.

> **Das Roofline-Modell**

Das Roofline-Modell stellt visuell die Leistung $P$ und die Rechenintensität $I$ eines gegebenen Programms in Bezug auf die maximale Leistung und Speicherbandbreite der Plattform dar.
Wir nennen die Visualisierung ein Roofline-Diagramm; ein Beispiel ist in Abbildung {ref}`fig:roof1` gezeigt.
Auf der x-Achse steht die Rechenintensität, auf der y-Achse die Leistung.

:::{figure} Bilder/roofline1.png
:label: fig:roof1

Roofline-Modell für verschiedene Speicherbandbreiten und eine maximale Leistung von 500 GFLOPs/sec
:::

Beide sind im logarithmischen Maßstab.
Wir verwenden Zyklen anstelle von Sekunden, um von der CPU-Frequenz zu abstrahieren.
Wir zeigen hier das Modell für verschiedene mögliche Speicherbandbreiten.

Ein gegebenes numerisches Programm, das mit einer bestimmten Eingabe ausgeführt wird, hat eine spezifische Rechenintensität $I$ und eine spezifische Leistung $P$ und wird somit zu einem Punkt in der Darstellung.
$P$ unterliegt zwei Obergrenzen: der Spitzenleistung $\pi$ des Prozessors und der Grenze, die aus der Speicherbandbreite $\beta$ für Berechnungen mit geringer Intensität abgeleitet wird.

$$
P \le \min(\pi,I \beta)
$$

Der Schnittpunkt der beiden Grenzen liegt bei $I=\pi/\beta$

Wie wir sehen, sind wir bei einer Intensität von $\frac{1}{12}$, wie wir sie bei der daxpy-Operation haben, immer durch die Speicherbandbreite beschränkt.

:::{exercise} Selbsttestaufgabe 5
Die dgemv- Routine ist als
$$
  x \leftarrow \alpha A x + \beta y
  $$
definiert.
Dabei sind $x$ und $y$ Vektoren der Länge $n$ und A eine Matrix der Größe $n\times n$, $\alpha$ und $\beta$ sind ein Skalar.
Berechnen sie die Arbeit $W$, die Speicherzugriffe Q (wir gehen von Float-Werten aus) und die Intensität I .
Gehen Sie davon aus, dass alle Daten vollständig in den Cache passen und bei Wiederverwendung nicht erneut gelesen werden müssen.
Wie sieht die Intensität bei Double-Werten aus?
:::

Viele der benötigten Grenzen lassen sich jedoch nur experimentell erfassen.

> **Das Empirische Modell**

Aus diesem Grund wird das Empirical Roofline Modell verwendet, welches in einem ersten Schritt die benötigten Größen ermittelt.
Das "Empirical Roofline Toolkit" stammt aus der Entwicklung des Lawrence Berkeley National Laboratory.
Es dient dazu, Messwerte für das Roofline-Modell zu erfassen und zu visualisieren.

In Abbildung {ref}`fig:roof` wird das Roofline-Modell anhand empirisch ermittelter Daten für den Hopper-Server dargestellt.

:::{figure} Bilder/roofline-cropped.pdf
:label: fig:roof

Roofline-Modell gemessen auf Hopper
:::

Der Bereich oberhalb der Linie ist nicht erreichbar, da er Bandbreitenwerte impliziert, die über das hinausgehen, was das Rechnersystem leisten kann.
Das heißt, dass alle Applikationen unterhalb der Kurve liegen müssen.
Eine Performance von mehr als 763 GFLOPS ist somit nicht erreichbar.
Das Diagramm enthält auch andere Obergrenzen-Linien.
So ist die gemessene Speicherbandbreite hier ca.
120 GB/s.
Der L1 Cache erreicht knapp 4400 GB/s.
Applikationen, bei denen die Daten zum größten Teil im L1 Cache bleiben, können diese Performance erreichen.

### Profiling
Ein wichtiger Schritt, um die Performance eines Programms zu bestimmen, ist das Profiling.
Sie werden in den Übungen zum Kurs verschiedene Methoden kennen lernen (parallele) Programme zu analysieren und ein Profil zu erstellen.
Das Ziel hier ist es herauszufinden, wo ein Programm viel Zeit verbringt.

Profiling ist in der parallelen Entwicklung sehr wichtig.
Es ist sehr einfach, bei einem schlecht implementierten seriellen Programm einen guten Speedup zu erreichen, aber das ist nicht das Ziel.
Das Ziel sollte immer sein, die beste Performance eines Programms zu erreichen.

> **Zeitmessung**

Ein großes Thema, wenn man die Performance eines parallelen Programms misst, ist die Zeitmessung.
Dabei gibt es verschiedene Möglichkeiten.
Die erste Methode, ist die Laufzeit eines gesamten Programms zu messen.
Unter Linux kann man dafür z.B.
das Kommando `time` verwenden.
Dabei werden in der Regel drei Zeiten zurückgeben:
- real time: die gesamte Ausführungszeit, also die Zeit, die zwischen dem Laden und dem Beenden eines Programms vergeht
- die User-CPU Zeit – die CPU-Zeit, die durch den Prozess verbraucht wurden
- die System-CPU Zeit: Die CPU-Zeit, die das System im Auftrag des Programms (z.
  B.
  durch Systemcalls) beansprucht hat.

Um die genauen Zeiten zu bekommen, sollte die Messung mehrfach wiederholt werden.
Bei dieser Methode zur Messung werden jedoch auch viele Punkte mit einbezogen, die wir vielleicht nicht unbedingt in unserer Messung haben möchten:
- Laden des Programms
- Laden der Laufzeitbibliotheken
- Initialisieren von Daten
- Zuweisung von Speicherplatz
- Testen, ob die berechnete Lösung korrekt ist
- Ausgabe des Ergebnisses

Daher wird in der Praxis häufig die Laufzeit (und der Speedup), gerade bei parallelen Programmen, anders gemessen.
Verschiedene Programmierer und Programmiererinnen gehen hier unterschiedlich vor.
Einige beginnen mit der Messung der Ausführungszeit bevor die parallele Region betreten wird, und stoppen sie sofort, nachdem die parallele Region verlassen wurde.
Andere beginnen mit der Zeitmessung, wenn eine Funktion, die den Hauptalgorithmus enthält, aufgerufen wird und stoppen die Zeitmessung bei der Rückkehr aus dieser Funktion.
In beiden Fällen werden die Daten in der Regel initialisiert und der Speicher zugewiesen, bevor die Zeitmessung beginnt, und die Ausgabe- oder Fehlertests erfolgen, nachdem die Zeitmessung beendet wurde.

## Zusammenfassung

Dieses Kapitel hat die wichtigsten Grundbegriffe der parallelen Programmierung eingeführt.

**Nebenläufigkeit vs. Parallelität:** Nebenläufigkeit beschreibt die logische Struktur eines Programms mit mehreren gleichzeitig aktiven Abläufen; Parallelität beschreibt die physische gleichzeitige Ausführung auf mehreren Recheneinheiten. Rob Pikes Bonmot fasst es treffend zusammen: *Concurrency is about dealing with lots of things at once. Parallelism is about doing lots of things at once.*

**Warum parallele Hardware?** Das Ende des Dennard-Scaling (Anfang der 2000er Jahre) stoppte den kontinuierlichen Anstieg der Taktfrequenzen. Stattdessen stieg die Anzahl der Kerne pro Chip. Herb Sutter prägte dafür das Schlagwort *„The Free Lunch is Over"*: Programme werden ohne explizite Parallelisierung nicht mehr automatisch schneller.

**Bewertung paralleler Programme:** Der absolute Speedup $S(p) = t_s/t(p)$ misst die Beschleunigung gegenüber dem besten seriellen Algorithmus; die Effizienz $E(p) = S(p)/p$ gibt an, wie gut die verfügbaren Kerne genutzt werden. Das Prozessor-Zeit-Produkt $PTP(p) = t(p) \cdot p$ quantifiziert den gesamten Ressourcenverbrauch.

**Amdahls Gesetz** zeigt, dass der serielle Anteil $f$ eines Programms den maximal erreichbaren Speedup fundamental auf $1/f$ begrenzt – unabhängig davon, wie viele Kerne eingesetzt werden. **Gustafsons Gesetz** entkräftet diese pessimistische Schranke: Wenn das Problem zusammen mit der Prozessorzahl skaliert wird, wächst der Speedup linear mit $p$ – der serielle Anteil wird immer unbedeutender. Diese beiden Gesetze entsprechen den Konzepten *Strong Scaling* (feste Problemgröße, mehr Prozessoren) und *Weak Scaling* (Problemgröße skaliert mit Prozessorzahl).

## Lösungen der Selbsttestaufgaben

:::{dropdown} Lösung Selbsttestaufgabe 1
Es gilt $S(2)=t_s/t(2)=100/110=0,91$, und mit gleichartiger Rechnung $S(4)=100/90=1,11$ und $S(6)=1,43$.
Der Break-Even-Point liegt damit bei $p=4$.
:::

:::{dropdown} Lösung Selbsttestaufgabe 2
Es gilt $E(2) = S(2)/2=0,455$, und mit gleichartiger Rechnung $E(4)=1,11/4=0,278$ und $E(6)=1,43/6=0,239$.
Die parallele Effizienz fällt also mit steigendem $p$.
:::

:::{dropdown} Lösung Selbsttestaufgabe 3
Da nach Amdahl der Speedup durch den Kehrwert des seriellen Anteils $f=0{,}02=2\,\%$ beschränkt wird, ist $50=1/f=1/0,02$ die gesuchte obere Schranke.
:::

:::{dropdown} Lösung Selbsttestaufgabe 4
Die Summation benötigt Zeit $O(\log_2 p)$ mit $p$ Cores, sodass das PTP $O(p\log_2 p)$ beträgt, was nicht optimal ist, denn die serielle Zeit zur Summation von $p$ Zahlen beträgt $O(p)$.
Die Work hingegen beträgt $O(p)$ und ist damit optimal, denn im ersten Schritt arbeiten $p/2$ Cores, im nächsten Schritt nur noch $p/4$, usw., sodass Work$=\sum_{i=1}^{\log_2 p -1} O(2^i) = O(p)$.
:::

:::{dropdown} Lösung Selbsttestaufgabe 5
Wir haben
$$
  x \leftarrow \alpha A x + \beta y
  $$
Die Matrix-Vektor-Multiplikation benötigt $n^2$ Multiplikationen und $(n)(n-1) = n^2 -n $ Additionen.
Dazu kommen $n$ Multiplikationen mit $\alpha$.
Die Skalar-Vektor-Multiplikation benötigt $n$ Multiplikationen.
Um die beiden Vektoren zusammen zu Rechnen, werden weitere $n$ Operationen benötigt.

Es gilt also:
$$
  W(n) \ge n^2+n^2 -n + n +n +n = 2n^2+2n
  $$


Die Matrix $A$ benötigt (wenn sie vollständig in den Cache passt) $n^2$ Lesezugriffe, der Vektor x benötigt $n$.
Das gleiche gilt für den Vektor $y$.
Wir haben also für 4 Byte pro Float:
$$
  Q_r \ge (n^2 +2n)* 4 = 4n^2+8n.
  $$

Wir schreiben den Vektor $y$ zurück, haben also

$$
  Q_w \ge n*4
  $$

Insgesamt haben wir also: $Q = 4n^2+12n$.
Für die Intensität bedeutet dass:
$$
  I \le \frac{2n^2+2n}{4n^2+12n} =\frac{n+1}{2n+6} \approx \frac{1}{2}
  $$
Für Double-Werte verdoppelt sich Q, daher gilt:
$$
  I \le \frac{n+1}{4n+12} \approx \frac{1}{4}
  $$
:::

[^1]: Diese 10 Prozesse sind eine grobe Abschätzung und ist keine in Stein gemeißelte Größe. Aber häufig verhindert allein der Speicherbedarf, das mehr als zwei Prozesse gleichzeitig "laufen"
[^2]: Wenn Sie als einzige Kundin oder Kunde vor zwei offenen Kassen stehen, können Sie ja mal versuchen, Ihre Waren je zur Hälfte auf die beiden Kassenbänder zu legen, um den Kassiervorgang zu beschleunigen.
[^3]: Natürlich ist es möglich das gleiche Programm gleichzeitig in mehreren Instanzen laufen zu lassen, um z.B.
Parameterstudien durchzuführen.
Leider sind die wenigsten Probleme so trivial zu parallelisieren.
[^4]: Dieser Core muss allerdings sicher sein, dass alle Cores ihr Teilergebnis in das Array der Länge $p$ geschrieben haben.
Die Ausführung einer solchen Barrier kostet ebenfalls Zeit, asymptotisch $O(\log p)$, was wir aber hier ignorieren.
[^5]: <https://www.top500.org/lists/top500/>
[^6]: <https://hpc.llnl.gov/hardware/compute-platforms/el-capitan>
[^7]: <https://www.olcf.ornl.gov/frontier/>
[^8]: <https://apps.fz-juelich.de/jsc/hps/jupiter/configuration.html>
[^9]: <https://www.top500.org/lists/green500/>
[^10]: <https://rechneronline.de/uebertragung/>
[^11]: Die Verarbeitung von 100 Terabyte Daten kommt in der Praxis im HPC-Bereich tatsächlich vor - und in diesem Fall ist es auch nicht unüblich, Daten per Kurier zu verschicken
[^12]: <https://github.com/jeffhammond/STREAM>
[^13]: <https://bitbucket.org/berkeleylab/cs-roofline-toolkit>