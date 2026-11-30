# Parallele Numerische Programmierung
Nachdem wir in den vergangenen Kurseinheiten sowohl über paralleles Programmieren mit gemeinsamem Speicher (OpenMP/Threads) als auch über das Programmieren mit getrennten Speicherräumen (MPI/Prozesse) gelernt haben, wollen wir uns nun ein wenig mit parallelen Algorithmen beschäftigen.
Die größte Herausforderung bei parallelen Programmen ist es, die Aufgaben und Daten auf die parallelen Ressourcen zu verteilen.


:::{admonition} Lernziele
Nach dem Durcharbeiten dieses Kapitels sollten Sie in der Lage sein:
- embarrassingly parallele Probleme zu erkennen und geeignete Parallelisierungsstrategien zu wählen,
- einfache Monte-Carlo-Simulationen mit OpenMP und MPI zu parallelisieren,
- die Matrix-Matrix-Multiplikation sowohl mit OpenMP als auch mit dem Cannon-Algorithmus in MPI zu implementieren,
- kartesische MPI-Topologien (`MPI_Cart_create`, `MPI_Cart_shift`) zu verstehen und anzuwenden,
- die Gauß-Eliminierung parallel zu implementieren und dabei Datenabhängigkeiten zu berücksichtigen,
- Stencil-Berechnungen am Beispiel der 1-D Wärmeleitungsgleichung mit OpenMP und MPI zu parallelisieren,
- das Jacobi-Verfahren als iterativen Löser zu erklären, Konvergenzbedingungen zu nennen und es mit OpenMP und MPI zu parallelisieren,
- das CSR-Format für dünn besetzte Matrizen zu erklären und die SpMV damit parallel zu implementieren.
:::

## Embarrassingly parallel Für *embarrassingly* parallel Programme verwenden wir einmal das englische Wort, da es ein feststehender Begriff ist und es im Deutschen keine wirklich passende Entsprechung gibt.
In diesem Fall kann man *embarrassingly* wohl am besten mit äußerst oder unverschämt oder auch perfekt übersetzen.
Probleme, die so beschrieben werden, lassen sich mit nur wenig oder gar keinem Aufwand in eine Reihe von parallelen Aufgaben aufteilen.
Dies ist häufig der Fall, wenn keine oder nur geringe Abhängigkeiten oder kein Bedarf an Kommunikation zwischen den parallelen Aufgaben oder für Ergebnisse zwischen ihnen besteht.

Damit unterscheiden sie sich von Problemen und Algorithmen des verteilten Rechnens, bei denen eine Kommunikation zwischen den Aufgaben erforderlich ist, insbesondere die Kommunikation von Zwischenergebnissen.
Sie lassen sich leicht auf Serverfarmen durchführen, die nicht über die spezielle Infrastruktur eines echten Supercomputer-Clusters verfügen.
Sie eignen sich daher gut für große, auch internetbasierte verteilte Plattformen, z.B.
Cloud-Systemen und leiden nicht unter der Verlangsamung durch Parallelität.
Das Gegenteil von diesen perfekten parallelen Problemen sind inhärent serielle Probleme, die überhaupt nicht parallelisiert werden können.


Beispiele für einfach parallelisierbare Probleme sind:
- Paralleles Rendering, bei dem die Frames unabhängig voneinander bearbeitet werden
- Brute-Force-Methoden in der Kryptographie
- Verteilte relationale Datenbankabfragen mit verteilter Mengenverarbeitung.
- Hyperparameteroptimierung beim Maschine-Learning

In diesem Kurs und besonders in dieser Kurseinheit wollen wir uns im Schwerpunkt mit Problemen beschäftigen, die nicht in diese Kategorie fallen, da dies die wahren Herausforderungen des parallelen Programmierens sind.
Hier ist es das Ziel, die Kommunikation und Synchronisation möglichst effizient zu gestalten und Wettlaufsituationen sowie Deadlocks zu vermeiden.
Dennoch wollen wir, zum Einstieg, ein klassisches Beispiel für ein perfekt parallelisierbares Problem zeigen, da diese auch oft Teile von komplexeren parallelen Programmen sind und dazu einen guten Einstieg in das Thema bieten.

### Monte-Carlo-Simulation
Ein gutes Beispiel für ein sehr gut bis perfekt parallelisierbares Problem ist eine (einfache) Monte-Carlo-Simulation.
Monte-Carlo-Simulation (auch MC-Simulation oder Monte-Carlo-Studie) ist ein Verfahren aus der Stochastik bzw.
Wahrscheinlichkeitstheorie, bei dem wiederholt Zufallsstichproben einer Verteilung mithilfe von Zufallsexperimenten gezogen werden.

Ziel ist es, analytisch nicht (oder nur aufwendig) lösbare Probleme mithilfe der gezogenen Stichproben numerisch zu lösen.
Als Grundlage ist vor allem das Gesetz der großen Zahlen zu sehen.
Die Zufallsexperimente können entweder – etwa durch Würfeln – real durchgeführt werden oder durch den Computer, z.B.  mittels sogenannter Monte-Carlo-Algorithmen, berechnet werden.
Bei Monte-Carlo-Algorithmen werden zur Simulation von zufälligen Ereignissen Zufallszahlen oder auch Pseudozufallszahlen benutzt.
Diese Zufallsexperimente können in der Regel unabhängig voneinander durchgeführt werden.
Allerdings braucht man auch bei diesem Verfahren am Ende einen gemeinsamen Schritt, bei welchen die Teilergebnisse zusammengebracht werden.

Als Beispiel wollen wir zeigen, wie man mithilfe der Monte-Carlo Methode $\pi$ parallel berechnet.
Der Algorithmus wird im Folgenden erläutert.
Es ist wahrscheinlich nicht die effektivste Weise, $\pi$ zu berechnen, aber ein schönes und anschauliches Beispiel.

Wir wissen, dass die Fläche eines Kreises $A_{Kreis}=\pi r^2$ ist und die einer quadratischen Box um diesen Kreis $A_{Box}=(2*r)^2$.
Die Wahrscheinlichkeit, dass ein Punkt, welcher in der Box liegt, auch innerhalb Kreises liegt, entspricht dem Verhältnis des Flächeninhaltes des Kreises und dem Flächeninhalt der Box.
Es gilt also: $\frac{\pi r^2}{(2r)^2} = \frac{p(inKreis)}{p(in Quadrat)} => \frac{\pi}{4} = p (inKreis) $.

Nach dem starken Gesetz der großen Zahlen konvergiert die relative Häufigkeit der Punkte, die innerhalb der untersuchten Fläche liegen, gegen diese Wahrscheinlichkeit.

Das heißt, wir können mit dem Verhältnis der Anzahl der Punkte, die im Kreis liegen, und derer, die es nicht tun, $\pi$ berechnen.
Wenn man also für $N$ zufällige Punkte testet, ob diese im Kreis liegen, gilt:
$$
\pi \approx 4*\frac{n_{inKreis}}{N}
$$

Als Programm in C sieht es dann so aus, wie in Quelltext {ref}`lst:monteseq` dargestellt.


```{code-block} c
:label: lst:monteseq
:caption: Serielle Monte Carlo Methode für Pi
int in_kreis(double x, double y) {
  double d = x * x + y * y;
  return d <= 1 ? 1 : 0;
}
int monteCarlo(int N) {
  double x, y;
  int sum = 0;
  for (int i = 0; i < N; i++) {
    x = ZufallsZahl();
    y = ZufallsZahl();
    sum += in_kreis(x, y);
  }
  return sum;
}
// seriell
N = 10000;
sum = monteCarlo(N);
pi = 4 * sum / N;
std::cout << "Pi is " << pi << std::endl;
```

Diese Aufgabe kann man sehr einfach parallelisieren, indem jeder Prozess oder Thread für `n_local` zufällig gewählte Punkte bestimmt, ob diese innerhalb des Kreises liegen oder nicht[^1].
Am Ende können dann die Ergebnisse von allen Prozessen gesammelt werden und so die gemeinsame Lösung bestimmt werden.
In Quelltext {ref}`lst:monteMPI` ist eine mögliche Lösung für MPI dargestellt, in Quelltext {ref}`lst:monteopenMP` für OpenMP.


```{code-block} c
:label: lst:monteopenMP
:caption: Monte Carlo Methode für Pi mit OpenMP parallelisiert
#pragma omp parallel reduction(+ : sum)
{
  int num_threads = omp_get_num_threads();
  sum = monteCarlo(N / num_threads);
}
pi = 4 * sum / N;
```


```{code-block} c
:label: lst:monteMPI
:caption: Monte Carlo Methode für Pi mit MPI parallelisiert
MPI_Comm_size(MPI_COMM_WORLD, &numProcs);
MPI_Comm_rank(MPI_COMM_WORLD, &myRank);
sum = monteCarlo(N / numProcs);
MPI_Allreduce(&sum, &global_sum, 1, MPI_DOUBLE, MPI_SUM, MPI_COMM_WORLD);
pi = 4 * global_sum / N;
```


Ein anderes Beispiel für die Verwendung der Monte-Carlo Methode ist z.B. die Integration.
Da die Integration die Fläche unter einer Kurve bestimmt, kann mit einem ähnlichen Verfahren ein festes Integral bestimmt werden, in dem die Wahrscheinlichkeit bestimmt wird, dass ein Punkt unterhalb der Kurve liegt.

## Matrix-Matrix-Multiplikation
In den vergangenen Kurseinheiten sind wir schon sehr ausführlich auf die Matrix-Vektor-Multiplikation eingegangen.
In diesem Abschnitt werden wir nun die Matrix-Matrix-Multiplikation betrachten.
Eine Matrix-Matrix-Multiplikation ist wie folgt definiert:
$$
\left[ {
          \begin{array}{cccc} a_{11} & a_{12} & \cdots & a_{1n} \\ a_{21} & a_{22} & \cdots & a_{2n} \\ \vdots & \vdots & \ddots & \vdots \\ a_{m1} & a_{m2} & \cdots & a_{mn}
          \end{array}
        } \right] * \left[{
          \begin{array}{cccc} b_{11} & b_{12} & \cdots & b_{1p} \\ b_{21} & b_{22} & \cdots & b_{2p} \\ \vdots & \vdots & \ddots & \vdots \\ b_{n1} & b_{n2} & \cdots & b_{np}
          \end{array}
        }\right] =
$$


$$
\left[{
          \begin{array}{cccc} b_{11} & b_{12} & \cdots & b_{1p} \\ b_{21} & b_{22} & \cdots & b_{2p} \\ \vdots & \vdots & \ddots & \vdots \\ b_{m1} & b_{m2} & \cdots & b_{mp}
          \end{array}
        }\right] =
$$

$$
\left[{
          \begin{array}{cccc} \sum_{k=1}^n a_{1k}b_{k1} & \sum_{k=1}^n a_{1k}b_{k2} & \cdots & \sum_{k=1}^n a_{1k}b_{kp} \\ \sum_{k=1}^n a_{2k}b_{k1} & \sum_{k=1}^n a_{2k}b_{k2} & \cdots & \sum_{k=1}^n a_{2k}b_{kp} \\ \vdots & \vdots & \ddots & \vdots \\ \sum_{k=1}^n a_{mk}b_{k1} & \sum_{k=1}^n a_{mk}b_{k2} & \cdots & \sum_{k=1}^n a_{mk}b_{kp}
          \end{array}
        }\right]
$$

### OpenMP
Bevor wir uns mit der Parallelisierung der Matrix-Matrix-Multiplikation mit OpenMP beschäftigen, schauen wir uns erst einmal die serielle Version an, die in Quelltext {ref}`lst:matseq` dargestellt wird.


```{code-block} c
:label: lst:matseq
:caption: Matrix-Matrix Multiplikation seriell
for (int i = 0; i < M; i++) {
  for (int j = 0; j < P; j++) {
    tsum = 0;
    for (int k = 0; k < N; k++) {
      tsum += A[i * N + k] * B[k * P + j];
    }
    C[i * P + j] = tsum;
  }
}
```


Die Parallelisierung der Matrix-Matrix Multiplikation mit OpenMP ist eigentlich recht trivial.
Da es hier aber verschiedene Möglichkeiten gibt, wollen wir diese miteinander vergleichen und die Vor- und Nachteile diskutieren.

Wir haben drei `for`-Schleifen, die parallelisiert werden können. Die Frage ist nun, welche Methode hier am effizientesten ist. [^2]

Beginnen wir mit der innersten Schleife.
Wenn wir diese parallelisieren wollen, müssen wir darauf achten, dass die Summe für den aktuellen Wert $c_{i,j}$ durch eine Reduktion gemeinsam berechnet wird, da es sonst zu einer Wettlaufsituation kommt.
Der Code für diese Version ist in Quelltext {ref}`lst:matparallel1` dargestellt.

Möchte man eine der anderen Schleifen parallelisieren, so gibt es dieses Problem mit der gemeinsamen Summe nicht, da jeder Wert von $C$ nur von einem Thread berechnet wird.
Die Summe muss als privat deklariert werden, damit jeder Thread eine eigene, private Version hat.
Die Parallelisierung der ersten und zweiten Schleife sind in Quelltext  {ref}`lst:matparallel2` und  {ref}`lst:matparallel3` dargestellt.

Noch zwei Hinweise zu dieser Parallelisierung: Schleifenvariablen, wie zum Beispiel das `k`, die erst innerhalb der parallelen Region definiert werden, sind immer privat. Würden wir die Variable `k` jedoch bereits vor den Schleifen definieren, müsste sie, ähnlich wie in den Beispielen `tsum`, auch als privat deklarieren werden, da sonst die Threads sich gegenseitig ihre Werte für `k` überschreiben würden.
Der zweite Hinweis bezieht sich auf $C$.
Würde man $C$ als privat deklarieren, würde man damit nur den Zeiger - nicht jedoch die Daten, also die Matrix, auf welche der Zeiger zeigt, als privat deklarieren.
Aus diesem Grund haben wir die Hilfsvariable `tsum` eingeführt.


```{code-block} c
:label: lst:matparallel1
:caption: Matrix-Matrix-Multiplikation innerste Schleife parallel
for (int i = 0; i < M; i++) {
  for (int j = 0; j < P; j++) {
    tsum = 0;
#pragma omp parallel for default(none) shared(i, j, P, N, M, A, B, C)          \
    reduction(+ : tsum)
    for (int k = 0; k < N; k++) {
      tsum += A[i * N + k] * B[k * P + j];
    }
    C[i * P + j] = tsum;
  }
}
```


```{code-block} c
:label: lst:matparallel2
:caption: Matrix-Matrix-Multiplikation mittlere Schleife parallel
for (int i = 0; i < M; i++) {
#pragma omp parallel for default(none) shared(i, P, N, M, A, B, C) private(tsum)
  for (int j = 0; j < P; j++) {
    tsum = 0;
    for (int k = 0; k < N; k++) {
      tsum += A[i * N + k] * B[k * P + j];
    }
    C[i * P + j] = tsum;
  }
}
```


```{code-block} c
:label: lst:matparallel3
:caption: Matrix-Matrix-Multiplikation äußerste Schleife parallel
#pragma omp parallel for default(none) shared(P, N, M, A, B, C) private(tsum)
for (int i = 0; i < M; i++) {
  for (int j = 0; j < P; j++) {
    tsum = 0;
    for (int k = 0; k < N; k++) {
      tsum += A[i * N + k] * B[k * P + j];
    }
    C[i * P + j] = tsum;
  }
}
```


Aber welche der drei Versionen ist jetzt die effektivste, d.h.
die schnellste?
In Abbildung {ref}`fig:matrixspeedup` ist der (relative) Speedup im Vergleich zur seriellen Version, für die drei Versionen bei acht Threads, gemessen auf Hopper, für verschiedene Matrixgrößen dargestellt.


:::{figure} Bilder/Speedup_Matrix.png
:label: fig:matrixspeedup

Speedup für die Matrix-Matrix-Multiplikation für die verschiedenen vorgestellten Methoden
:::

Wie man sieht, ist die letzte Version, bei welcher die äußerste Schleife parallelisiert wird, für alle Fälle am schnellsten.
Die erste Methode, bei welcher die innerste Schleife parallelisiert wird, hat die langsamste Laufzeit.
Außer für die größte Matrixgröße ist diese Version sogar langsamer als die serielle Variante, was einen Speedup kleiner als eins bedeutet.

Der Grund dafür ist, dass in diesem Fall der Parallelisierungsoverhead deutlich größer ist, als der Performancegewinn durch die Parallelisierung.
Erst bei einer sehr großen Matrixgröße gleicht sich dieser Nachteil aus.

Die Version, welche die äußere Schleife parallelisiert, hat den geringsten Overhead.
Hier wird nur zu Beginn der Berechnung einmal der Threadpool erzeugt und am Ende synchronisiert.
Daher ist diese Version am effizientesten.
Wir sehen auch, dass wir für eine Größe von $512\times 512$ einen Speedup haben, der größer als 8 ist.
Dies hat mit einer effizienteren Nutzung der Caches zu tun.

### Matrix-Matrix-Multiplikation mit MPI: Cannon Algorithmus
Die Parallelisierung mit MPI ist etwas komplizierter, da wir in diesem Fall nicht davon ausgehen, dass die Matrizen bei allen Prozessen vollständig im Speicher liegen.
Wir gehen stattdessen davon aus, dass jeder Prozess nur einen Teil der beiden Matrizen lokal in seinem Speicher vorliegen hat.
Für einen effizienten Algorithmus sollten die Daten dann so verteilt und getauscht werden, dass der Kommunikationsoverhead möglichst gering ist und der Speicherbedarf auf jedem Prozessor ungefähr gleich ist.
Wir stellen dazu den Cannon Algorithmus vor.

Für diesen Algorithmus gelten ein paar Einschränkungen, was die Matrixgröße und die Anzahl der Prozesse angeht:

Seien $A,B \in \mathbb{R}^{n \times n}$

zwei quadratische Matrizen und $p$ die Anzahl Prozesse.
Für den Cannon Algorithmus muss gelten, dass $p$ eine Quadratzahl ist (d.h., dass es eine natürliche Zahl $s$ gibt, für die gilt $s^2 = p$) und $n$ ein Vielfaches von $\sqrt{p}$ ist.
Nur in diesem Fall ist der Cannon Algorithmus anwendbar.
Eine Erweiterung auf andere Matrizen hat sich als sehr kompliziert erwiesen.

**Einschub: Topologien in MPI**
Für den Cannon-Algorithmus, aber auch für andere MPI-Programme, die auf mehrdimensionalen Daten arbeiten, sind Topologien in MPI hilfreich.
Normalerweise sind die MPI Prozesse in einer eindimensionalen Topologie angeordnet, das heißt jeder Prozess hat einen eindimensionalen Rang von 0 bis N.
Mit Topologien kann man den Rang und die Verteilung der Prozesse den Dimensionen des Problems anpassen.

In Programmen, die diese Topologien benutzen, können die Prozesse durch ihre Koordinaten in dieser Topologie identifiziert werden.

Nehmen wir als Beispiel ein MPI Programm, in welchem die Prozesse in einer zweidimensionalen Topologie angeordnet werden sollen.
Wenn man eine zweidimensionale Topologie verwendet, kann der Prozess mit Koordinaten $(0,0)$ z.B.  eine Nachricht an seinen unteren Nachbarn, den Prozess mit Koordinaten $(0,1)$ schicken, aber auch an seinen rechten Nachbarn mit den Koordinaten $(1,0)$.
Somit ist es möglich, nicht nur Nachbarn oben und unten, sondern auch links und rechts einfach zu definieren.

:::{figure} Bilder/cannonAbb.jpg
:label: fig:car1

Abbildung der 1-D Topologie auf eine 2-D Topologie
:::

Zunächst muss dazu die eindimensionale Topologie auf die Koordinaten der zweidimensionalen Topologie abgebildet werden.
Aus mehreren existierenden Abbildungsmöglichkeiten benutzen wir hier die, in der diese Abbildung *reihenweise* erfolgt.
Wenn wir z.B. vier MPI Prozesse mit Koordinaten $0,1,2,3$  betrachten, können sie auf Prozesse mit den Koordinaten $(0,0)$,$(0,1)$,$(1,0)$,$(1,1)$  abgebildet werden, die in einem Torus verbunden sind.

```{code-block} c
:caption: MPI_Cart_create
:label: lst:comcart
int MPI_Cart_create(
  MPI_Comm comm_old,
  int ndims,
  const int dims[],
  const int periods[],
  int reorder,
  MPI_Comm * comm_cart
)
```

Einem Prozess werden also so zweidimensionalen Koordinaten zugewiesen.
Die neuen Koordinaten können mithilfe der MPI Funktion `MPI_Cart_Create` erzeugt werden, die Schnittstelle der Funktion ist in Quelltext {ref}`lst:comcart` dargestellt.

`MPI_Cart_Create` nimmt als Parameter einen bereits vorhandenen Kommunikator, `comm_old`.
Die Funktion erzeugt einen neuen Kommunikator, `comm_cart`.  Es ist eine kollektive Funktion, die von allen Prozessen aus `COMM_WORLD` aufgerufen werden muss.
Die Eigenschaften der neuen Topologie sind in den Argumenten `ndims`, `dims` und `periods` spezifiziert. Das Argument  `ndims` spezifiziert die Anzahl Dimensionen in der neuen Topologie.
Das Array `dims` bestimmt die Größe entlang jeder Dimension.

:::{figure} Bilder/9Procs.png
:figclass: margin
:label: fig:9procs

Kartesische Topologie mit 9 Prozessen und Umschlag: Jeder Prozess hat vier Nachbarn
:::

Ob die Topologie sogenannte *Wraparound Connections* hat, spezifiziert das Array `periods`.
So bedeutet `periods[i]=true` , dass die Topologie entlang der Dimension in einem Kreis verbunden ist. In unserem Beispiel mit vier Prozessen oben bedeutet das, dass der rechte Nachbar von Prozess (0,1) der Prozess (0,0) ist.  Das Argument `reorder` bestimmt, ob die Prozessoren im neuen Kommunikator `comm_cart` neue Ränge bekommen oder, ob die alten Ränge unverändert bleiben.

Kommen wir nun aber zurück zum Cannon-Algorithmus.
Nehmen wir an, wir hätten neun parallele Prozesse, die zwei Matrizen der Größe $a*n\times a*n$ miteinander multiplizieren sollen.
Zunächst verwenden wir `MPI_Comm_Cart`, um eine zweidimensionale Topologie zu erzeugen, die unsere Prozesse verteilen, wie in Abbildung {ref}`fig:9procs` dargestellt.
Wir erzeugen dazu unseren neuen Kommunikator.


```{code-block} c
:caption: Erzeugung des Kommunikator für den Cannon-Algorithmus
MPI_Comm comm_2d;
MPI_Comm_size(MPI_COMM_WORLD, &npes);
MPI_Comm_rank(MPI_COMM_WORLD, &myrank);
// Initialisiere alles
dims[0] = dims[1] = sqrt(npes);
periods[0] = periods[1] = 1;
MPI_Cart_create(MPI_COMM_WORLD, 2, dims, periods, 1, &comm_2d);
MPI_Comm_rank(comm_2d, &my2drank);
MPI_Cart_coords(comm_2d, my2drank, 2, mycoords);
```


:::{figure} Bilder/canon_init.png
:figclass: margin
:label: fig:cannonstart

Initiale Verteilung der Matrizen, mit Pfeilen für die initiale Verschiebung
:::

Die beiden Matrizen seien zu Beginn der Berechnung wie in Abbildung {ref}`fig:cannonstart` dargestellt auf die Prozesse verteilt.
Dabei hat jeder Prozess von jeder Matrix einen $a\times a$ großen Block.
Das kann entweder dadurch passieren, dass jeder Prozess nur einen Teil der Daten einliest, oder die Daten zuvor durch den Root-Prozess verteilt wurden.
Um aber zum Beispiel die Elemente für $C_{1,0}$ zu berechnen, werden die Blöcke $C_{1,0}=\sum A_{1,0}*B_{0,0}+A_{1,1}*B_{1,0}+A_{1,2}*B_{2,0}$ benötigt.


Nun können wir mit dem Cannon-Algorithmus beginnen, bei dem es darum geht, die Daten geschickt zwischen den Prozessen zu verschicken.
Dazu müssen wir zunächst betrachten, welche Daten ein Prozess hat, und welche er braucht.
Der Prozess $(1,0)$ hat z.B. die Daten $A_{1,0}$ und $B_{1,0}$.
Diese werden aber nicht miteinander multipliziert, sodass der Prozess nicht mit dem Rechnen beginnen kann.

Daher beginnt der Cannon-Algorithmus mit einem initialen Verschieben der Daten zwischen den Prozessen, bei denen die Matrizen so zwischen den Prozessen verschoben werden, dass die Berechnung bei allen Prozessen beginnen kann.
Dazu werden die Elemente der Zeile $i$ von Matrix $A$ um $i$ nach links und die Elemente der Spalte $j$ von Matrix B um $j$ nach unten rotiert, dies ist durch die Pfeile in Abbildung {ref}`fig:cannonstart` dargestellt.
An dem linken, bzw.
unteren Rand findet hier der Umschlag auf die gegenüberliegende  Seite statt.

Damit die Prozessoren Daten an ihren Nachbarn weiter geben können, müssen sie die Ränge der Nachbarn in der kartesischen Topologie kennen.
Diese Ränge können mithilfe von `MPI_Cart_shift` bestimmt werden.


```{code-block} c
:caption: MPI_Cart_shift
:label: lst:comshift
int MPI_Cart_shift(
  MPI_Comm comm,
  int direction,
  int disp,
  int *rank_source,
  int *rank_dest
)
```

Das Argument `direction` bestimmt, in welche Richtung der nächste Rank bestimmt werden soll (also entlang der x oder der y-Achse). Der Parameter  `disp` gibt an, wie weit der Nachbar, an den die Daten verschickt werden sollen, von dem Sendeknoten entfernt liegt.
Die so berechneten Ränge werden in den Variablen `rank_source` und  `rank_dest` gespeichert.
Dabei wird in `rank_source` gespeichert, von wem man Daten empfängt (also von wem der Prozess selbst der rechte Nachbar ist) und an wen man Daten sendet (also z.B. den rechten Nachbarn).
Dies kann dann für die Sende- und Empfangsbefehle verwendet werden.


```{code-block} c
:label: lst:canoninit
:caption: Cannon: Initiale Verschiebung der Daten
MPI_Cart_shift(comm_2d, 1, -my_coord[0], &source, &dest);
MPI_Sendrecv_replace(&A, nlocal *nlocal, MPI_DOUBLE, dest, 1, source, 1,
                     comm_2d, &status);
MPI_Cart_shift(comm_2d, 0, -my_coord[1], &source, &dest);
MPI_Sendrecv_replace(&B, nlocal *nlocal, MPI_DOUBLE, dest, 1, source, 1,
                     comm_2d, &status);
```


Für die oben beschriebene Rotation können also die Ränge von Quell- und Zielprozess wie in Quelltext {ref}`lst:canoninit` dargestellt bestimmt werden.
Dabei ist in `my_coord` die lokale Koordinate im neu erzeugten Kommunikator gespeichert und mit $[0]$ bzw.
$[1]$ kann auf die $x$ bzw. $y$ Koordinate zugegriffen werden.

```{code-block} c
:caption: MPI_Sendrecv_replace
int MPI_Sendrecv_replace(
  void *buf, int count,
  MPI_Datatype datatype,
  int dest,int sendtag,
  int source, int recvtag,
  MPI_Comm comm,
  MPI_Status * status
)
```

Zum Senden und Empfangen der Daten verwenden wir in diesem Fall den MPI Befehl `MPI_Sendrecv_replace`. Diese Funktion sendet und empfängt Daten im gleichen Puffer  `buf`, das heißt, die alten Daten werden überschrieben.
Die Daten werden an `dest` geschickt und von  `source` empfangen.
Die Funktion sorgt dafür, dass es keinen Deadlock gibt und dass die Daten in `buf` erst überschrieben werden, wenn sie von dem Sende-Teil nicht mehr benötigt werden. Dadurch wird Speicherplatz und zusätzliches Kopieren gespart.  In der ersten Spalte von Abbildung {ref}`fig:canonrot` ist dargestellt, wie die Matrizen nach der Rotation verteilt sind.

:::{figure} Bilder/canonround.png
:label: fig:canonrot

Verschiebung der Matrizen in den Iterationen des Cannon-Algorithmus
:::

Nach diesem initialen Schritt kann die eigentliche Berechnung beginnen.
Jeder Prozess berechnet nun zunächst die Matrix-Multiplikation für die lokal vorhandenen Elemente.
Danach werden die Elemente ringförmig an den Nachbarn weitergegeben.
Jeder Prozess schickt seine aktuellen Daten der Matrix $A$ an seinen *linken* Nachbarn und die aktuellen Daten der Matrix $B$ an seinen *unteren* Nachbarn.
Wir verwenden wieder die Funktion `MPI_Cart_shift`, um diese Nachbarn zu bestimmen.

Die Berechnung und die Weitergabe der Daten an den Nachbarn wird so lange wiederholt, bis jeder Prozess alle Daten hat, welche er für die Berechnung seiner Elemente braucht.
Es werden also, wenn wir $p$ Prozesse haben, $\sqrt {p}$ Iterationen durchgeführt.
Die Schleife ist in Quelltext {ref}`lst:cannon` dargestellt.

Am Ende hat jeder Prozess das Ergebnis für seinen Teil der Matrix C.
Das Ergebnis kann nun gesammelt werden oder zurück in eine Datei geschrieben werden.


```{code-block} c
:label: lst:cannon
:caption: Cannon Algorithmus Berechnung in der Schleife
MPI_Cart_shift(comm_2d, 1, -1, &right, &left);
MPI_Cart_shift(comm_2d, 0, -1, &down, &up);
for (i = 0; i < dims[0]; i++) {
  MatrixMultiply(nlocal, A, B, C); // C=C+A*B
  // Verschiebung der Matrix A um einen Block nach links
  MPI_Sendrecv_replace(a, nlocal * nlocal, MPI_DOUBLE, left, 1, right, 1,
                       comm_2d, &status);
  // Verschiebung der Matrix B um einen Block nach oben
  MPI_Sendrecv_replace(b, nlocal * nlocal, MPI_DOUBLE, up, 1, down, 1, comm_2d,
                       &status);
}
```


## Gaußeliminierung

Als nächstes Beispiel für einen Algorithmus, der sich sowohl mit MPI als auch mit OpenMP parallelisieren lässt, ist die Gaußeleminierung.
Ziel der Gaußeleminierung ist es, ein Gleichungssystem mit $n$ Gleichungen und $n$ Unbekannten zu lösen.
In der Mathematik ist die Gaußsche Eliminierung, die auch als Zeilenreduktion bezeichnet wird, ein Algorithmus zur Lösung linearer Gleichungssysteme.
Er besteht aus einer Folge von Operationen, die an der Koeffizientenmatrix durchgeführt werden, die aus den Koeffizienten des Gleichungssystems besteht
$$
\begin{array}{ccccccccl} a_{11}x_{1} & + & a_{12}x_{2} & + & \cdots & + & a_{1n}x_{n} & = & b_{1} \\ a_{21}x_{1} & + & a_{22}x_{2} & + & \cdots & + & a_{1n}x_{n} & = & b_{2} \\ \vdots & + & \vdots & + & \ddots & + & \vdots & = & \vdots \\ a_{n1}x_{1} & + & a_{n2}x_{2} & + & \cdots & + & a_{nn}x_{n} & = & b_{n}
    \end{array}
$$

Diese Methode kann auch zur Berechnung des Rangs einer Matrix, der Determinante einer quadratischen Matrix und der Inversen einer invertierbaren Matrix verwendet werden.
Die Methode ist nach Carl Friedrich Gauß (1777-1855) benannt, obwohl einige Spezialfälle der Methode - wenn auch ohne Beweis - den chinesischen Mathematikern bereits um 179 n.
Chr.
bekannt waren.

Im ersten Schritt wird das Gleichungssystem auf Stufenform gebracht.
Stufenform heißt, dass pro Zeile mindestens eine Variable weniger auftritt, also mindestens eine Variable eliminiert wird.

$$
\begin{array}{ccccccccccl}
      {\tilde {a}}_{11}x_{1} & + & {\tilde {a}}_{12}x_{2} & + & \cdots & + & {\tilde {a}}_{1(n-1)}x_{n-1}   & + & {\tilde {a}}_{1n}x_{n}     & = & {\tilde {b}}_{1} \\
                             &   & {\tilde {a}}_{22}x_{2} & + & \cdots & + & {\tilde {a}}_{2(n-1)}x_{n-1}   & + & {\tilde {a}}_{2n}x_{n}     & = & {\tilde {b}}_{2} \\
                             &   &                        &   & \ddots &   & \vdots                         &   & \vdots                     &   & \vdots \\
                             &   &                        &   &        &   & {\tilde {a}}_{(n-1)(n-1)}x_{n-1} & + & {\tilde {a}}_{(n-1)n}x_{n} & = & {\tilde {b}}_{n-1} \\
                             &   &                        &   &        &   &                                &   & {\tilde {a}}_{nn}x_{n}     & = & {\tilde {b}}_{n}
    \end{array}
$$

Zum Erreichen der Stufenform werden elementare Zeilenumformungen benutzt, mit Hilfe derer das Gleichungssystem in ein neues transformiert wird, welches aber dieselbe Lösungsmenge besitzt.
Ausreichend sind zwei Arten von elementaren Zeilenumformungen:
- Eine Zeile oder das Vielfache einer Zeile zu einer anderen Zeile addieren.
- Zwei Zeilen vertauschen.

Das Verfahren besteht darin, angefangen in der ersten Spalte, durch geschicktes Addieren eines Vielfachen der ersten Zeile, alle Einträge in der ersten Spalte, bis auf den ersten, auf null zu setzen.
Dies wird dann in der so modifizierten zweiten Spalte fortgesetzt, wobei diesmal Vielfache der zweiten Zeile zu den folgenden Zeilen addiert werden, sodass die zweite Spalte auch Null wird.
Dies wird so lange wiederholt, bis in der letzten Zeile nur noch das letzte Element ungleich Null ist.
Dieser Schritt funktioniert aber nur, wenn das Diagonalelement der aktuellen Spalte nicht Null ist.
In so einem Fall ist die zweite Art der Umformung nötig, da durch eine Zeilenvertauschung ein Nichtnulleintrag auf der Diagonale erzeugt werden kann.
Mithilfe dieser beiden Arten von Umformungen ist es möglich, jedes lineare Gleichungssystem auf Stufenform zu bringen.
Im zweiten Schritt des Verfahrens, dem Rückwärtseinsetzen, werden ausgehend von der letzten Zeile, in der nur noch eine Variable auftaucht, die Variablen ausgerechnet und in die darüber liegende Zeile eingesetzt.
Anders ausgedrückt kann man das Verfahren wie folgt beschreiben:

1. Transformiere $A$ und $b$ zu $A'$ und $b'$, sodass
   $A'*x = b'$, mit der gleichen Lösung wie $A*x = b$
   $A'$ ist eine Diagonalmatrix, d.h. $a_{i,j} = 0 \text{ für } j > i$
2. Löse:

$x_n = \frac{b'_n}{a'_{n,n}}$

$x_i = b'_i - \frac{\sum_{j=i+1}^n a'_{i,j}x_{j}}{a'_{i,i}} \quad \text{für } n-1 \geq i \geq 1$

Die Transformation der Matrix von $A$ nach $A'$ kann mit Algorithmus {ref}`alg:gauss` implementiert werden.


:::{prf:algorithm} Gauß-Algorithmus
:label: alg:gauss

**Eingabe:** Matrix A, $n\times n$, Vektor b

**Ausgabe:** Matrix A' $n\times n$, Vektor b'

1. **for** $1\leq k \leq n-1$ **do** ▷ *Für Zeile $k$ von $1$ bis $n-1$ in $A$*
2. &emsp;&emsp;**for** $k+1\leq i \leq n$ **do** ▷ *Für $i$ in Zeile $k+1$ bis $n$:*
3. &emsp;&emsp;&emsp;&emsp;**for** $k+1\leq j \leq n$ **do** ▷ *subtrahiere von Zeile  $i$ das $\frac{a_{i,k}}{a_{k,k}}$ -fache der Zeile  $k$*
4. &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;$a_{i,j} \gets a_{i,j}-\frac{a_{i,k}}{a_{k,k}}*a_{k,j}$
5. &emsp;&emsp;&emsp;&emsp;**end for**
6. &emsp;&emsp;&emsp;&emsp;$b_i \gets b_i-\frac{a_{i,k}}{a_{k,k}}*b_k$
7. &emsp;&emsp;&emsp;&emsp;$a_{i,k} \gets 0$
8. &emsp;&emsp;**end for**
9. **end for**
:::

### Beispiel
Wir wollen das Verfahren an einem Gleichungssystem mit drei Unbekannten veranschaulichen:
$$
\begin{array}{ccccccl} 1*x_1 & + & 2*x_2 & + & 2*x_3 & = & 9 \\ 3*x_1 & + & & & 4*x_3 & = & 13 \\ 2*x_1 & + & 3*x_2 & + & 1*x_3 & = & 13
    \end{array}
$$

In der ersten Runde unseres Algorithmus subtrahieren wir das 3-Fache der 1.
Zeile von der 2.
Zeile und das 2-fache der 1.
Zeile von der dritten Zeile.
Wir erhalten dann das folgende Gleichungssystem:
$$
\begin{array}{ccccccl} 1*x_1 & + & 2*x_2 & + & 2*x_3 & = & 9 \\ & & -6*x_2 & - & 2*x_3 & = & -14 \\ & & -1*x_2 & - & 3*x_3 & = & -5
    \end{array}
$$

In der 2.
Runde subtrahieren wir das $\frac{1}{6}$-fache der 2.
Zeile von der 3.
Zeile und erhalten:
$$
\begin{array}{ccccccl} 1*x_1 & + & 2*x_2 & + & 2*x_3 & = & 9 \\ & & -6*x_2 & - & 2*x_3 & = & -14 \\ & & & & -\frac{8}{3}*x_3= -\frac{8}{3}
    \end{array}
$$

Nun kann durch Rückwärtseinsetzen das Gleichungssystem gelöst werden:
$$
\begin{array}{lcccr} x_3 &  &  & = & 1 \\ x_2 & = & (-14+2*x_3)/(-6) & = & 2 \\ x_1 & = & 9 - 2*x_2 - 2*x_3 & = & 3
    \end{array}
$$
Nicht jedes Gleichungssystem ist eindeutig lösbar, wenn z.B. eine Gleichung das Vielfache einer anderen Gleichung ist, wird es nicht möglich sein, eine Lösung zu finden.

### Pivotisierung

In der derzeitigen Version des Algorithmus wird von Gleichung $i$ immer die Gleichung $k$ subtrahiert, wobei $k=1,...,n-1$ ist.

Es kann aber auch passieren, dass das erste Element der $k$-ten Zeile $a_{kk}$ sehr nah an null ist.
Um dies zu vermeiden, können wir in der Spalte $k$ den maximalen Wert bestimmen und diese Zeile als *Pivotzeile* benutzen.
Dafür müsste die $k$-te Zeile und die Zeile mit dem maximalen Wert in der $k$-ten Spalte vertauscht werden.

Nach diesem Verfahren würde in unserem obigen Beispiel in Runde $1$ statt der $1.$ die $2.$ Zeile als Pivotzeile benutzt.

### Serieller Algorithmus in C
Bei der Implementierung fassen wir die Matrix $A$ und den Vektor $b$ in einer Matrix $B = [A|b]$ zusammen.
Dies hat den Vorteil, dass die Daten gemeinsam im Speicher liegen und so effizienter auf sie zugegriffen werden kann.

Die serielle Version des Algorithmus in C kann dann wie in Quelltext {ref}`lst:gauss:seq` folgt aussehen.
Mit drei $for$-Schleifen liegt die Laufzeit des seriellen Algorithmus bei $O(n^3)$.
Wenn keine Pivot-Zeile gefunden wird, d.h. alle Werte (fast) gleich null sind, ist das System nicht lösbar.
Dabei hat die Matrix die Dimensionen $(n,m)$, wobei gilt $m=n+1$


```{code-block} c
:label: lst:gauss:seq
:caption: Serieller Gauß-Algorithmus
// Umformung der Matrix B
for (int k = 0; k < n - 1; k++) {
  if (pivoting) {
    int maxIdx = finde_max_k(B, n, m, k);
    swap(B, n, m, k, maxIdx, k);
  }
  if (B[k * m + k] < 1e-16) {
    printf("Keine Loesung, da alle werte  Null sind");
    return;
  }
  for (int i = k + 1; i < n; i++) {
    double q = B[i * m + k] / B[k * m + k];
    for (int j = k; j < m; j++) {
      B[i * m + j] -= q * B[k * m + j];
    }
  }
}
// Berechnung der Loesung
for (int i = n - 1; i >= 0; i--) {
  x[i] = B[i * m + m - 1];
  for (int j = i + 1; j < m - 1; j++) {
    x[i] -= B[i * m + j] * x[j];
  }
  x[i] = x[i] / B[i * m + i];
}
```


### Parallelisierung mit OpenMP
Wir wollen uns bei der Parallelisierung auf die Umformung der Matrix $A$ nach $A'$ konzentrieren, da dies der rechenintensivste Teil ist.
Eine effiziente Parallelisierung des zweiten Teils ist zudem schwierig, da die einzelnen Schleifendurchläufe voneinander abhängig sind.
Die äußere Schleife kann nicht parallelisiert werden, da die Berechnungen voneinander abhängen, sodass nur die innere Schleife parallelisierbar wäre.
Hier ist in der Regel (außer bei sehr großen Matrizen) der Overhead durch die Parallelisierung größer als der Performance-Gewinn.

Die serielle Variante der Umformung von $A$ nach $A`$ kann durch die Parallelisierung der mittleren Schleife parallelisiert werden.
Parallelisierung der äußeren Schleife ist, ähnlich wie bei der Zerlegung, wegen Datenabhängigkeiten nicht möglich.
Die mittlere Schleife kann mittels der `for` Direktive parallelisiert werden.
Dies ist in Quelltext {ref}`lst:gauss:omp` dargestellt.


```{code-block} c
:label: lst:gauss:omp
:caption: Mit openMP parallelisierter Gauß-Algorithmus
for (int k = 0; k < n - 1; k++) {
  if (pivoting) {
    int maxIdx = finde_max_k(B, n, m, k);
    swap(B, n, m, k, maxIdx, k);
  }
#pragma omp parallel for default(none), shared(B, n, m, k)
  for (int i = k + 1; i < n; i++) {
    double q = B[i * m + k] / B[k * m + k];
    for (int j = k; j < m; j++) {
      B[i * m + j] -= q * B[k * m + j];
    }
  }
}
```


### Parallelisierung mit MPI
Als Nächstes wollen wir die Gauß-Eliminierung, also die Umformung der Matrix $A$ nach $A'$, mit MPI parallelisieren.
Wir verzichten hier jedoch auf die Pivotisierung, da dies den Algorithmus deutlich komplizierter machen würde.

Die Eingabedaten (die Eingabematrix) sollten mit einem *round-robin* Verfahren auf die vorhandenen Prozesse verteilt werden, da es sonst schnell zu einem Ungleichgewicht kommt: Würde man z.B.
Bei einer $16\times 16$ Matrix bei vier Prozessen die ersten vier zweilen an den Prozess 0 vergeben, so hätte dieser schon nach drei Runden der äußeren Schleife nichts mehr zu tun.

In der vorgestellten Implementierung wird die Eingabematrix $B \in \mathbb{R}^{n \times m}, n,m \in \mathbb{N}$ vom Prozess mit Rang $0$ initialisiert und auf die anderen Prozesse aufgeteilt.
Dabei gilt, wenn wir ein eindeutig lösbares Gleichungsystem haben wollen, $m=n+1$, da unsere Matrix $B$ die Form $B=[A|b]$ hat und $A$ eine quadratische Matrix der Form $n \times n$ ist.

Jeder von $p$ Prozessen hält eine lokale Matrix $b \in \mathbb{R}^{l \times m}$, wobei

$$
l =
\begin{cases}
n/p + 1 & \text{falls Rang} < n \bmod p \\
n/p & \text{sonst}
\end{cases}
$$

Die Zeile $i$ in dieser Matrix entspricht der Zeile $rank+i \cdot p$ in der Eingabematrix $A$.


Um das Prinzip zu verdeutlichen, betrachten wir das folgende Beispiel.
Seien $n = 5$, $m = 6$ und $p = 3$.
Der Prozess mit Rang $0$ initialisiert die folgende Matrix:


$$
B =
    \begin{pmatrix}
      3 & 6 & 7 & 5 & 3 & | 5 \\
      6 & 2 & 9 & 1 & 2 & | 7 \\
      0 & 9 & 3 & 6 & 0 & | 6 \\
      2 & 6 & 1 & 8 & 7 & | 9 \\
      2 & 0 & 2 & 3 & 7 & | 5
    \end{pmatrix}
$$

Die lokale Matrix $a$ des Prozesses $0$ sieht wie folgt aus:

$$
a =
    \begin{pmatrix}
      3 & 6 & 7 & 5 & 3 & | 5 \\
      2 & 6 & 1 & 8 & 7 & | 9
    \end{pmatrix}
$$

Der Prozess mit Rang $1$ hält die Matrix

$$
a =
    \begin{pmatrix}
      6 & 2 & 9 & 1 & 2 & | 7 \\
      2 & 0 & 2 & 3 & 7 & | 5
    \end{pmatrix}
$$

Der Prozess mit Rang $2$ hält die Matrix

$$
a =
    \begin{pmatrix}
      0 & 9 & 3 & 6 & 0 & | 6
    \end{pmatrix}
$$

Diese Aufteilung kann mit MPI erreicht werden, wie in Quelltext {ref}`lst:gauss:mpi1` dargestellt.
Dabei wird zunächst lokal auf Prozess $0$ bestimmt, wie viele Zeilen der Prozess $r$ erhält.
Diese Information wird an den Prozess $r$ gesendet.
Danach werden die eigentlichen Daten gesendet.
Die anderen Prozesse empfangen zunächst, wie viele Zeilen sie erhalten und allozieren dann den entsprechenden Speicher.

Der Prozess $0$ kopiert die Daten zunächst in die lokale Matrix $a$ zusammenhängend in den Speicher.
Auf diese Art kann vermieden werden, dass die Zeilen einzeln verschickt werden.
Dies würde zu vielen, kleinen Nachrichten führen, was in der Regel ineffizient ist.
Da der Prozess $0$ die Schleife der Prozesse von hinten nach vorne durchgeht, ist nach der letzten Iteration der eigene Anteil der Matrix $B$ in $a$ gespeichert.
Diese muss dann auch nicht mehr (an sich selbst) verschickt werden.


```{code-block} c
:label: lst:gauss:mpi1
:caption: Verteilung der Matrix mit MPI
if (rank == 0) {
  a = (double *)malloc((n / p + 1) * m * sizeof(double));
  for (int r = p - 1; r >= 0; r--) {
    // Bestimmt Groesse der lokalen Matrizen
    l = n / p + (r < n % p ? 1 : 0);
    // Initialisiert und verteilt die lokalen Matrizen
    for (int loc_row = 0; loc_row < l; loc_row++) {
      for (int j = 0; j < m; j++) {
        int glob_row = r + loc_row * p;
        a[loc_row * m + j] = B[glob_row * m + j];
      }
    }
    if (r > 0) {
      MPI_Send(&l, 1, MPI_INT, r, 0, MPI_COMM_WORLD);
      MPI_Send(a, l * m, MPI_DOUBLE, r, 1, MPI_COMM_WORLD);
    }
  }
  // Alle anderen Prozesse
} else {
  MPI_Recv(&l, 1, MPI_INT, 0, 0, MPI_COMM_WORLD, MPI_STATUS_IGNORE);
  a = (double *)malloc(l * m * sizeof(double));
  MPI_Recv(a, l * m, MPI_DOUBLE, 0, 1, MPI_COMM_WORLD, MPI_STATUS_IGNORE);
}
```


Nachdem die Matrix so auf die Prozesse verteilt wurde, kann die Berechnung beginnen.
Dabei hat immer der Prozess, für den `k % p == rank` gilt, die aktuelle Zeile $k$, die eliminiert werden soll.

Diese wird dann mithilfe der `MPI_Bcast`-Funktion an alle anderen Prozesse verteilt.
Alle Prozesse verwenden diese Zeile dann, um ihre lokalen Zeilen zu aktualisieren.
Der Prozess $0$ speichert zudem die aktuelle Zeile $k$ in der Lösungsmatrix $A$.
Dieses Vorgehen ist in Quelltext {ref}`lst:gauss:mpi2` dargestellt.


```{code-block} c
:label: lst:gauss:mpi2
:caption: Gauß-Eliminierung der  Matrix B mit MPI
for (int k = 0; k < n - 1; k++) {
  int local_row = (k + 1 - rank) / p;
  if (rank == k % p) {
    for (int i = 0; i < m; i++) {
      zeilek[i] = a[i + local_row * m];
    }
  }
  MPI_Bcast(&(zeilek[k]), m - k, MPI_DOUBLE, k % p, MPI_COMM_WORLD);
  if (rank == 0) { // Kopiere die aktuelle Zeile in die Loesungsmatrix
    for (int j = 0; j < m; j++) {
      int idx = pivot_idx * m + j;
      if (j < k) {
        A[idx] = 0;
      } else {
        A[idx] = zeilek[j];
      }
    }
  } // Aktualisiere alle lokalen Zeilen
  for (int i = local_row; i < l; i++) {
    double q = a[i * m + k] / zeilek[k];
    for (int j = k; j < m; j++)
      a[i * m + j] -= q * zeilek[j];
  }
}
```


:::{exercise} Selbsttestaufgabe 1
Die MPI Lösung vertauscht im Round-Robin-Verfahren die Zeilen.
Wäre es möglich, zusammenhängende Zeilen direkt zu verschicken, ohne viel am Algorithmus zu verändern?
:::

## Lösen von PDEs am Beispiel der 1-D Wärmeleitungsgleichung
Partielle Differenzialgleichungen (PDE, engl.
*Partial differential equations*) sind ein nützliches Werkzeug für die Beschreibung natürlicher Phänomene wie Wärmeübertragung, Flüssigkeitsströmung, mechanische Spannungen usw.
Viele Programme, die auf HPC-Systemen laufen, basieren auf PDEs und ihren numerischen Lösungen.
Die Phänomene werden dabei mit räumlichen und zeitlichen Ableitungen beschrieben, wodurch sich die Differenzialgleichungen ergeben.
Zum Beispiel kann die Temperaturentwicklung in einem dünnen isolierten Stab der Länge $L$ ohne Wärmequellen an den Rändern durch eine PDE der folgenden Form beschrieben werden:


$$
\frac{\partial T(x,t)}{\partial t} = c*\frac{\partial^2 T(x,t)}{\partial x^2}
$$
wobei $T(x, t)$ eine unbekannte Temperatur an der Position $x$ zum Zeitpunkt $t$ ist.
Übersetzt heißt die Gleichung, dass die erste Ableitung der Temperatur nach der Zeit gleich der  Temperaturleitfähigkeitskonstante $c$ mal der zweiten Ableitung der Temperatur nach dem Ort ist.
Für die Temperaturleitfähigkeitskonstante liegen typische Werte für Metalle bei etwa $10^{-5} m^2/s$.
Um die Lösung der obigen PDE vollständig zu bestimmen, benötigen wir als Anfangstemperatur des Stabes die Konstante $T_0$.
In unserem vereinfachten Fall gehen wir von der gleichen Temperatur auf dem gesamten Stab, außer an den beiden Randpunkten, aus.

$$
T(x,0) = T_0
$$

Schließlich werden dann noch als weitere Randbedingung fixe Temperaturen, unabhängig von der Zeit, an beiden Enden des Stabes eingeführt:

$$
T (0) = T_L und
    T(L) = T_R
$$

Für den numerischen Lösungsansatz wird der Problembereich diskretisiert und die Ableitungen werden z.
B.
durch finite Differenzen approximiert.
Das bedeutet, dass wir unseren Stab der Länge $L$ in konstante Stücke der Breite $\Delta x$ zerlegen.

Die zeitliche Entwicklung kann dann durch eine explizite iterative Berechnung, z.
B.
nach der Euler-Methode, ermittelt werden, die auf der Extrapolation der aktuellen Lösung und ihrer Ableitungen in den nächsten Zeitschritt, unter Berücksichtigung der Randbedingungen beruht.
Wir werden das Problem vereinfachen, indem wir nur den 1-D-Bereich analysieren.
Eine Ausdehnung in die 2-D-Domäne, d.
h. einer Platte ist aber recht einfach und wird in den Übungsaufgaben bearbeitet.

Für unseren vereinfachten Fall, einem isolierten dünnen langen Stab, gibt es eine exakte analytische Lösung.
Die Temperatur verteilt sich linear zwischen den beiden fixen Temperaturen an den Rändern.
In realen Fällen, mit realistischeren Geometrien und komplexen Randbedingungen, existiert eine solche analytische Lösung vielleicht nicht.
Daher ist eine ungefähre numerische Lösung die einzige Option.

Um die numerische Lösung zu finden, muss das Gebiet, wie erwähnt, im Raum diskretisiert werden, mit $j = 1 \cdots N$ Punkten.
Um das Problem zu vereinfachen, sind die Diskretisierungspunkte äquidistant, sodass $x_{j+1}- x_{j} = \Delta x$ eine Konstante ist.
Jeder dieser diskreten Punkte hat eine Temperatur, wobei die Temperatur an den beiden Randpunkten konstant ist.
Schließlich müssen wir auch die Zeit in gleich große Zeitschritte, also $t_{i+1} - t_i = \Delta t$ diskretisieren.
Mit der Finite-Differenzen-Methode für zeitliche und räumliche Ableitungen erhalten wir dann:
$$
\frac{\partial T(x,t)}{\partial t}\approx \frac{T_j(t_{i+1}) - T_j(t_i)}{\Delta t}
$$
und
$$
\frac{\partial^2 T(x,t)}{\partial x^2} \approx \frac{T_{j-1}(t_i)-2T_j(t_i) + T_{j+1}(t_i)}{(\Delta x)^2}
$$

als Ersatz für die Ableitungen in unserer kontinuierlichen PDE.
Somit haben wir eine lineare Gleichung für jeden Punkt $x_j$ .
Unter Verwendung der expliziten Euler-Methode für die Zeitintegration erhalten wir nach einiger Umordnung der Faktoren einen einfachen Algorithmus zur Berechnung der neuen Temperaturen $T _j(t_{i+1})$ aus den Temperaturen des vorherigen Zeitschrittes:


$$
T_j(t_{i+1}) = T_j(t_i) + \frac{c \Delta t}{(\Delta x)^2}(T_{j-1}(t_i)-2T_j(t_i) + T_{j+1}(t_i))
$$

In jedem Diskretisierungspunkt wird eine neue Temperatur $T_j(t_{i+1})$ durch die Summierung der Temperatur aus der vorherigen Iteration mit einem Produkt aus einem konstanten Faktor $\frac{\Delta t}{(\Delta x)^2}$ und einer Linearkombination der Temperaturen in drei benachbarten Punkten berechnet.

Nachdem wir die Anfangstemperaturen der inneren Punkte und die konstanten Temperaturen in den Randpunkten festgelegt haben, können wir mit dem ersten Zeitschritt beginnen, um die aktualisierten Werte der Stabtemperatur zu erhalten.
Man beachte, dass bei der expliziten Euler-Methode die Wärmeleitfähigkeit $c$, die räumliche Diskretisierung $\Delta x$ und der Zeitschritt $\Delta t$ in einer geeigneten Beziehung stehen müssen, damit die Lösung stabil ist.
In unserem Fall lautet diese: $c \Delta t/(\Delta x)^2 \leq 0,5$.
Diese-Bedingung kann informell mit der Tatsache erklärt werden, dass eine numerische Methode in einer Zeit fortschreiten muss, die langsamer ist als das simulierte physikalische Phänomen.
In unserem Fall wirkt sich eine Änderung der Temperatur höchstens auf die benachbarten Punkte aus.
Daher sind bei kleineren $\Delta x$ kürzere Zeitschritte erforderlich, um die simulierte Temperaturdiffusion korrekt zu erfassen.

Wann müssen wir die Iteration stoppen?
Entweder nach einer festen Anzahl von Zeitschritten $nt$, oder wenn die Lösung eine bestimmte Genauigkeit erreicht, oder wenn die maximale Differenz zwischen der vorherigen und der aktuellen Temperatur unter einen bestimmten Wert fällt.

### Serielle Lösung
Wir wollen uns zunächst wieder den seriellen Algorithmus ansehen.

:::{prf:algorithm} Algorithmus zur Lösung der 1-D Wärmeleitungsgleichung

**Eingabe:** N - Anzahl der Punkte,

**Ausgabe:** T - ungefähre Temperatur

1. c, $T_0$, $T_L$ und $T_R$, $\Delta t$
2. $err$ gewünschte Genauigkeit,
3. $T_{old}$ Feld der Größe N für die alte Temperatur
4. $T_{new}$ Feld der Größe N für die neue Temperatur
5. Initialisiere $T_{old}$ und $T_{new}$ mit $T_0, T_R, T_L$
6. **while** Endbedingung nicht erfüllt **do**
7. &emsp;&emsp;**for** $1 \leq j\leq N-1$ **do**
8. &emsp;&emsp;&emsp;&emsp;Berechne $T_{new}(j)$ mit $T_{old}(j-1), T_{old}(j), T_{old}(j+1)$
9. &emsp;&emsp;**end for**
10. &emsp;&emsp;Swap($T_{new}, T_{old}$)
11. **end while**
:::

Der interessante Teil des Algorithmus ist die `while`-Schleife zwischen Zeile 6 und 11. Diesen Teil kann man, wie in Quelltext {ref}`lst:stencilseq` dargestellt, implementieren.
In der Konstanten $C$ ist dabei $\frac{c\Delta t}{(\Delta x)^2}$ zusammengefasst.


```{code-block} c
:label: lst:stencilseq
:caption: Serieller Code zur Lösung der 1-D Wärmegleichung
double *Told;
double *Tnew;
...
int iter = 0;
while (iter < MAX_ITER) {
  for (int i = 1; i <= n; i++) {
    Tnew[i] = Told[i] + C * (Told[i - 1] - 2.0 * Told[i] + Told[i + 1]);
  }
  double *T = Told;
  Told = Tnew;
  Tnew = T;
  iter++;
}
```


Für diese einfache PDE gibt es auch eine analytische Lösung.
Die Temperatur wird im Stab eine lineare Verteilung zwischen den beiden festen Temperaturen $T_l$ und $T_r$ haben.
In Abbildung {ref}`fig:stencilSol` ist dargestellt, wie sich die Lösung für einen Stab der Länge eins für $1000$ Punkte (also $\Delta x=0.001$) für $T_l=24$, $T_r=18$ und $T_0=20$ dieser linearen Verteilung annähert.

:::{figure} Bilder/1d_verteilung.png
:figclass: margin
:label: fig:stencilSol

Lösung nach unterschiedlichen Iterationen für die 1-D Wärme-Gleichung
:::

### Lösung mit OpenMP
Die Berechnung der 1-D-Wärmeübertragung mit einem Multicore-Prozessor ist mithilfe von OpenMP recht einfach, wenn Quelltext {ref}`lst:stencilseq` als Ausgangspunkt für die Parallelisierung genommen wird.
Die Iterationen der inneren Schleife sind unabhängig, während die Iterationen der äußeren Schleife nacheinander ausgeführt werden müssen.
In Quelltext {ref}`lst:stencilpar` ist die Implementierung mit OpenMP dargestellt.


```{code-block} c
:label: lst:stencilpar
:caption: OpenMP Code zur Lösung der 1-D Wärmegleichung
double *Told;
double *Tnew;
...
int iter = 0;
while (iter < MAX_ITER) {
#pragma omp parallel for default(none) shared(Tnew, Told, C, n)
  for (int i = 1; i <= n; i++) {
    Tnew[i] = Told[i] + C * (Told[i - 1] - 2.0 * Told[i] + Told[i + 1]);
  }
  double *T = Told;
  Told = Tnew;
  Tnew = T;
  iter++;
}
```


### MPI
Um die Lösung mit MPI zu implementieren, muss das Problem zunächst zerlegt werden (eng.
decomposed).
Wir zerlegen es also in Unterbereiche, die nach Möglichkeit gleich groß sind.
Dabei sollte die Anzahl der Unterbereiche gleich der Anzahl der Prozesse sein.
Nehmen wir also an, wir haben $N$ diskretisierte Punkte entlang der x-Achse.
Wenn nun $N \bmod p=0$ ist, muss jeder Prozess $N_p=N/p$ Punkte berechnen.
Damit nun aber jeder Prozess auch die Randpunkte seines Bereiches berechnen kann, benötigt er die Randpunkte des linken und rechten Prozesses (wenn diese existieren).
Das bedeutet, dass in jeder Iteration diese Randpunkte zwischen den Prozessen, mit der Hilfe von MPI, ausgetauscht werden müssen.

:::{figure} Bilder/stencilMPI.png
:figclass: margin
:label: fig:stencilMPI

Randaustausch in MPI für die 1-D Wärme Gleichung
:::

Dies ist in Abbildung {ref}`fig:stencilMPI` für sechzehn Punkte und vier Prozesse dargestellt.
Außerdem muss dabei beachtet werden, dass genug Speicher alloziert wird, um auch für die Randpunkte Platz zu haben.
In Quelltext {ref}`lst:stencilmpi` ist eine mögliche Lösung für MPI dargestellt.
Dabei ist zu beachten, dass der letzte und der erste Prozessor jeweils einen Punkt weniger brauchen, da sie nur an einer Seite Punkte austauschen müssen.

Durch die Verwendung von `MPI_PROC_NULL` für die Nachbarn des ersten und den letzten Prozess wird eine if-else Abfrage beim Senden oder Empfangen vermieden. Einen Sende- oder Empfangsbefehl mit dem Ziel `MPI_PROC_NULL` wird von MPI zur Laufzeit ignoriert.

Am Schluss wird das Ergebnis mit Hilfe der kollektiven Gather-Operation eingesammelt.


```{code-block} c
:label: lst:stencilmpi
:caption: MPI Code zur Lösung der 1-D Wärmegleichung
void head_mpi(int Nx, float Tl, float Tr, float To, float C, int N, float dx){
  float *told, *tnew;
  int my_id, num_p;
  MPI_Comm_rank(MPI_COMM_WORLD, &my_id);
  MPI_Comm_size(MPI_COMM_WORLD, &num_p);
  int localN = Nx / num_p;
  int my_size = localN + 2;
  double t1, t2;
  if (my_id == 0) {
    my_size -= 1;
  }
  if (my_id == num_p - 1) {
    my_size -= 1;
  }
  tnew = (float *)malloc(my_size * sizeof(float));
  told = (float *)malloc(my_size * sizeof(float));
  for (int i = 0; i < my_size; i++) {
    told[i] = To;
  }
  if (my_id == 0) {
    tnew[0] = Tl;
    told[0] = Tl;
  }
  if (my_id == num_p - 1) {
    tnew[my_size - 1] = Tr;
    told[my_size - 1] = Tr;
  }
  int right = my_id < num_p - 1 ? my_id + 1 : MPI_PROC_NULL;
  int left = my_id != 0 ? my_id - 1 : MPI_PROC_NULL;
  int iter = 0;
  while (iter < N) {
    for (int i = 1; i < my_size - 1; i++)
      tnew[i] = told[i] + C * (told[i - 1] - 2.0 * told[i] + told[i + 1]);

    MPI_Sendrecv(&tnew[my_size - 2], 1, MPI_FLOAT, right, 0x5, &tnew[0], 1,
                 MPI_FLOAT, left, 0x5, MPI_COMM_WORLD, MPI_STATUS_IGNORE);
    MPI_Sendrecv(&tnew[1], 1, MPI_FLOAT, left, 0x1, &tnew[my_size - 1], 1,
                 MPI_FLOAT, right, 0x1, MPI_COMM_WORLD, MPI_STATUS_IGNORE);
    float *T = told;
    told = tnew;
    tnew = T;
    iter++;
  }
  float *result = 0;
  if (my_id == 0) {
    result = (float *)malloc(sizeof(float) * Nx);
    MPI_Gather(told, localN, MPI_FLOAT, result, localN, MPI_FLOAT, 0,
               MPI_COMM_WORLD);
  } else
    MPI_Gather(&told[1], localN, MPI_FLOAT, NULL, localN, MPI_FLOAT, 0,
               MPI_COMM_WORLD);
}
```


:::{exercise} Selbsttestaufgabe 2
Wie muss der Algorithmus angepasst werden, wenn $N \bmod p \neq 0$ ist?
:::

## Dünn besetzte Matrizen
Zum Abschluss dieses Kapitels wollen wir uns mit der Multiplikation von dünn besetzten Matrizen mit einem Vektor beschäftigen.
Unter dünn besetzten Matrizen versteht man Matrizen, bei denen die meisten Einträge gleich null sind.
In diesem Fall sind auch viele Produkte der Matrix-Vektor-Multiplikation gleich null, so dass ein guter Algorithmus hier die Multiplikation einfach überspringt.
Die Matrix-Vektor-Multiplikation mit einer dünn besetzten Matrix, im Englischen Sparse Matrix Vector Multiplication, SpMV, genannt, ist die Grundlage für viele andere Algorithmen, z.B. für iterative Verfahren zur Lösung von dünn besetzten linearen Gleichungssystemen, die häufig zur Lösung von physikalischen Problemen verwendet werden.
### Das CSR Format
Es gibt verschiedene Algorithmen zur Lösung der SpMV und die Bestimmung des idealen Algorithmus für eine bestimmte Matrix ist ein wichtiges Thema der Forschung.
Die meisten Algorithmen verwenden ein besonderes Format, um die Daten der Matrix zu speichern.
Da viele Einträge der Matrix Null sind, würde die Speicherung einer $n\times m$ Matrix in einem $n \times m$ großen Array nur unnötig Platz verschwenden und zu ungünstigen Zugriffen auf den Speicher führen.
Aus diesem Grund speichern diese Formate nur die nicht-Null Elemente.
Wir wollen an dieser Stelle das Compressed Sparse Row Format, kurz CSR, vorstellen, da dieses auch in vielen Bibliotheken zur Lösung von SpMV verwendet wird.
Das CSR Format hat drei Arrays:
1. In dem Array `data` sind alle Werte der Matrix gespeichert, die ungleich Null sind
2. In dem Array `cols` sind die Spalten der Elemente gespeichert.
3. In dem Array `rowptr` sind die Indexe gespeichert, in denen eine neue Zeile im `cols`
   Array beginnt.

Ein Beispiel:

$$
Matrix =
    \begin{pmatrix}
      0 & 0 & 0 & 5 & 0 & 5 \\
      0 & 0 & 0 & 0 & 2 & 0 \\
      1 & 0 & 0 & 0 & 0 & 6 \\
      2 & 2 & 1 & 0 & 0 & 0 \\
      1 & 0 & 0 & 3 & 0 & 5
    \end{pmatrix}
$$


$$
Data = [5, 5, 2, 1, 6, 2, 2, 1, 1, 3, 5]
$$


$$
cols = [3, 5, 4, 0, 5, 0, 1, 2, 0, 3, 5]
$$


$$
rowptr = [0, 2, 3, 5, 8, (11)]
$$

Der Platzverbrauch für eine so gespeicherten Matrix ist $n+2*k$ -für eine $n \times m$ Matrix mit $k$ Elementen ungleich Null.
Dies ist, wenn viele Einträge gleich null sind, deutlich geringer als $n\times m$.
Häufig hat der `rowptr` $N+1$ Elemente, wobei der letzte Wert $k$ ist.
Dies macht die Berechnung leichter.
In Quelltext {ref}`lst:SPMVSeq` ist der serielle Algorithmus für die SpMV mit einer Matrix im CSR Format dargestellt:


```{code-block} c
:label: lst:SPMVSeq
:caption: Serielle SpMV
void SpMV(float *data, int *cols, int *rowptr, int n, int k, float *b,
          float *c) {
  int i;
  for (i = 0; i < n; i++) {
    float tsum = 0.0;
    int j;
    for (j = rowptr[i]; j < rowptr[i + 1]; j++) {
      tsum += data[j] * b[cols[j]];
    }
    c[i] = tsum;
  }
}
```


In der äußeren Schleife wird dabei jede Zeile durchgegangen.
Für jede Zeile werden dann die nicht-null Elemente der jeweiligen Zeile mit dem entsprechenden Wert aus dem Vektor $b$ multipliziert.
### OpenMP

Die Parallelisierung der SpMV ist wieder recht trivial, da die Iterationen der äußeren Schleife unabhängig voneinander sind.
Allerdings ist die Anzahl der Iterationen in der inneren Schleife unterschiedlich, je nachdem wie viel nicht-Null Elemente in einer Zeile sind.
Daher verwenden wir in diesem Fall ein dynamisches Scheduling.
Das Beispiel für OpenMP ist in Quelltext {ref}`lst:SPMVOpenMP` dargestellt.


```{code-block} c
:label: lst:SPMVOpenMP
:caption: Mit OpenMP parallelisierte SpMV
void SpMV(float *data, int *cols, int *rowptr, int n, int k, float *b,
          float *c) {
  int i;
#pragma omp parallel for default(none) \
    shared(data, cols, rowptr, n, k, b, c) private(i) schedule(dynamic)
  for (i = 0; i < n; i++) {
    float tsum = 0.0;
    int j;
    for (j = rowptr[i]; j < rowptr[i + 1]; j++) {
      tsum += data[j] * b[cols[j]];
    }
    c[i] = tsum;
  }
}
```


### MPI
Die Implementierung mit MPI ist etwas komplizierter, da wir uns zunächst überlegen müssen, wie wir die Daten aufteilen.
Zur Vereinfachung implementieren wir es so, dass der Vektor $b$ auf allen Prozessen vollständig liegt.
Da in jeder Zeile der Matrix theoretisch einen Wert aus $b$ benötigt, würde eine Verteilung von $b$ wahrscheinlich für sehr viel Kommunikation sorgen.
Auf der anderen Seite haben viele schwach besetzte Matrizen eine Diagonal-Form, sodass oft auch nur ein Teil der Daten von $b$ benötigt wird.
Um dies zu entscheiden, wäre eine Analyse der Matrix notwendig, worauf wir hier verzichten möchten, da dies ein eigenes Kapitel in diesem Skript erfordern würde.
Wir werden uns also stattdessen mit einer Aufteilung der Matrix $A$ beschäftigen.
Hier wäre die erste Möglichkeit, die wir betrachten wollen, dass wir die Matrix zeilenweise auf die Prozesse aufteilen.
In diesem Fall kann es leicht passieren, dass die Prozesse unterschiedlich viel zu tun haben, da die Zeilen unterschiedlich viele Werte haben.
Der Vorteil ist, dass jeder Wert des Ergebnis-Vektors $c$ von genau einem Prozess berechnet wird.
Dies macht das Sammeln der Daten am Schluss einfacher.
Wir gehen nun davon aus, dass die Verteilung der Matrix auf die Prozesse beim Einlesen der Matrix-Daten aus einer Datei passiert.
Jeder Prozess liest also nur die Daten ein, die er benötigt.


(tab:csr)=
**Member der CSR Matrix**


| Member | Beschreibung |
| --- | --- |
| N | Anzahl Zeilen |
| M | Anzahl Spalten |
| L | Anzahl der nicht-0 Elemente |
| local_n | Anzahl der lokalen Zeilen |
| data | Lokale Daten |
| col | Lokale Spalten |
| rowptr | Lokaler Pointer |

Die Funktion `assemble_CSR_matrix_row(file, proc,num_procs)` sei gegeben, um die Matrix zeilenweise auf die Prozesse zu verteilen.
Sie erzeugt eine Matrixstruktur, welche die in Tabelle {ref}`tab:csr` dargestellten Variablen hat.
Das Ergebnis der Matrix-Vektor Multiplikation lässt sich dann, wie in Quelltext {ref}`lst:SPMVrows` dargestellt, berechnen.
Jeder Prozess kann dabei lokal sein Ergebnis, unabhängig von den anderen Prozessen berechnen.
Am Ende muss das Ergebnis noch von Prozess 0 gesammelt werden.
Wir verwenden hier keine Gather-Funktion, da auch hier wieder die Prozesse unterschiedlich viele Zeilen berechnen könnten, je nachdem, ob `Mat->N` durch die Anzahl der Prozesse teilbar ist oder nicht.


```{code-block} c
:label: lst:SPMVrows
:caption: Zusammenführen der Ergebnisse bei SpMV mit gleichmäßiger Verteilung der Zeilen
MPI_Init(NULL, NULL);
MPI_Comm_rank(MPI_COMM_WORLD, &my_id);
MPI_Comm_size(MPI_COMM_WORLD, &num_p);
Mat = assemble_CSR_matrix_row(my_mat, my_id, num_p);
// Verteile b auf alle Prozesse
...
double *my_c = (double *)malloc(Mat->local_n * sizeof(double));
for (i = 0; i < Mat->local_n; i++) {
  int j;
  double tsum = 0.0;
  for (j = Mat->rowptr[i]; j < Mat->rowptr[i + 1]; j++) {
    tsum += Mat->data[j] * b[cols[j]];
  }
  my_c[i] = tsum;
}
// Nun beginnt die Sammlung der Loesung
if (my_id == 0) {
  c = (double *)malloc(sizeof(double) * Mat->N);
  memcpy(c, my_c, Mat->local_n * sizeof(double));
  double *curr_ptr = c + Mat->local_n;
  for (int i = 1; i < num_p; i++) {
    int recv_n = Mat->M / num_p;
    int rest = Mat->M % num_p;
    if (rest > i) {
      recv_n += 1;
    }
    MPI_Recv(curr_ptr, recv_n, MPI_DOUBLE, i, 0x10, MPI_COMM_WORLD,
             MPI_STATUS_IGNORE);
    curr_ptr += recv_n;
  }
} else {
  MPI_Send(my_c, Mat->local_n, MPI_DOUBLE, 0, 0x10, MPI_COMM_WORLD);
}
```


(tab:csradd)=
**Member der CSR Matrix**


| Member | Beschreibung |
| --- | --- |
| first_row | erste Zeile, die von diesem Prozess bearbeitet wird |
| last_row | letzte Zeile, die von diesem Prozess bearbeitet wird |


Der Nachteil dieser Lösung ist, wie gesagt, je nach Beschaffenheit der Matrix, dass die Anzahl der nicht-Null Elemente sehr ungleichmäßig auf die Prozesse verteilt wird.
Daher ist eine andere Möglichkeit, die Nicht-Null Elemente möglichst gleichmäßig auf die Prozesse zu verteilen.
Dabei kann es aber passieren, dass zwei (nebeneinander) liegenden Prozesse gemeinsam ein Element des Lösungsvektors $c$ berechnen.
Eine weitere Schwierigkeit ist, dass nun alle Matrizen einen unterschiedlich großen Teil des Lösungsvektors $c$ berechnen und diese Information zunächst gesammelt werden muss, um das Ergebnis am Ende richtig zusammenzustellen.

Wir lassen das Aufteilen der Daten wieder durch eine Eingabe-Funktion erledigen und erweitern unsere Matrix um zwei weitere Elemente, wie in Tabelle {ref}`tab:csradd` dargestellt.
Die Berechnung der Teilergebnisse erfolgt wieder wie in Quelltext {ref}`lst:SPMVrows`.
Nun müssen wir zunächst die Teil-Ergebnisse richtig zusammenfassen.
Jeder Prozess, außer Prozess 0, schickt dazu sein erstes Element und die Zeile, für die dieses Element berechnet wurde, an den Prozess vor sich (also der mit einer um 1 geringeren ID).
Dieser überprüft dann, ob er auch ein Teil der Lösung berechnet hat.
Ist dies so, addiert er den Wert zu seinem letzten Wert.
Ist dies nicht so, speichert er den Wert lokal ab.
Dieses Vorgehen hat den Vorteil, dass die Prozesse sich nicht erst darüber einigen müssen, ob sie einen Wert gemeinsam berechnen – es wird einfach davon ausgegangen.


```{code-block} c
:label: lst:SPMVadd
:caption: Zusammenführen der Ergebnisse bei SpMV mit gleichmäßiger Lastverteilung
double *my_c = (double *)malloc(Mat->local_n * sizeof(double) + 1);
// Ein Backup-Wert fuer den Nachbarn
...
if (my_id != 0) {
  MPI_Isend(&Mat->first_row, 1, MPI_INT, my_id - 1, 0xA, MPI_COMM_WORLD,
            &srequest[0]);
  MPI_Isend(my_c, 1, MPI_DOUBLE, my_id - 1, 0xB, MPI_COMM_WORLD, &srequest[1]);
}
if (my_id != num_p - 1) {
  int last;
  double value;
  MPI_Irecv(&last, 1, MPI_INT, my_id + 1, 0xA, MPI_COMM_WORLD, &rrequest[0]);
  MPI_Irecv(&value, 1, MPI_DOUBLE, my_id + 1, 0xB, MPI_COMM_WORLD,
            &rrequest[1]);
  MPI_Waitall(2, rrequest, MPI_STATUS_IGNORE);
  if (last == Mat->last_row) {
    my_c[Mat->local_p - 1] += value;
  } else {
    my_c[Mat->local_p] = value;
    Mat->last_row += 1;
  }
}
if (my_id != 0) {
  MPI_Waitall(2, srequest, MPI_STATUS_IGNORE);
}
```


Als Nächstes muss Prozess $0$ die Daten einsammeln.
Dafür bekommt er von jedem anderen Prozess zunächst die Informationen darüber, bis zu welcher Zeile dieser das Ergebnis hat.
Die anderen Prozesse senden dann ihre Daten zu Prozess 0, wobei das erste Element ausgelassen wird, da dieses von einem anderen Prozessor kommt.


```{code-block} c
:label: lst:SPMVcollect
:caption: Einsammeln der Ergebnisse bei SpMV mit gleichmäßiger Lastverteilung
if (my_id == 0) {
  c = (double *)malloc(sizeof(double) * Mat->N);
  // +1, da wir bei 0 beginnen zu zaehlen
  memcpy(c, my_c, (Mat->last_row - Mat->first_row + 1) * sizeof(double));
  double *ptr = c + Mat->last_row + 1;
  int curr_last = Mat->last_row + 1;
  for (int i = 1; i < num_p; i++) {
    int last;
    MPI_Recv(&last, 1, MPI_INT, i, 0xC, MPI_COMM_WORLD, MPI_STATUS_IGNORE);
    MPI_Recv(ptr, (last - curr_last + 1), MPI_DOUBLE, i, 0xD, MPI_COMM_WORLD,
             MPI_STATUS_IGNORE);
    ptr += (last - curr_last + 1);
    curr_last = last + 1;
  }
} else {
  MPI_Send(&Mat->last_row, 1, MPI_INT, 0, 0XC, MPI_COMM_WORLD);
  MPI_Send(&my_c[1], Mat->last_row - Mat->first_row, MPI_DOUBLE, 0, 0xD,
           MPI_COMM_WORLD);
}
```


Der Nachteil dieser Methode ist der deutlich stärkere Kommunikations-Overhead.
Dieser kann, je nach Problemstellung, den Vorteil der gleichmäßigen Verteilung der Last übertreffen.


:::{admonition} Zusammenfassung
In diesem Kapitel wurden verschiedene parallele numerische Algorithmen vorgestellt und mit OpenMP sowie MPI implementiert:
- **Embarrassingly parallele Probleme** lassen sich ohne oder mit sehr wenig Kommunikationsaufwand parallelisieren.
  Die Monte-Carlo-Simulation ist ein typisches Beispiel: Jeder Prozess berechnet seinen Teil der Zufallsexperimente unabhängig; am Ende wird das Ergebnis mit einer Reduce-Operation zusammengeführt.
- Bei der **Matrix-Matrix-Multiplikation** ist die Parallelisierung der äußersten Schleife mit OpenMP am effizientesten, da der Thread-Overhead minimiert wird.
  Mit MPI ermöglicht der **Cannon-Algorithmus** eine speichereffiziente Parallelisierung, bei der Blöcke der Matrizen ringförmig zwischen Prozessen rotiert werden.
  Kartesische MPI-Topologien erleichtern dabei die Adressierung von Nachbarprozessen.
- Die **Gauß-Eliminierung** lässt sich mit OpenMP durch Parallelisierung der mittleren Schleife beschleunigen.
  Bei der MPI-Variante wird die Matrix im Round-Robin-Verfahren verteilt und die aktuelle Pivotzeile mit `MPI_Bcast` an alle Prozesse verteilt.
- **Stencil-Berechnungen** (am Beispiel der 1-D Wärmeleitungsgleichung) erfordern in MPI einen Randaustausch zwischen benachbarten Prozessen in jedem Zeitschritt.
  `MPI_Sendrecv` und `MPI_PROC_NULL` vereinfachen dabei die Implementierung erheblich.
- Das **Jacobi-Verfahren** ist ein iterativer Löser für $A\mathbf{x}=\mathbf{b}$, der sich ideal parallelisieren lässt, da alle Komponenten pro Iteration unabhängig berechnet werden.
  Mit OpenMP wird die äußere Schleife parallelisiert; mit MPI wird die Matrix zeilenweise verteilt und der Lösungsvektor nach jeder Iteration per `MPI_Allgather` synchronisiert.
- Das **CSR-Format** speichert dünn besetzte Matrizen platzsparend durch drei Arrays (Werte, Spaltenindizes, Zeilenzeiger).
  Die parallele SpMV lässt sich mit OpenMP durch dynamisches Scheduling und mit MPI durch eine zeilen- oder lastbasierte Verteilung der Matrix implementieren.
:::

## Iterative Verfahren: Das Jacobi-Verfahren

Eine wichtige Klasse numerischer Algorithmen, die sich gut parallelisieren lässt, sind *iterative Verfahren*.
Im Gegensatz zur Gauß-Eliminierung, die ein Gleichungssystem in einem einzigen Durchlauf exakt löst, nähern sich iterative Verfahren der Lösung schrittweise an.
Sie starten mit einem beliebigen Startwert und verbessern die Schätzung in jeder Iteration.
Iterative Verfahren sind besonders für große, dünn besetzte Matrizen attraktiv – hier ist jede Iteration nur eine SpMV, also $O(nnz)$ statt $O(n^2)$ –, während direkte Verfahren wie die Gauß-Eliminierung selbst für dünn besetzte Matrizen dichte Zwischenergebnisse erzeugen können.

### Mathematische Grundlage

Beim *Jacobi-Verfahren* wird die Matrix $A$ zerlegt in:

$$
A = D + L + U
$$

wobei $D$ die Diagonalmatrix, $L$ die strikte untere und $U$ die strikte obere Dreiecksmatrix von $A$ ist:

$$
D = \begin{bmatrix} a_{11} & & \\ & \ddots & \\ & & a_{nn} \end{bmatrix}, \quad
    L+U = \begin{bmatrix} 0 & a_{12} & \cdots \\ a_{21} & 0 & \cdots \\ \vdots & \vdots & \ddots \end{bmatrix}.
$$

Die Iterationsvorschrift lautet dann:

$$
\mathbf{x}^{(k+1)} = D^{-1}\bigl(\mathbf{b} - (L+U) \mathbf{x}^{(k)}\bigr)
$$

Komponentenweise bedeutet dies für jedes Element $i$:

$$
x_i^{(k+1)} = \frac{1}{a_{ii}}\left(b_i - \sum_{j \neq i} a_{ij} x_j^{(k)}\right)
$$

Entscheidend ist, dass in jeder Iteration ausschließlich die Werte der *vorherigen* Iteration $\mathbf{x}^{(k)}$ verwendet werden – alle Komponenten werden gleichzeitig aktualisiert.
Dies ist der wesentliche Unterschied zum Gauß-Seidel-Verfahren, das bereits aktualisierte Werte der laufenden Iteration verwendet, und macht das Jacobi-Verfahren besonders einfach zu parallelisieren.

Das Verfahren konvergiert garantiert, wenn $A$ *strikt diagonaldominant* ist, d. h. wenn für alle $i$ gilt:

$$
|a_{ii}| > \sum_{j \neq i} |a_{ij}|
$$

Als Abbruchkriterium verwendet man die maximale Änderung zwischen zwei aufeinanderfolgenden Iterationen:

$$
\max_i \left| x_i^{(k+1)} - x_i^{(k)} \right| < \varepsilon
$$

### Beispiel

Wir betrachten das Gleichungssystem $A\mathbf{x} = \mathbf{b}$ mit:

$$
A = \begin{bmatrix} 4 & 1 \\ 2 & 5 \end{bmatrix}, \quad
    \mathbf{b} = \begin{bmatrix} 9 \\ 12 \end{bmatrix}, \quad
    \mathbf{x}^{(0)} = \begin{bmatrix} 0 \\ 0 \end{bmatrix}.
$$

Die exakte Lösung ist $\mathbf{x} = ({\scriptstyle\frac{33}{18}},{\scriptstyle\frac{30}{18}})^T \approx (1.833, 1.667)^T$.
Die Matrix ist strikt diagonaldominant ($4 > 1$ und $5 > 2$), das Verfahren konvergiert also.
Die ersten Iterationen liefern:

$$
\mathbf{x}^{(1)} = \begin{bmatrix} 9/4 \\ 12/5 \end{bmatrix} = \begin{bmatrix} 2.25 \\ 2.4 \end{bmatrix}, \quad
    \mathbf{x}^{(2)} \approx \begin{bmatrix} 1.650 \\ 1.500 \end{bmatrix}, \quad
    \mathbf{x}^{(3)} \approx \begin{bmatrix} 1.875 \\ 1.740 \end{bmatrix}, \quad \cdots
$$

### Serieller Algorithmus

Der serielle Algorithmus in Quelltext {ref}`lst:jacobi:seq` verwendet zwei Felder – das aktuelle Ergebnis `x` und den neuen Schätzwert `xnew` –, damit in jeder Iteration nur die alten Werte verwendet werden.
Nach jeder Iteration werden die Zeiger getauscht.


```{code-block} c
:label: lst:jacobi:seq
:caption: Serieller Jacobi-Algorithmus
double *x    = (double *)calloc(n, sizeof(double)); // Startloesung: alle 0
double *xnew = (double *)malloc(n * sizeof(double));
double diff;
do {
  diff = 0.0;
  for (int i = 0; i < n; i++) {
    double sum = b[i];
    for (int j = 0; j < n; j++) {
      if (j != i) sum -= A[i * n + j] * x[j];
    }
    xnew[i] = sum / A[i * n + i];
    diff = fmax(diff, fabs(xnew[i] - x[i]));
  }
  double *tmp = x;  x = xnew;  xnew = tmp;
} while (diff > TOL);
free(xnew);
```


### Parallelisierung mit OpenMP

Die äußere Schleife lässt sich direkt parallelisieren, da jede Zeile $i$ unabhängig berechnet wird.
Die maximale Änderung `diff` wird als Reduktion bestimmt.
Um den Overhead für das Erzeugen des Thread-Pools nicht in jeder Iteration zu bezahlen, wird die parallele Region mit `#pragma omp parallel` außerhalb der `do-while`-Schleife geöffnet und die Schleife selbst mit `#pragma omp for` parallelisiert.


```{code-block} c
:label: lst:jacobi:omp
:caption: Jacobi mit OpenMP
double diff = 0.0;
#pragma omp parallel default(none) shared(A, b, x, xnew, n, diff)
do {
  double local_diff = 0.0;
#pragma omp for
  for (int i = 0; i < n; i++) {
    double sum = b[i];
    for (int j = 0; j < n; j++) {
      if (j != i) sum -= A[i * n + j] * x[j];
    }
    xnew[i] = sum / A[i * n + i];
    local_diff = fmax(local_diff, fabs(xnew[i] - x[i]));
  }
#pragma omp single
  {
    double *tmp = x;  x = xnew;  xnew = tmp;
    diff = 0.0;
  }
#pragma omp critical
  diff = fmax(diff, local_diff);
#pragma omp barrier
} while (diff > TOL);
```


### Parallelisierung mit MPI

Bei der MPI-Parallelisierung wird die Matrix $A$ zeilenweise auf die Prozesse verteilt (analog zur Gauß-Eliminierung).
Jeder Prozess berechnet die neuen Werte für seinen lokalen Teil des Lösungsvektors.
Da für die Berechnung von $x_i^{(k+1)}$ der *gesamte* Vektor $\mathbf{x}^{(k)}$ benötigt wird, muss dieser nach jeder Iteration mit `MPI_Allgather` an alle Prozesse verteilt werden.
Das globale Abbruchkriterium wird mit `MPI_Allreduce` und `MPI_MAX` bestimmt.
Zur Vereinfachung nehmen wir an, dass $n$ durch die Prozessanzahl teilbar ist.


```{code-block} c
:label: lst:jacobi:mpi
:caption: Jacobi mit MPI
// Jeder Prozess haelt local_n = n/nprocs Zeilen von A und b
double *x    = (double *)calloc(n, sizeof(double));
double *xnew = (double *)malloc(local_n * sizeof(double));
double local_diff, global_diff;
do {
  local_diff = 0.0;
  for (int i = 0; i < local_n; i++) {
    int gi = rank * local_n + i; // globaler Zeilenindex
    double sum = b[gi];
    for (int j = 0; j < n; j++) {
      if (j != gi) sum -= A_local[i * n + j] * x[j];
    }
    xnew[i] = sum / A_local[i * n + gi];
    local_diff = fmax(local_diff, fabs(xnew[i] - x[gi]));
  }
  // Neuen lokalen Teil einsammeln und an alle verteilen
  MPI_Allgather(xnew,   local_n, MPI_DOUBLE,
                x,      local_n, MPI_DOUBLE, MPI_COMM_WORLD);
  // Globales Abbruchkriterium
  MPI_Allreduce(&local_diff, &global_diff, 1,
                MPI_DOUBLE, MPI_MAX, MPI_COMM_WORLD);
} while (global_diff > TOL);
free(xnew);
free(x);
```


Der `MPI_Allgather`-Aufruf ist der zentrale Kommunikationsschritt: Er sorgt dafür, dass alle Prozesse nach jeder Iteration den vollständigen aktuellen Lösungsvektor besitzen.
Bei sehr vielen Prozessen oder sehr vielen Iterationen bis zur Konvergenz kann dieser Schritt zum Engpass werden.
Eine Optimierung wäre, nur bei Bedarf zu kommunizieren – allerdings erfordert das Abbruchkriterium ohnehin eine globale Reduktion pro Iteration.


:::{exercise} Selbsttestaufgabe 3
- Wie muss die MPI-Implementierung angepasst werden, wenn $n$ nicht durch die Prozessanzahl teilbar ist?
- Für dünn besetzte Matrizen im CSR-Format lässt sich der innere Vektor-Skalarprodukt-Schritt durch eine SpMV ersetzen.
  Skizzieren Sie, wie die Jacobi-Iteration für eine CSR-Matrix aussähe.
  Welche der drei CSR-Arrays werden im Jacobi-Verfahren besonders genutzt?
:::

## Lösungen der Selbsttestaufgaben


:::{dropdown} Lösung Selbsttestaufgabe 1
Ja, das wäre möglich.
Da der Algorithmus es erlaubt, Zeilen beliebig zu tauschen, kann man die Zeilen auch zu Beginn zusammenhängend verschicken.
Man muss sich in diesem Fall nur merken, in welcher Reihenfolge die Daten in die Lösungsmatrix $A$ kopiert werden.
:::


:::{dropdown} Lösung Selbsttestaufgabe 2
Die Änderung muss an zwei Stellen erfolgen.
Der erste Teil ist recht einfach - hier muss nur die lokale Größe angepasst werden, das geht z.B.
so:

  ```{code-block} c
  :caption: Lokale Größe anpassen
  int localN = Nx / num_p;
  int rest = NX % num_p;
  if (rest != 0) {
    if (my_id < rest)
      localN += 1;
  }
  int my_size = localN + 2;
  double t1, t2;
  if (my_id == 0)
    my_size -= 1;
  if (my_id == num_p - 1)
    my_size -= 1;
  ```

Der zweite Teil ist etwas komplizierter.
Da nun die Prozesse unterschiedliche Mengen an Daten verarbeiten, können wir für das Ziel nicht einfach die kollektive Gather-Operation verwenden.
Wir nehmen hier eine Implementierung mit Send und Irecv:

  ```{code-block} c
  :caption: Implementierung mit Send und Irecv
  if (my_id == 0) {
    result = (float *)malloc(sizeof(float) * Nx);
    float *pointer = result;
    MPI_Request *request = (MPI_Request *)malloc(sizeof(MPI_Request) * num_p);
    for (int p = 0; p < num_p; p++) {
      int nrecv = Nx / num_p;
      if (rest != 0 && p < rest)
        nrecv += 1;
      MPI_Irecv(pointer, nrecv, MPI_FLOAT, p, 0x2, MPI_COMM_WORLD, &request[p]);
      pointer += nrecv;
    }
    MPI_Send(told, localN, MPI_FLOAT, 0, 0x2, MPI_COMM_WORLD);
    MPI_Waitall(num_p, request, MPI_STATUS_IGNORE);
  } else {
    MPI_Send(&told[1], localN, MPI_FLOAT, 0, 0x2, MPI_COMM_WORLD);
  }
  ```
:::


:::{dropdown} Lösung Selbsttestaufgabe 3
Wenn $n$ nicht durch die Prozessanzahl teilbar ist, erhalten die ersten $n \bmod p$ Prozesse eine Zeile mehr als die übrigen.
Da die lokalen Größen dann unterschiedlich sind, muss `MPI_Allgather` durch `MPI_Allgatherv` ersetzt werden, das für jeden Prozess eine individuelle Empfangsgröße und einen Offset erlaubt.

  ```{code-block} c
  :caption: Jacobi mit MPI für beliebiges $n$
  int rest    = n % nprocs;
  int local_n = n / nprocs + (rank < rest ? 1 : 0);
  int *recvcounts = (int *)malloc(nprocs * sizeof(int));
  int *displs     = (int *)malloc(nprocs * sizeof(int));
  int off = 0;
  for (int r = 0; r < nprocs; r++) {
    recvcounts[r] = n / nprocs + (r < rest ? 1 : 0);
    displs[r] = off;
    off += recvcounts[r];
  }
  // ... Berechnung wie zuvor, dann:
  MPI_Allgatherv(xnew, local_n, MPI_DOUBLE,
                 x, recvcounts, displs, MPI_DOUBLE, MPI_COMM_WORLD);
  MPI_Allreduce(&local_diff, &global_diff, 1,
                MPI_DOUBLE, MPI_MAX, MPI_COMM_WORLD);
  ```

Für eine CSR-Matrix wird der innere Summationsschritt zu einer SpMV-Zeile.
Da das Diagonalelement $a_{ii}$ im Jacobi-Verfahren separat behandelt wird, muss es beim Durchlaufen der Zeile identifiziert und von der Summe ausgenommen werden.
Das `cols`-Array wird intensiv genutzt (für den Diagonaltest und die Adressierung von $x$), `rowptr` begrenzt die Schleife, `data` liefert die Werte.

  ```{code-block} c
  :caption: Jacobi-Schritt für eine dünn besetzte CSR-Matrix
  for (int i = 0; i < n; i++) {
    double sum  = b[i];
    double diag = 0.0;
    for (int k = rowptr[i]; k < rowptr[i + 1]; k++) {
      if (cols[k] != i) {
        sum -= data[k] * x[cols[k]]; // Nicht-Diagonalelement
      } else {
        diag = data[k];               // Diagonalelement merken
      }
    }
    xnew[i] = sum / diag;
  }
  ```

Wichtig: Das Diagonalelement muss in der CSR-Struktur vorhanden sein (also ungleich null), da sonst eine Division durch null auftreten würde.
Für Matrizen, bei denen das nicht garantiert ist, muss vor der Iteration geprüft werden.
:::

[^1]: Hier sollte man nur darauf achten, dass die Prozesse unterschiedliche Zufallszahlen verwenden
[^2]: OpenMP erlaubt es auch, mehrere, ineinander verschachtelte Schleifen zu parallelisieren.
Man spricht dann von Nested Parallelism (verschachtelter Parallelität).
Da in diesem Fall die Anzahl der Threads stark kontrolliert werden muss, und es in der Regel keinen Performance-Gewinn gibt, wollen wir in diesem Kurs verschachtelte Parallelität nicht diskutieren.