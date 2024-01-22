# In Bearbeitung

Zum Schreiben von Datenpunkten im ioBroker nutzt webui sogenannte two way binding.
Beim two way Binding, kann man auch an mehrere Objekte Binden, aber beim schreiben wird bei multi Bindings aber immer in das erste Objekt geschrieben.

Zieht man einen ioBroker-Datenpunkt aus dem Objektbaum auf einen Screen wird standardmässig ein Inputfeld mit einem two way Binding angelegt.  Beispiel:


<img width="512" alt="twoway_binding_standard" src="https://github.com/iobroker-community-adapters/ioBroker.webui/assets/1595204/db1a2735-036d-43f6-b210-33f4de4b5251">

Bindings werden per default als String behandelt. Handelt es sich beim entsprechenden ioBroker Datenpunkt um eine Zahl (number), so erscheint bei einer Eingabe in dieses Inputfeld eine Meldung im ioBroker Log:

<img width="512" alt="iobroker_meldung" src="https://github.com/iobroker-community-adapters/ioBroker.webui/assets/1595204/39b541ec-9cfe-4ebf-9f29-39024dd026ae">

webui bzw. der ioBroker Webserver versucht eine String-Variable in Datenpunkt vom Typ Zahl zu schreiben.  
Solange es sich beim Inhalt um eine Zahl handelt, wandelt ioBroker automatisch den String in eine Zahl und alles funktioniert.
Besser ist es jedoch, wenn man in webui den Typ des Datenpunktes angibt:  


<img width="512" alt="type" src="https://github.com/iobroker-community-adapters/ioBroker.webui/assets/1595204/80ad2c94-2842-4ead-abcf-02cee3d8813b">

Hier also den Typ "number" auswählen. Danach gibt es auch keine Meldung mehr im ioBroker Log

Außerdem hat man den weiteren Vorteil das wenn man eine Formula angelegt hat wie zb. 

![grafik](https://github.com/iobroker-community-adapters/ioBroker.webui/assets/12223261/0dc30e7e-db50-4b5c-a245-4f73f5adee5a)

Dann wird nur der Zahlenwert übertragen. Wie in diesem fall das °C wird nicht mitgeschrieben. Dies Funktioniert aber auch nur, wenn die Eingabe als Zahl interpretierbar ist.

Für komplexere Funktionen gibt es noch "formula write back", in dieses Feld könnt Ihr eine Expression eingeben, wie mit dem Wert beim zurückschreiben Verfahren wird, bspw:

     value / 10

würde immer den eingegebenen wert durch 10 teilen. 

