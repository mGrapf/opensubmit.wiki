Diese Seite befindet sich noch im Aufbau

Virtual Env
-------------

Da Standardmäßig alle Python-Module in die allgemeine Systemumgebung installiert werden, empfielt es sich virtualenv zu nutzen. Dieses kann in separaten Verzeichnissen voneinander isolierte Python-Umgebungen erzeugen um Versionskonflikte mit anderen Programmen zu verhindern. Gerade um OpenSubmit-GI zu testen empfielt sich diese Vorgehensweise, da das Validatorprogramm aus kompatibilitätsgründen den gleichen Namen wie die offizielle OpenSubmit-Version hat.

Die Anleitung beschreibt die Installation auf einem Debian-/Ubuntusystem im Heimatverzeichnis unter ".opensubmit". Die Installationsumgebung kann selbstverständlich auch an anderen Orten erstellt werden.

.. code-block:: sh

    # notwendige Packete installieren
    sudo apt-get install python3-pip python3-venv

    # virtualenv-Pfad erzeugen
    python3 -m venv ~/.opensubmit
    
    # virtualenv aktivieren
    source ~/.opensubmit/bin/activate

    # opensubmit installieren
    pip3 install 01_install/*.whl

    # virtualenv wieder deaktivieren
    deactivate

Der OpenSubmit-Validator ist nun installiert. Um ihn aufzurufen muss wieder die virtuelle Umgebung wieder aktiviert werden. Alternativ gibt es volgende Möglichkeiten:

.. code-block:: sh

    # Variante 1: Programm mit vollständigem Pfad aufrufen
    ~/.opensubmit/bin/opensubmit-exe
    
    # Variante 2: Verzeichnis in PATH eintragen.
    # (Gilt nur für die aktuelle Sitzung)
    PATH=~/.opensubmit/bin/:$PATH
    opensubmit-exec
    
    # Vairante 3: Programmverzeichnis verknüpfen
    ln -s ~/.opensubmit/bin/opensubmit-exec ~/.local/bin
    opensubmit-exec

