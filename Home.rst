`OpenSubmit <https://github.com/troeger/opensubmit>`_ besteht aus zwei Teilen: dem Webinterface und der Testmaschine. Beide Teile können unabhängig voneinander arbeiten.

Dieser OpenSubmit-Fork behandelt ausschließlich die Testmaschine, welche für die Module "Grundlagen der Informatik I und II" der "TU Chemnitz" angepasst und erweitert wurde. Ziel war die Bedienung und Weiterentwicklung der Testmaschine zu vereinfachen. Die Unterschiede zum Hauptprojekt können wie folgt zusammengefasst werden:

* Die Dokumentation wurde in deutscher Sprache verfasst.
* Projektdateien, welche nicht die Testmaschine betreffen, wurden entfernt.
* Die Testmaschine wurde u.a. um folgende Funktionen erweitert:
    * Automatischer Vergleich von C++ Programmen mit einer Mustervorlage
    * Erleichterte Bedienung des lokalen Tests
    * Sicherheitsfeatures: u.a. die Möglichkeit der Programmausführung mit einem eingeschränktem Nutzerprofil




Konzept des Vergleichstests
---------------------------

    „Das automatisierte Testen wird in OpenSubmit von einem Python 3-Skript durchgeführt, welches für jede Aufgabe neu erstellt werden muss. Was dieses Skript tut, ist Ihnen überlassen - am Ende benötigt OpenSubmit nur einen Hinweis auf das Ergebnis. Allgemeine Aufgaben wie das Kompilieren und Ausführen von Code werden von Hilfsfunktionen unterstützt, die Sie in diesem Skript verwenden können.“ [#FN1]_


Das Python-Skript gibt dem Anwender in der Testerstellung also viel Freiheit, aber ggf. auch viel Arbeit. Gerade für den Einstieg in OpenSubmit und den Aufbau erster Aufgaben kann dies eine große Hürde darstellen. Deshalb wurde, um das Erstellen von C++ Aufgaben zu vereinfachen und zu beschleunigen, ein einzelnes und universell einsetzbares Validator-Skript geschrieben und in OpenSubmit-Exec integriert. Dieses kann den von Studierenden abgegebenen C++ Code mit einer Vorlage vergleichen. Eine Aufgabe kann somit ohne spezifischem Python-Skript erstellt werden. Gerade für Tutoren ohne Python-Kenntnisse wird dadurch die Aufgabenerstellung stark erleichtert. Die Option der spezifische Aufgabenerstellung mit Validatorskript bleibt aber weiterhin gegeben.

Die Testkonfiguration wird direkt im Programmcode der C++ Beispieldatei definiert. Dies erfolgt innerhalb eines zusammenhängenden Kommentars, in welchem durch die fest definierten Kommandos „[CONFIG]” und „;EOF” die gesamte Testkonfiguration geschrieben wird. So wird das Anlegen unnötig vieler Dateien verhindert und die Musterlösung kann weiterhin auch eigenständig kompiliert und ausgeführt werden.

Ein Beispiel einer Vorlage könnte bei einer Aufgabe „dec_to_bin“ in C++ wie folgt aussehen:

.. code-block:: c++

    // [CONFIG]
    // TEST_CASE_1 = 2
    // TEST_CASE_2 = 12
    // TEST_CASE_3 = $RANDOM(0,1024)
    // ;EOF
    #include <iostream>
    
    int main(){
        int d,t = 1;
        long b = 0;
        std::cin >> d;
        while(d){
            b = b + d%2*t;
            t = t * 10;
            d = d / 2;
        }
        std::cout << b;
        return 0;
    }



Quellen
^^^^^^^^^
.. [#FN1] http://docs.open-submit.org/en/latest/teacher.html#automated-testing-of-submissions

