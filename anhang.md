# Anhang 1: Eine kleine Einführung in C
Da Sie für diesen Kurs die Programmiersprache C[^1] benötigen, soll in diesem Anhang eine *kurze* Einführung gegeben werden, die Ihnen den Einstieg hoffentlich ein wenig erleichtert. Dabei orientiert sich diese Einführung an einfachen Beispielen. Wir gehen dabei davon aus, dass Sie die grundlegenden Datentypen (`int`, `double`, `float`) bereits kennen und verwenden können. Dieser Einschub erhebt nicht den Anspruch, vollständig zu sein, es sollte jedoch genügen, um die Beispiele im Kurs zu verstehen.

## Das erste Programm
Ein typisches erstes Programm ist das berühmte
*Hello World*-Programm, welches es auch für C gibt.  Es zeigt die Grundstruktur eines C-Programms
und testet, ob der Compiler korrekt funktioniert.

```{code-block} c
#include <stdio.h>   // Einbinden der Standardbibliothek
                     // für Ein- und Ausgabe

int main(void) {
    printf("Hello, World!\n");  // Ausgabe auf die
                                // Konsole
    return 0;                   // Rückgabewert an
                                // das Betriebssystem
}
```

Wir wollen  dieses Beispiel Stück für Stück durchgehen.

### Die `main`-Funktion
Die Funktion `main` ist der Startpunkt jedes C-Programms und wird daher auch in jedem Programm benötigt.[^2] Sie darf auch nur ein einziges mal definiert werden.

Es gibt zwei Möglichkeiten, die `main`-Funktion sinnvoll zu definieren:
- `int main(void)`: Startpunkt ohne Eingabeparameter.
- `int main(int argc, char *argv[])`: Startpunkt mit Parametern für Kommandozeilenargumente.

Wir betrachten zunächst nur den ersten Fall, auf Parameter für die Kommandozeile gehen wir später noch ein.

Der typische Rückgabewert ist ein `int`.
Der Rückgabewert von `main` wird an das Betriebssystem zurückgegeben.
Ein `return 0;` bedeutet, dass das Programm erfolgreich beendet wurde.
Andere Werte signalisieren Fehler oder spezielle Statuscodes.

## `#include` und Standardbibliotheken

In C werden viele nützliche Funktionen nicht direkt in der Sprache selbst
definiert, sondern über sogenannte *Bibliotheken* zur Verfügung gestellt.
Damit der Compiler weiß, welche Funktionen verwendet werden dürfen, müssen
diese Bibliotheken mit dem Schlüsselwort `#include` eingebunden werden.

### Beispiel

```{code-block} c
#include <stdio.h>   // Standard Input/Output
```

Die Zeile `#include <stdio.h>` bindet die sogenannte
*Header-Datei* `stdio.h` („Standard Input/Output Header“) ein.
In dieser Datei ist unter anderem die Funktion `printf` deklariert.
Ohne dieses `#include` würde der Compiler beim Übersetzen des
Hello-World-Programms nicht wissen, was `printf` bedeutet.

### Arten von Includes
Man kann zwei Arten von Includes unterscheiden:
- `#include <...>`

Mit spitzen Klammern werden Header-Dateien aus den Standardbibliotheken
des Compilers eingebunden. Beispiel: `<stdio.h>`, `<math.h>`.
- `#include "datei.h"

Mit Anführungszeichen bindet man *eigene* Header-Dateien ein, die im aktuellen
Projektverzeichnis liegen.

### Wichtige Standardbibliotheken
Die C-Standardbibliothek bietet viele nützliche Funktionen:
- `<stdio.h>` – Ein- und Ausgabe (`printf`, `scanf`)
- `<stdlib.h>` – Speicherverwaltung, Zufallszahlen, Umwandlungen
- `<math.h>` – Mathematische Funktionen (`sqrt`, `sin`)
- `<string.h>` – Zeichenkettenfunktionen (`strlen`, `strcpy`)

C selbst ist im Kern eine sehr kleine Sprache.
Viele der alltäglichen Aufgaben, etwa Ausgaben auf dem Bildschirm, Berechnungen
mit mathematischen Funktionen oder das Arbeiten mit Zeichenketten, sind nur
über Standardbibliotheken möglich.
Das `#include`-Kommando ist daher ein zentrales Werkzeug, um Programme mächtiger und wiederverwendbarer zu machen.

## `printf`
Die Funktion `printf` stammt aus der Bibliothek `<stdio.h>` . Sie dient dazu, Text und Werte auf der Konsole auszugeben.
### Beispiele

```{code-block} c
 // einfacher Text mit Zeilenumbruch
printf("Hallo!\n");
// Ausgabe einer Ganzzahl (int)
printf("Die Zahl ist: %d\n", 10);
// Fließkommazahl mit 2 Nachkommastellen
printf("Pi ist ungefähr: %f\n", 3.14159);
```

In diesen Beispielen konnten Sie auch schon die Verwendung einiger Platzhalter von `printf` sehen. Diese werden bei der Ausführung durch den Wert, der  `printf` mit übergeben wird, ersetzt. Neben konstanten Zahlen sind hier auch Variablen möglich.

Wichtige Platzhalter für `printf` sind:
- `%d` für Ganzzahlen (int)
- `%f` für Fließkommazahlen
- `%s` für Zeichenketten
- `%c` für einzelne Zeichen

Das Sonderzeichen `\n` sorgt für einen Zeilenumbruch.
Die Funktion `printf` kann nicht nur einfachen Text oder einzelne Werte
ausgeben, sondern auch mehrere Variablen in einer formatierten Zeichenkette
kombinieren. Dazu werden mehrere Platzhalter (*Formatierungszeichen*)
im Text angegeben und die entsprechenden Variablen in der Reihenfolge nach
dem Komma übergeben.
Insgesamt kann man mit `printf` auf sehr vielfältige Art und Weise die Ausgabe formatieren.
Die allgemeine Form eines Platzhalters ist:

```{code-block} c
%[args$][flags][width][.precision][lmodifier]conversion
```

Mit `conversion` sind die oben genannten Bezeichner gemeint, also z. B. `f`. Dies sind die einzigen Parameter, die angegeben werden müssen, alles andere ist optional. Für die Details kann man z.b. die man-Page für `printf` herannehmen, hier wollen wir nur auf ein paar wichtige Parameter eingehen.
- mit `width` kann die minimale Weite angegeben werden. Wenn der Wert
  weniger Zeichen als diese Breite hat, wird er mit
  Leerzeichen aufgefüllt.
- mit `.precision` kann bei Fließkommazahlen angegeben werden, wie viele Nachkomma-Stellen angegeben werden sollen.
- mit `lmodifier` kann für verwendete Variable eine Längenmodifikation angegeben werden. So Funktioniert `%d` nur mit normalen Integern. Möchte man ein `long` ausgeben, sollte man den Modifikator `l` verwenden, also `%ld`. Double-Werte können jedoch, wie floats mit %f ausgegeben werden.

### Beispiel

```{code-block} c
#include <stdio.h>

int main(void) {
    int alter = 25;
    double pi = 3.14159;
    char name[] = "Anna";

    printf("Name: %s, Alter: %d\n", name, alter);
    printf("%s kennt die Zahl Pi: %.2f\n", name, pi);

    return 0;
}
```

## Compilieren von C-Programmen
Nachdem wir nun unser erstes C-Programm kennengelernt haben, wollen wir uns kurz damit befassen, wie aus einer `.c` Datei ein ausführbares Programm wird. Danach werden wir weitere eigenheiten von C kennenlernen.

C ist eine kompilierte Programmiersprache. Das bedeutet, dass der Quelltext
(z. B. in einer Datei `hello.c`) zunächst in Maschinencode übersetzt
werden muss, bevor das Programm ausgeführt werden kann. Diesen Vorgang nennt
man *Compilieren*.

### Compiler
Ein *Compiler* ist ein Programm, das den C-Quelltext in ein ausführbares
Programm übersetzt. Gängige Compiler sind:
- `gcc` (GNU Compiler Collection)
- `clang` (C-Compiler aus dem LLVM-Projekt) [^3]

### Beispiel
Angenommen, wir haben die Datei `hello.c` mit  dem Inhalt aus dem ersten hello-world Beispiel.

Das Programm kann mit einem Compiler wie folgt übersetzt werden:

```{code-block} bash
gcc hello.c -o hello
```

oder mit `clang`:

```{code-block} bash
clang hello.c -o hello
```

Der Parameter `-o hello` gibt an, dass die Ausgabedatei
`hello` heißen soll. Diese Datei kann anschließend direkt ausgeführt werden:

```{code-block} bash
./hello
```

## Zeiger und Arrays
Ein wichtiges Element von C ist der Umgang mit Arrays und Zeigern, auf die wir im Folgenden kurz eingehen wollen.

### Arrays
Ein Array ist eine Sammlung von mehreren Elementen desselben Typs, die
im Speicher direkt hintereinander abgelegt werden. Der Zugriff erfolgt
über einen Index, beginnend bei 0.

```{code-block} c
#include <stdio.h>

int main(void) {
    int zahlen[3] = {10, 20, 30};
    printf("Erstes Element: %d\n", zahlen[0]);
    printf("Zweites Element: %d\n", zahlen[1]);
    return 0;
}
```

In diesem Beispiel enthält `zahlen` drei Ganzzahlen. Über den Index
`0`, `1` und `2` können die Werte einzeln angesprochen werden.
### Char-Arrays und Strings
In vielen modernen Programmiersprachen wie Java oder C++ gibt es eigene String-Datentypen, die sich wie Objekte verhalten und zahlreiche Komfortfunktionen bereitstellen. In C dagegen existiert kein spezieller Datentyp *String*. Stattdessen werden Zeichenketten als Arrays von Zeichen (`(char)`) dargestellt. Ein wichtiges Detail ist, dass ein String in C immer mit einem Nullzeichen `\{`0} abgeschlossen wird. Dieses Terminierungszeichen markiert das Ende der Zeichenkette im Speicher.

Ein einfaches Beispiel verdeutlicht den Unterschied:

```{code-block} c
char name[] = "Anna";
```

Hier passiert Folgendes:
Das Array name wird mit fünf Elementen angelegt.
Die ersten vier Einträge sind die Zeichen 'A', 'n', 'n', 'a'.
Am Ende hängt der Compiler automatisch das Nullzeichen '\0' an.

Intern sieht das Array also so aus: ['A', 'n', 'n', 'a', '\0'].

Das Nullzeichen ist entscheidend, weil Funktionen aus der C-Standardbibliothek (z. B. printf, strlen, strcpy) nur so erkennen können, wo die Zeichenkette endet. Anders als in Java gibt es keine Längeninformation, die separat gespeichert wird.

### Zeiger (Pointer)
Ein Zeiger, auch Pointer genannt,  ist eine Variable, die eine Speicheradresse speichert.
Mit dem Operator `&` erhält man die Adresse einer Variablen,
mit dem Operator `*` greift man auf den Wert an dieser Adresse zu
(*Dereferenzierung*).

```{code-block} c
#include <stdio.h>

int main(void) {
    int x = 42;
    int *ptr = &x;   // ptr speichert
                     //die Adresse von x
    printf("Wert von x: %d\n", *ptr); // Zugriff über
                                      //Pointer
    return 0;
}
```

### Beziehung zwischen Arrays und Zeigern
In C verhält sich der Name eines Arrays so wie der
Zeigern auf das erste Element. Das bedeutet, dass `zahlen` im
folgenden Beispiel dieselbe Adresse wie `&zahlen[0]` liefert. Für die Ausgabe von Zeigern verwendet man bei `printf` den Bezeichner `%p`. Dieser erwartet jedoch als Datentyp ein `void*`. Mit `void*` wird in C ein universeller Zeigertyp bezeichnet. Ohne diese Konversion wäre es notwendig, eine eigene Darstellung für alle Zeigertypen (z. B. `int*`, `float*`) zu definieren.

```{code-block} c
#include <stdio.h>

int main(void) {
    int zahlen[3] = {10, 20, 30};
    printf("Adresse von zahlen: %p\n", (void*)zahlen);
    printf("Adresse von zahlen[0]: %p\n",
                    (void*)&zahlen[0]);
    return 0;
}
```

### Pointerarithmetik

Ein wichtiger Unterschied zwischen normalen Variablen und Zeigern ist,
dass man mit Zeigern *rechnen* kann. Dabei wird nicht um einzelne Bytes
erhöht, sondern jeweils um die Größe des Typs, auf den der Zeiger zeigt.

```{code-block} c
#include <stdio.h>

int main(void) {
    int zahlen[3] = {10, 20, 30};
    int *ptr = zahlen;   // zeigt auf das erste Element

    printf("ptr zeigt auf: %d\n", *ptr);       // 10
    printf("ptr+1 zeigt auf: %d\n", *(ptr+1)); // 20
    printf("ptr+2 zeigt auf: %d\n", *(ptr+2)); // 30

    return 0;
}
```

Hier zeigt `ptr` zunächst auf `zahlen[0]`. Wenn man
`ptr+1` schreibt, springt der Pointer automatisch um
`sizeof(int)` Bytes weiter – also zum nächsten Array-Element.
Das Dereferenzieren mit `*` liefert dann den Wert an dieser Stelle.

### Zeiger und Array-Indizes
Pointerarithmetik und Array-Indizierung sind in C eng miteinander verbunden.
Der Ausdruck `zahlen[i]` ist vollständig gleichbedeutend mit
`*(zahlen+i)`.

```{code-block} c
printf("%d\n", zahlen[1]);     // Array-Schreibweise
printf("%d\n", *(zahlen + 1)); // Pointer-Schreibweise
```

## Kommandozeilenparameter

In C kann die `main`-Funktion, wie wir bereits oben gezeigt haben,  nicht nur ohne Eingabeparameter
geschrieben werden, sondern auch mit zwei Parametern:

```{code-block} c
int main(int argc, char *argv[])
```

- `argc` (*argument count*) gibt die Anzahl der
  Kommandozeilenargumente an.
- `argv` (*argument vector*) ist ein Array von
  Zeichenketten (Strings), das die einzelnen Argumente enthält.

Das erste Argument `argv[0]` ist immer der Programmname selbst.
Die eigentliche Parameterliste beginnt ab `argv[1]`.

### Beispiel
Angenommen, wir speichern folgendes Programm in der Datei
`greet.c`:

```{code-block} c
#include <stdio.h>

int main(int argc, char *argv[]) {
    if (argc > 1) {
        printf("Hallo %s!\n", argv[1]);
    } else {
        printf("Hallo Welt!\n");
    }
    return 0;
}
```

In diesem Programm wird zunächst getestet, ob die Anzahl der Parameter größer als $1$ ist. Ist dies der Fall, wird dieser erste Parameter ausgegeben.
### Ausführung
Das Programm kann wie folgt übersetzt und ausgeführt werden:

```{code-block} bash
gcc greet.c -o greet
./greet
# Ausgabe: Hallo Welt!

./greet Anna
# Ausgabe: Hallo Anna!
```

### Mehrere Parameter und Umwandlung in Zahlen

Alle Kommandozeilenargumente werden in `argv` als Zeichenketten
(`char *`) übergeben, selbst wenn sie wie Zahlen aussehen.
Um diese Werte in Ganzzahlen umzuwandeln, bietet die Standardbibliothek
Funktionen wie `atoi` (*ASCII to integer*) aus
`<stdlib.h>` an.

Das folgende Programm nimmt zwei Argumente entgegen: den Namen und das Alter
einer Person. Das Alter wird mit `atoi` von einem String in eine Zahl
umgewandelt.

```{code-block} c
#include <stdio.h>
#include <stdlib.h>   // für atoi

int main(int argc, char *argv[]) {
    if (argc > 2) {
        char *name = argv[1];
        int alter = atoi(argv[2]);
        printf("Hallo %s, du bist %d Jahre alt.\n",
                    name, alter);
    } else {
        printf("Bitte Name und Alter angeben.\n");
        printf("Beispiel: ./greet Anna 25\n");
    }
    return 0;
}
```

Das Kompilieren und die Ausführung des Programms sind im folgenden Beispiel dargestellt:

```{code-block} bash
gcc greet_age.c -o greet_age
./greet_age Anna 25
# Ausgabe: Hallo Anna, du bist 25 Jahre alt.

./greet_age
# Ausgabe: Bitte Name und Alter angeben.
```

Neben `atoi` existieren in der C-Standardbibliothek weitere
Funktionen zur Umwandlung von Zeichenketten in Zahlen. Sie befinden sich
in `<stdlib.h>` und können verwendet werden, wenn der Header eingefügt wird.
- `atof` – wandelt einen String in eine Fließkommazahl
  (`float`) um.
- `strtol` – wandelt einen String in eine Ganzzahl vom Typ
  `long` um und erlaubt eine genauere Fehlerkontrolle.
- `strtod` – wandelt einen String in eine Fließkommazahl
  (`double`) um, ebenfalls mit Fehlerkontrolle.

Am besten wird der Gebrauch durch einige Beispiele verdeutlicht:

```{code-block} c
#include <stdio.h>
#include <stdlib.h>   // für atof

int main(int argc, char *argv[]) {
    if (argc > 1) {
        double wert = atof(argv[1]);
        printf("Der Wert als Fließkommazahl: %.3f\n",
                wert);
    } else {
        printf("Bitte eine Zahl angeben.\n");
    }
    return 0;
}
```

Aufruf:

```{code-block} bash
./prog 3.14159
# Ausgabe: Der Wert als Fließkommazahl: 3.142
```

Das folgende Beispiel verwendet `strtol`:

```{code-block} c
#include <stdio.h>
#include <stdlib.h>

int main(int argc, char *argv[]) {
    if (argc > 1) {
        char *endptr;
        long wert = strtol(argv[1], &endptr, 10);
        if (*endptr == '\0') {
            printf("Die eingegebene Zahl: %ld\n", wert);
        } else {
            printf("Fehler: %s ist keine gueltige Ganzzahl.\n",
                   argv[1]);
        }
    }
    return 0;
}
```

Hier wird `endptr` verwendet, um zu prüfen, ob die gesamte Eingabe
eine Zahl war. Enthält die Eingabe ungültige Zeichen, zeigt `endptr`
auf den ersten ungültigen Teil. Ein Fehler oder ähnliches wird jedoch nicht geworfen.

Zum Abschluss ein Beispiel mit `strtod`:

```{code-block} c
#include <stdio.h>
#include <stdlib.h>

int main(int argc, char *argv[]) {
    if (argc > 1) {
        char *endptr;
        double wert = strtod(argv[1], &endptr);
        if (*endptr == '\0') {
            printf("Die eingegebene Zahl: %f\n", wert);
        } else {
            printf("Fehler: %s ist keine gueltige Fliesskommazahl.\n",
                   argv[1]);
        }
    }
    return 0;
}
```

Auch hier wird über `endptr` geprüft, ob die Eingabe vollständig eine gültige Zahl war.

## Dynamische Speicherverwaltung in C

Bisher haben wir Arrays mit fester Größe verwendet, deren Speicherplatz
beim Kompilieren festgelegt wird (statische Speicherallokation).
Manchmal kennt man die benötigte Größe jedoch erst während der Programmausführung
(z. B. beim Einlesen von Benutzereingaben oder Dateien).
Dafür bietet C die Möglichkeit, Speicher dynamisch im sogenannten
*Heap* anzufordern und wieder freizugeben.

### malloc und free

Die Funktion `malloc` (*memory allocation*) reserviert
einen bestimmten Speicherbereich im Heap. Sie gibt einen `void*`-Pointer
auf den Beginn des Speicherbereichs zurück, der anschließend auf den gewünschten
Typ umgewandelt (typecast) wird. Mit `free` wird der Speicher wieder freigegeben.

```{code-block} c
#include <stdio.h>
#include <stdlib.h>   // für malloc und free

int main(void) {
    int *array;
    int n = 5;

    // Speicher für 5 int-Werte reservieren
    array = (int*) malloc(n * sizeof(int));

    if (array == NULL) {
        printf("Speicher konnte nicht
        reserviert werden.\n");
        return 1;
    }

    // Array befüllen
    for (int i = 0; i < n; i++) {
        array[i] = i * i;
    }

    // Ausgabe
    for (int i = 0; i < n; i++) {
        printf("array[%d] = %d\n", i, array[i]);
    }

    // Speicher wieder freigeben
    free(array);

    return 0;
}
```

Wichtige Punkte:
- `malloc` benötigt die Anzahl der *Bytes*, die reserviert werden sollen.
  Deshalb multipliziert man die Anzahl der Elemente mit `sizeof(Typ)`.
- Bei Fehlern gibt `malloc` den Wert `NULL` zurück.
- Jeder mit `malloc` reservierte Speicher muss später mit `free`
  wieder freigegeben werden, sonst entsteht ein *Memory Leak*.

Die Funktion `calloc` (*contiguous allocation*) reserviert ebenfalls Speicher,
initialisiert diesen aber zusätzlich mit Nullen.

```{code-block} c
int *array = (int*) calloc(n, sizeof(int));
```

Dies ist besonders nützlich, wenn man sicherstellen möchte, dass der Speicher
nicht zufällige Werte enthält. Im Gegensatz zu malloc bekommt `calloc` zwei Parameter übergeben: Die Anzahl an Elementen, für die Speicher alloziert werden soll und die Größe eines Elements.

Mit `realloc` (*re-allocation*) kann ein zuvor reservierter Speicherbereich
auf eine neue Größe angepasst werden. Der Inhalt bleibt dabei soweit wie möglich erhalten.

```{code-block} c
array = (int*) realloc(array, 2 * n * sizeof(int));
```

Wenn die Vergrößerung fehlschlägt, gibt `realloc` `NULL` zurück.
In diesem Fall sollte man vorsichtig vorgehen, um den ursprünglichen Pointer nicht zu verlieren.

Sie sollten sich bewusst machen, dass C keine automatische Speicherverwaltung
wie moderne Sprachen (z. B. Java oder Python) besitzt. Wer Speicher mit
`malloc`/`calloc`/`realloc` reserviert, muss auch selbst
darauf achten, ihn mit `free` wieder freizugeben.
Diese Eigenverantwortung ist einerseits eine Quelle typischer Fehler,
andererseits aber auch der Grund für die hohe Effizienz von C.

## Mehrdimensionale Daten und Row-Major-Format

Viele Anwendungen, auch in diesem Kurs,  benötigen nicht nur eindimensionale, sondern auch
mehrdimensionale Datenstrukturen – etwa Matrizen oder Bilder.
In C werden solche Arrays standardmäßig im sogenannten
*Row-Major-Format* gespeichert.

Beim Row-Major-Format werden die Elemente einer zweidimensionalen Matrix
zeilenweise im Speicher abgelegt. Das bedeutet: Alle Elemente der ersten
Zeile liegen zusammenhängend im Speicher, dann folgen die Elemente der
zweiten Zeile usw.

```{code-block} c
int matrix[2][3] = {
    {1, 2, 3},
    {4, 5, 6}
};
```

Im Speicher liegt die Matrix so:

$$
1, \; 2, \; 3, \; 4, \; 5, \; 6
$$

Das Element `matrix[i][j]` entspricht intern:

$$
* (matrix[0] + i \times AnzahlSpalten + j)
$$

### Beispiel mit dynamischer Allokation
Mehrdimensionale Arrays lassen sich auch dynamisch mit `malloc`
reservieren. Hier ein Beispiel für eine $3 \times 4$-Matrix:

```{code-block} c
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    int rows = 3, cols = 4;
    int *matrix =
            (int*) malloc(rows * cols * sizeof(int));

    if (matrix == NULL) return 1;

    // Befüllen im Row-Major-Format
    for (int i = 0; i < rows; i++) {
        for (int j = 0; j < cols; j++) {
            matrix[i * cols + j] = i * cols + j;
        }
    }

    // Ausgabe
    for (int i = 0; i < rows; i++) {
        for (int j = 0; j < cols; j++) {
            printf("%2d ", matrix[i * cols + j]);
        }
        printf("\n");
    }

    free(matrix);
    return 0;
}
```

Im Beispiel mit der dynamischen $3 \times 4$-Matrix haben wir den Zugriff
auf das Element in Zeile `i` und Spalte `j` wie folgt
berechnet:

```{code-block} c
matrix[i * cols + j]
```

Der Grund ist das Row-Major-Format:
- Jede Zeile besteht aus `cols` Elementen.
- Um zur Zeile `i` zu gelangen, müssen daher zunächst
  `i * cols` Elemente übersprungen werden.
- Innerhalb dieser Zeile springt man dann `j` Elemente weiter.
- Insgesamt ergibt sich also der Index:
$$
  Index = i \times cols + j
  $$

### Veranschaulichung am Beispiel
Für eine Matrix mit `rows = 3` und `cols = 4` gilt:

$$
\begin{matrix}
(0,0) & (0,1) & (0,2) & (0,3) \\
(1,0) & (1,1) & (1,2) & (1,3) \\
(2,0) & (2,1) & (2,2) & (2,3)
\end{matrix}
$$

Die lineare Abbildung lautet:

$$
\begin{aligned}
(0,0) &\rightarrow 0 \\
(0,1) &\rightarrow 1 \\
(0,2) &\rightarrow 2 \\
(0,3) &\rightarrow 3 \\
(1,0) &\rightarrow 4 \quad (= 1 \times 4 + 0) \\
(1,1) &\rightarrow 5 \quad (= 1 \times 4 + 1) \\
&\;\;\vdots \\
(2,3) &\rightarrow 11 \quad (= 2 \times 4 + 3)
\end{aligned}
$$

## Dateiein- und -ausgabe in C

Neben der Ein- und Ausgabe über die Konsole können Programme in C auch
Dateien lesen und schreiben. Dazu stellt die Standardbibliothek
`<stdio.h>` spezielle Funktionen bereit. Die Arbeit mit Dateien
läuft in drei Schritten ab:

1. Öffnen der Datei mit `fopen`
2. Lesen oder Schreiben der Daten
3. Schließen der Datei mit `fclose`

### Dateien öffnen
Die Funktion `fopen` öffnet eine Datei und liefert ein
`FILE*`, einen Zeiger auf eine interne Struktur.
Der zweite Parameter legt den Modus fest:
- `r` – Datei zum Lesen öffnen (read)
- `w` – Datei zum Schreiben öffnen (write, vorhandene Datei wird überschrieben)
- `a` – Datei im Anfügemodus öffnen (append)
- `r+` – Datei zum Lesen und Schreiben öffnen

Das folgende Beispiel zeigt, wie man Daten in eine Datei schreibt!

```{code-block} c
#include <stdio.h>

int main(void) {
    FILE *fp = fopen("output.txt", "w");
    if (fp == NULL) {
        printf("Datei konnte nicht geöffnet werden.\n");
        return 1;
    }

    fprintf(fp, "Hallo Datei!\n");
    fprintf(fp, "Eine Zahl: %d\n", 42);

    fclose(fp);
    return 0;
}
```

Hierbei funktioniert `fprintf` ähnlich wie `printf`,
nur dass die Ausgabe nicht auf die Konsole, sondern in die Datei erfolgt.

Das folgende Beispiel zeigt, wie man Daten aus einer Datei liest.

```{code-block} c
#include <stdio.h>

int main(void) {
    FILE *fp = fopen("output.txt", "r");
    if (fp == NULL) {
        printf("Datei konnte nicht geöffnet werden.\n");
        return 1;
    }

    char buffer[100];
    while (fgets(buffer, sizeof(buffer), fp) != NULL) {
        printf("Gelesen: %s", buffer);
    }

    fclose(fp);
    return 0;
}
```

`fgets` liest eine Zeile aus der Datei in den Puffer `buffer`.
Das Einlesen endet entweder bei einem Zeilenumbruch, beim Erreichen des Puffers
oder am Dateiende.

### Zeilen- und Texteingabe/-ausgabe

Neben `printf` und `fprintf` existieren weitere Funktionen,
um Text zeilenweise oder wortweise einzulesen bzw. auszugeben.

`scanf` liest formatierte Eingaben von der Konsole (Standard-Eingabe).
Sie funktioniert ähnlich wie `printf`, nur umgekehrt: Statt Werte
auszugeben, werden sie eingelesen.

```{code-block} c
int zahl;
scanf("%d", &zahl);
printf("Eingegebene Zahl: %d\n", zahl);
```

Wichtig: Da `scanf` die eingelesenen Werte in Variablen schreibt,
muss man die Adresse mit `&` übergeben.

`fscanf` ist die Datei-Variante von `scanf`. Sie liest nicht
von der Konsole, sondern aus einer Datei.

```{code-block} c
FILE *fp = fopen("daten.txt", "r");
int x;
fscanf(fp, "%d", &x);
fclose(fp);
```

`gets` liest eine ganze Zeile von der Konsole ein, `puts` gibt
einen String aus. Beispiel:

```{code-block} c
char name[50];
gets(name);
puts(name);
```

**Wichtiger Hinweis:** `gets` ist unsicher, da es keine
Längenprüfung vornimmt und leicht zu Pufferüberläufen führen kann.
In modernen C-Standards (C11) ist `gets` daher entfernt worden.
Empfohlen ist `fgets`.
`fgets` und `fputs`:
Diese Funktionen sind die sichere Variante zum Arbeiten mit Strings.

```{code-block} c
char buffer[100];

// Lesen einer Zeile von stdin (Konsole)
fgets(buffer, sizeof(buffer), stdin);

// Schreiben in eine Datei
FILE *fp = fopen("out.txt", "w");
fputs(buffer, fp);
fclose(fp);
```

`fgets` liest maximal `sizeof(buffer)-1` Zeichen ein und
fügt automatisch ein Nullbyte `'\0'` am Ende ein.
`fputs` gibt einen String ohne zusätzliche Formatierung aus.

## Fehlerbehandlung in C

Ein zentrales Thema beim Programmieren ist die *Behandlung von Fehlern*.
Während Sprachen wie Java oder Python Mechanismen wie *Exceptions* bereitstellen,
erfolgt die Fehlerbehandlung in C auf einfachere, aber dafür sehr explizite Weise.
Der Programmierer ist dafür verantwortlich, mögliche Fehlerfälle zu erkennen und
angemessen darauf zu reagieren.

### Rückgabewerte als Fehlerindikatoren
Die häufigste Form der Fehlerbehandlung in C sind *besondere Rückgabewerte*.
Viele Funktionen der Standardbibliothek geben bei Erfolg einen  *normalen* Wert zurück,
bei einem Fehler jedoch einen speziellen Kennwert, der eindeutig als Fehler zu interpretieren ist.

- `malloc()` gibt bei Erfolg einen gültigen Zeiger auf den allozierten Speicher zurück,
  im Fehlerfall jedoch den Wert `NULL`.
- `fopen()` liefert einen Dateizeiger zurück, im Fehlerfall ebenfalls `NULL`.
- Systemfunktionen wie `read()` oder `write()` liefern bei Erfolg die Anzahl
  der verarbeiteten Bytes, bei einem Fehler den Wert `-1`.

Die korrekte Verwendung dieser Funktionen erfordert daher stets eine Überprüfung des Rückgabewerts:

```{code-block} c
FILE *f = fopen("daten.txt", "r");
if (f == NULL) {
    // Fehlerbehandlung
}
```

### Die globale Variable `errno`
Zusätzlich zu den Rückgabewerten setzen viele Funktionen im Fehlerfall
die *globale Variable* `errno`, die im Header `<errno.h>` deklariert ist.
Sie enthält eine Fehlernummer, die angibt, warum die Funktion fehlgeschlagen ist.

Beispiele für Fehlernummern sind:
- `ENOENT` – Datei oder Verzeichnis existiert nicht
- `ENOMEM` – nicht genügend Speicher verfügbar
- `EACCES` – Zugriff verweigert

Die Fehlernummer lässt sich mit `strerror(errno)` in einen menschenlesbaren Text
übersetzen oder direkt mit `perror()` ausgeben:

```{code-block} c
#include <stdio.h>
#include <errno.h>
#include <string.h>

FILE *f = fopen("nichtda.txt", "r");
if (f == NULL) {
    printf("Fehler: %s\n", strerror(errno));
    // oder einfacher:
    perror("fopen");
}
```

### Eigene Fehlercodes
In selbst geschriebenen Funktionen ist es üblich, *Fehlercodes zu definieren*
und über Rückgabewerte weiterzugeben. Eine verbreitete Konvention ist:

- Rückgabewert `0` $\rightarrow$ Erfolg
- Rückgabewert `-1` oder ein positiver Wert $\rightarrow$ Fehler

```{code-block} c
int lade_datei(const char *pfad) {
    FILE *f = fopen(pfad, "r");
    if (f == NULL) return -1;  // Fehler
    // ... Datei verarbeiten ...
    fclose(f);
    return 0; // Erfolg
}
```

Manche Fehler lassen sich nicht sinnvoll behandeln.
In solchen Fällen ist es üblich, das Programm mit einem Fehlercode zu beenden:

- `exit(EXIT_FAILURE);` beendet das Programm geordnet mit Rückgabewert `1`.
- `abort();` beendet das Programm sofort und erzeugt ein Core-Dump
  (nützlich für das Debugging).

```{code-block} c
int *array = malloc(1000000000 * sizeof(int));
if (array == NULL) {
    fprintf(stderr, "Speicher konnte nicht alloziert werden!\n");
    exit(EXIT_FAILURE);
}
```

Im Gegensatz zu Sprachen mit Exceptions gibt es in C also
*keinen zentralen Mechanismus zum Abfangen von Fehlern*.
Alle Fehlerprüfungen müssen explizit durch den Programmierer erfolgen.
Dies wirkt zunächst mühsam, führt aber zu einer sehr bewussten Umgang mit
Fehlern.

## Arbeiten mit Bibliotheken und Linken

Beim Compilieren von C-Programmen haben wir bisher Quelltextdateien direkt
in ausführbare Programme übersetzt. In der Praxis wird Software jedoch aus
vielen Modulen zusammengesetzt, die häufig in Bibliotheken organisiert sind.
Der Vorgang, bei dem der Compiler die einzelnen Teile zusammenfügt, wird
*Linken* genannt.

### Kompilieren und Linken
Ein einfaches C-Programm kann direkt in einem Schritt übersetzt werden:

```{code-block} bash
gcc main.c -o main
```

Besteht das Programm jedoch aus mehreren Dateien, so werden diese zunächst
übersetzt (*compilieren*) und anschließend verbunden (*linken*).

```{code-block} bash
# Schritt 1: Übersetzen in Objektdateien (.o)
gcc -c main.c -o main.o
gcc -c util.c -o util.o

# Schritt 2: Linken zur ausführbaren Datei
gcc main.o util.o -o programm
```

### Einbinden externer Bibliotheken
Beim Verwenden von Bibliotheken unterscheidet man:
- **Header-Dateien** (`.h`). Diese enthalten Funktionsdeklarationen
  (werden mit `#include` eingebunden).
- **Bibliotheksdateien** (`.a`, `.so`):  enthalten
  die eigentlichen Implementierungen und werden beim Linken angegeben.

Beispiel: Verwendung der Mathematikbibliothek `libm`.

```{code-block} c
#include <stdio.h>
#include <math.h>

int main(void) {
    double x = 2.0;
    printf("Wurzel von %.1f ist %.2f\n", x, sqrt(x));
    return 0;
}
```

Kompilieren mit Linken der Mathematikbibliothek:

```{code-block} bash
gcc main.c -o main -lm
```

Der Schalter `-lm` bindet `libm` ein (Mathematikbibliothek).

### Arten von Bibliotheken
Es gibt zwei Hauptarten von Bibliotheken:
- **Statische Bibliotheken** (`.a`-Dateien)
  Der Code der Bibliothek wird direkt in das ausführbare Programm kopiert.
  Vorteil: Das Programm ist unabhängig von externen Dateien.
  Nachteil: Größere Dateigröße, erneutes Linken nötig bei Updates.
- **Dynamische Bibliotheken** (`.so` unter Linux,
  `.dll` unter Windows)
  Die Bibliothek wird beim Programmstart dynamisch geladen.
  Vorteil: Mehrere Programme können dieselbe Bibliothek teilen.
  Nachteil: Das Programm benötigt die Bibliothek zur Laufzeit.


[^1]: Wenn Sie C++ beherrschen, können Sie die meisten Aufgaben auch in C++ lösen, achten Sie nur gerade bei MPI auf die benötigten Zeiger
[^2]: Wenn Sie in der Jupyter-Umgebung des Lehrstuhls arbeiten, wird keine `main`-Funktion benötigt, im Gegenteil: sie wird nicht unterstützt. Dies kommt daher, dass in der Umgebung `cling` verwendet wird, ein Interpreter, welcher selbst die `main`-Funktion definiert.
[^3]: Unsere C++ Notebooks verwenden Intern Cing, was nicht nur durch Zufall so ähnlich klingt. Cling ist ein interaktiver C++-Interpreter, der auf der Compiler-Infrastruktur von Clang und LLVM aufbaut.