Die C++ Konfugration kann direkt in einer C++ Datei als kommentar geschrieben werden. Dies erspart eine aufwendige Erstellung zusätzlicher Dateien. Die Test-Konfiguration wird mit **[CONFIG]** eingeleitet und mit **;EOF** beendet. In ihr können sowohl die einzelnen Testfälle (also die Testeingabe) erstellt werden, als auch weitere Einstellungen zum Test, bzw. Vergleich der Ausgaben getätigt werden. In der folgenden Beschreibung werden mit einem kleinen x beliebige Werte beschrieben. Die Angaben nach dem = geben die Default-Werte an, wobei alle binären Einstellungen mit einem True aktiviert werden können.

* Allgemeine Einstellungen:
    * `SUBMISSION_FILENAME`_ =
    * `ALLOW_LIBRARIES`_ =
    * `FORBID_LOOPS`_ = FALSE
* Testfälle / Eingabe:
    * `TEST_CASE_x`_ =
    * `INPUT_DELAY`_ = 0.01
* Vergleich der Ausgabe:
    * `HIDE_INPUT`_ = FALSE
    * `REPLACE`_ =
    * `COMPARE_WHITESPACES`_ = FALSE
    * `COMPARE_CASE_INSENSITIVE`_ = FALSE
    * `COMPARE_ONLY_NUMBERS`_ = FALSE
    * `SKIP_FIRST_LINES`_ = FALSE
    * `SKIP_LINES`_ = FALSE
    * `SKIP_WORDS`_ = FALSE
    * `SKIP_CHARS`_ = FALSE
    * `RANDOM_LINE_ORDER`_ = FALSE
    * `RANDOM_WORD_ORDER`_ = FALSE
    * `RANDOM_CHAR_ORDER`_ = FALSE
    * `COMPARE_LINE_BY_LINE`_ = FALSE
    * `COMPARE_WORD_BY_WORD`_ = FALSE


Detaillierte Beschreibung der Konfigurationen
=============================================

SUBMISSION_FILENAME
------------------------

Per Default kann der Dateiname der abzugebenden Datei beliebig sein. Dies ist nur möglich, wenn genau eine Datei abgegeben wird. Sollen mehrere Dateien abgegeben werden, oder allgemein der Dateiname vorgegeben werden, kann dieser hier definiert werden. Die Angabe muss exakt der geforderten Datei, inkl. Dateiendung entsprechen.


FORBID_LOOPS
------------------------

Sollen Aufgaben rekursiv gelöst werden, so kann mit *FORBID_LOOPS = TRUE* die Abgabe auf Schleifen durchsucht werden. Wird eine While- oder For-Schleife gefunden, wird der Test als FAIL bewertet und entsprechendes Feedback gegeben.


ALLOW_LIBRARIES
------------------------

Per Default sind in der Abgabe nur Bibliotheken erlaubt, welche ebenfalls in der Beispielvorlage vorkommen. Dies dient zum einen der Sicherheit der Testmaschine und verhindert nicht kontrolliertbaren Code. Wird in der Abgabe eine Bibliothek gefunden, welche nicht in der Beispielvorlage vorkommt, so wird ein entsprechendes Feedback gegeben, in welchem die in der Vorlage vorkommenden Bibliotheken, als erlaubte Bibliotheken, aufgezählt werden. Optionale Bibliotheken können so bereits in der Vorlage definiert werden und werden somit ggf. im Feedback angezeigt, oder aber durch *ALLOW_LIBRARIES = x* geduldet werden. Solche Bibliotheken werden erlaubt, nicht jedoch im Feedback angezeigt. Dies ermöglicht zusätzliche, geduldete Lösungswege.


TEST_CASE_x
------------------------

Als Test-Case wird der Input für die Programmausführung beschrieben. Jeder einzelne Test-Case startet das Programm erneut mit den gegebenen Werten, sowohl als Parameter, als auch als Terminalinput. Im folgenden wird als Beispiel eine Musterlösung einer möglichen Aufgabe gezeigt. Die Aufgabenstellung lautet:

..

    | Schreiben Sie ein Programm, welches zu einer eingegebenen Dezimalzahl (max 512) deren Binärdarstellung berechnet. Beispiel:
    	| 	Eingabe: 11
    	| 	Ausgabe: 10011


Es soll eine eingegebene Dezimalzahl in eine Binärzahl umgewandelt werden. Der Testcase gibt die jeweilige Eingabe vor.

.. code-block:: cpp

    // [CONFIG]
    // TEST_CASE_1 = 1
    // TEST_CASE_2 = 13
    // TEST_CASE_3 = $RANDOM(1,128)
    // TEST_CASE_4 = $RANDOM(128,256)
    // ;EOF
    
    #include <iostream>
    using namespace std;
    int main(){
      int zahl, bin=0, anz_stellen=1;
      cin >> zahl;
      while (zahl){
        if (zahl%2==1)
          bin += anz_stellen;
        anz_stellen*=10;
        zahl/=2;
      }
      cout << bin << endl;
      return 0;
    }


Es können beliebige viele Testfälle, durch **TEST_CASE_** und weiteren, unterschiedlichen Zeichen, erstellt werden. In jedem Testfall können beliebige Texte übergeben werden. Einzig das Zeichen **$** hat eine gesonderte Bedeutung und darf nicht verwendet werden. Es wird verwendet um Anweisungen einzuleiten, welche einen Text ersetzen. Folgende Anweisungen sind möglich:

* Mit **$RANDOM(x,x)**, bzw. **$x*RANDOM(x,x)** können Zufallszahlszahlen erzeugt werden. Der Befehl erwartet innerhalb der Klammern einen Minimal- und einen Maximalwert der zu generierenden Zufallszahl. Neben ganzen Zahlen können auch Kommazahlen eingetragen  und generiert werden. Sollen mehrere Zufallszahlen mit gleichen Parametern generiert werden, so kann durch eine Wiederholungsangabe, direkt nach dem **$** und ein anschließedem * als Multiplikationssymbol, die Anzahl der zu generierenden Zahlen vorgegeben werden.
* Mit **$CHOICE(x,x)** und **$x*CHOICE(x,x)** kann zufällig eine Wahl von vorgegebenen Parametern getroffen werden. Der Befehl erwartet beliebig viele, durch Komma getrennte Parameter/Strings. Anführungszeichen werden dabei ignoriert.  Sollen mehrere Strings hintereinander gewählt werden, so kann dies durch eine vorherige Anzahl definiert werden. Dies geschieht i n der Form . Die Wahl geschieht dabei "mit zurücklegen".



INPUT_DELAY
------------------------

Alle Eingaben erfolgen sowohl als Parameter, als auch im Terminal. 

HIDE_INPUT
------------------------

REPLACE
------------------------

Wenn Zeichen miteinander verglichen werden sollen, aber dennoch Ausnahmen erlaubt sein sollen, können vor dem eigentlichen Vergleich Teile der Strings ersetzt werden. Dies kann z.B. für Synonyme Wörter oder Zeichen, zwie ae und ä geschehen. Außerdem können Teilstrings mit leeren Strings ersetzt werden, um so einzelne Teile zu ignorieren. Dies ist besonders bei Satzzeichen sinnvoll, da unter anderem in Textaufgaben bereits ein einzelner, optionaler Punkt am Ende des Satzes zu einer nicht gelösten Aufgabe führen würde. Wird im Web-Server anschließend die Musterausgabe und die vom
Studierenden erzeugte Ausgabe als Feedback gleichzeitig dargestellt, kann dennoch der einzelne Punkt übersehen werden und sorgt somit für Verwirrung. Auch Zeichen wie „`“ und „‘“ können schwer unterschieden werden.


COMPARE_WHITESPACES
------------------------

Soll die Ausgabe Zeilengenau, bzw. inklusive aller unsichtbarer Zeichen miteinander verglichen werden, kann das Entfernen der unsichtbaren Zeichen übergangen werden. Dies betrifft allerdings nur eine Teilmenge der unsichtbaren Zeichen. Tabulatoren werden z.B. durch Leerzeichen ersetzt. Unsichtbare Zeichen am Anfang und am Ende der Ausgabe werden immer entfernt, da diese im Feedback nicht erkannt werden können.


COMPARE_CASE_INSENSITIVE
------------------------

Bei vielen Aufgaben hat die Groß-/Kleinschreibung keine Relevanz. Um unbedeutenden Fehlern durch kleine Unterschiede im Vergleich vorzubeugen, kann der Vergleich dieser deaktiviert werden.


COMPARE_ONLY_NUMBERS
------------------------

Manchmal wird in der Ausgabe, wie im gezeigten Beispiel, nur eine Folge von Zahlen verlangt. Um zusätzliche Zeichen zu ignorieren, können nur Zahlen miteinander verglichen. Dies bedeutet, es werden intern alle Zeichen, außer den Zeichen „-0123456789”, vor dem Vergleich aus Muster- und Kontrollstring entfernt.


SKIP_FIRST_LINES
------------------------

Es werden so lange die Zeilen der abgegebenen Lösung übersprungen, bis eine Zeile der Musterlösung entspricht. Alle folgenden Zeilen müssen ebenfalls der Musterlösung entsprechen. Es soll dazu dienen, optionale Ausgaben, wie
Aufforderungen zu Eingaben oder Debug-Ausgaben vor dem eigentlichen Ergebnis zu erlauben.

SKIP_LINES
------------------------

Es werden alle Zeilen, welche nicht der Musterlösung entsprechen, übersprungen. Es müssen selbstverständlich dennoch alle Zeilen der Musterlösung auch in der zu testenden Ausgabe vorkommen.

SKIP_WORDS
------------------------

Genauso wie Zeilen können auch Wörter übersprungen werden. Wurden die Zeilen gruppiert (auch durch Überspringen der Zeilen oder einer beliebigen Reihenfolge), so können die Wörter nur innerhalb der Zeile übersprungen werden. Wurde dann ein Wort der Musterlösung am Ende der Zeile der Testausgabe nicht gefunden, so wird der Vergleich als fehlgeschlagen bewertet.

SKIP_CHARS
------------------------

Zeichen können beim Vergleichen auch einzeln übersprungen werden. Dies sollte ohne eine Zeilen-, oder Wortgruppierung mit Bedacht geschehen, da sonst das kritisierte Verhalten einer zufälligen Zuordnung auftreten kann. Bei einer Wortgruppierung werden hingegen nur Zeichen innerhalb eines Wortes übersprungen. Kommt das gesuchte Zeichen innerhalb eines Wortes nicht vor, so wird der Vergleich als fehlgeschlagen bewertet. Gleiches gilt bei einer zeilenweisen (und keiner wortweisen) Gruppierung.

RANDOM_LINE_ORDER
------------------------

Die Zeilen können in beliebiger Reihenfolge ausgegeben werden.

RANDOM_WORD_ORDER
------------------------

Auch die Reihenfolge der Wörter kann beliebig sein. Sind die Zeilen gruppiert, so müssen diese dennoch der jeweiligen Zeile entsprechen. Ohne Gruppierung der Zeilen können die Wörter auch beliebigen anderen Zeilen zugeordnet werden.

RANDOM_CHAR_ORDER
------------------------

Die Reihenfolge der Zeichen kann hier ebenfalls beliebig sein.

COMPARE_LINE_BY_LINE
------------------------

Ehemals: "group_lines"
Wenn Zeilen übersprungen werden sollen, oder die Reihenfolge dieser keine beliebig sein darf, werden die Zeilen für den Vergleich intern zunächst gruppiert und einzeln verglichen. Dies kann hiermit auch bei fest vorgegebener Reihenfolge und Anordnung geschehen. Folgende Optionen, die die Wörter oder Zeichen Betreffen, werden dann jeweils nur innerhalb der Zeilen angewandt.

COMPARE_WORD_BY_WORD
------------------------

Ehemals: " group_words"
Werden Wörter gruppiert, so werden folgende Zeichenoptionen nur den entsprechenden Wörtern zugeordnet. Die Gruppierung ist, wie bei Zeilen, beim Überspringen von Wörtern, oder bei zufälliger Reihenfolge von Wörtern, automatisch aktiv.




