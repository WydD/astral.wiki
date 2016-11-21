# The basis
The handler is the component that is at the output of an Astral query. It can be a printer, or a notifier, or any behaviour related to the user use-case.

The method to declare a new handler is similar to the source. When the component and its factory are declared inside OSGi (automatically with iPojo), Astral can now build new instances with the declared properties using the [query parser](XMLSyntax.md).

# The interface
Each handler must implement the interface [Handler](http://code.google.com/p/astral/source/browse/trunk/api/src/main/java/fr/lig/sigma/astral/handler/Handler.java). In order to quickly build handlers, an abstract utility class [`AbstractHandler<? extends Entity>`](http://code.google.com/p/astral/source/browse/trunk/api/src/main/java/fr/lig/sigma/astral/handler/AbstractHandler.java) has been created.

# Code sample
A simple example with a stream
```
@Component
@Provides
public class MyHandler extends AbstractHandler<Stream> {
    /**
     * Optional: indicates the attribute requirements. Will be checked at initialization
     */
    @ServiceProperty
    private String[] requirements = new String[] {"attr1", "attr2"};
 
    @Override
    public void processEvent(Batch b) {
        // Do something with the entity `in`!
        // As a recall batch b represents the time (a timestamp and a batch identifier)
    }
}
```

The Astral framework will call `processEvent` each time the input entity is updated. Therefore, treat each event at a time. The batch indicator is there to show you the current time.
## Get data from stream
Here is the simple code that fetches all the data from a stream until the current batch.
```
    while (in.hasNext(b)) { 
        Tuple t = in.pop();
        // Hey do something with the tuple !
    }
```
## Get data from a relation
Here an even simplier code that fetches all the data from a relation at the current batch.
```
    TupleSet ts = in.getContent(b);
    for(Tuple t : ts) {
        // Hey do something with the tuple !
    }
```
