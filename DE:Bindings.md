Hier beschreiben wir, was mit den WebUI-Bindungen möglich ist.

Dies ist der Dialog zum Bearbeiten von Bindungen:

<img width="713" alt="image" src="https://github.com/iobroker-community-adapters/ioBroker.webui/assets/364896/dcc70d64-6c2d-4abd-9185-f8a98fd9fdf9">

Wenn sie sehr einfach sind, wie zum Beispiel das Zuweisen des direkten Werts, werden sie auf vereinfachte Weise im Markup gespeichert. Werden sie komplexer, werden sie als JSON-serialisierte Objekte gespeichert.

# Eigenschaften der Bindungen:

## Objekte

Hier können Sie eine Liste von Objekten angeben, die Sie binden möchten. Wenn Sie mehr als ein Objekt in Ihrer Bindung verwenden, müssen sie durch ein Semikolon (;) getrennt werden.
Sie können Ihrem Objekt einen Namen zuweisen, mit dem Sie später darauf in der Ausdrucksweise oder im Konverter zugreifen können. Dies erfolgt durch Hinzufügen des Namens gefolgt von einem Doppelpunkt (:). Wenn Sie keinen Namen angeben, können Sie trotzdem auf das Objekt in der Ausdrucksweise über __0,__1 zugreifen, wobei die Zahl der Index ist und bei 0 beginnt.

Auch kann man innerhalb der Binding Variable auf eine andere Variable zugreifen indem man sie in "{}" einbettet. Dadurch kann man sich indirekt die Variable zusammenbauen.

