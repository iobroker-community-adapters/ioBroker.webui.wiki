Here we describe what is possible with webui Bindings

This is the dialog to edit bindings:

<img width="713" alt="image" src="https://github.com/iobroker-community-adapters/ioBroker.webui/assets/364896/dcc70d64-6c2d-4abd-9185-f8a98fd9fdf9">

If they are very simple, like only assigning the direct value, they are stored in a simplified way in the markup, if they get complexer, they are stored as JSON serialized objects.

# Properties of the Bindings:

## objects

Here you could supply a list of objects you'd like to bind to. If you use more then one object in your binding, they need to be seperated via a semicolon(;).
You could assign a name to your object, with wich you can access it later in the expression or the converter, this is done via prepending the object with the name followed a doublepoint(:). If you don't supply a name, you can still access the object in the expression via __0,__1 where the number is the index starting by 0

