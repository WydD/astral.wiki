# The basis
A source in an Astral system is a wrapper that converts any data in the Astral domain (i.e. Streams, Relations, Tuples and TupleSets). The implementation of such wrapper is done via an [iPojo](http://felix.apache.org/site/apache-felix-ipojo.html) component that must provide the interface Source. When the component and its factory are declared inside OSGi (automatically with iPojo), Astral can now build new instances with the declared properties using the [query parser](XMLSyntax.md).

All sources are managed by the [SourceManager](https://github.com/WydD/astral/tree/master/api/src/main/java/fr/lig/sigma/astral/source/SourceManager.java) (available inside the [AstralCore](https://github.com/WydD/astral/tree/master/api/src/main/java/fr/lig/sigma/astral/AstralCore.java)). You can declare them manually, typically when you make a java object by hand without iPojo.

# The interface
A source is valid as long as it implements the interface [fr.lig.sigma.astral.source.Source](https://github.com/WydD/astral/tree/master/api/src/main/java/fr/lig/sigma/astral/source/Source.java), and an entity interface ([fr.lig.sigma.astral.common.structure.Stream](https://github.com/WydD/astral/tree/master/api/src/main/java/fr/lig/sigma/astral/common/structure/Stream.java) or [Relation](https://github.com/WydD/astral/tree/master/api/src/main/java/fr/lig/sigma/astral/common/structure/Relation.java)). The only difference with an entity lies in the fact that it has an explicit firstSchedule. This method is called when the query runtime has been launched and therefore the source can now accept tuples.

In order to work with the built-in query builder, a property schema (String[.md](.md)) and a property entityname (String) must be declared.

# Code sample
## Stream
Let's examine a typical source skeleton. In order to create the structure of the corresponding entity, you have to use [fr.lig.sigma.astral.common.structure.containers.RelationContainer](https://github.com/WydD/astral/tree/master/api/src/main/java/fr/lig/sigma/astral/common/structure/containers/RelationContainer.java) or [fr.lig.sigma.astral.common.structure.containers.StreamContainer](https://github.com/WydD/astral/tree/master/api/src/main/java/fr/lig/sigma/astral/common/structure/containers/StreamContainer.java). This container will be configured and filled with the correct entity structure by the Astral builder.
```java
import fr.lig.sigma.astral.common.Tuple;
import fr.lig.sigma.astral.common.structure.containers.StreamContainer;
import fr.lig.sigma.astral.source.Source;
import org.apache.felix.ipojo.annotations.*;
 
import java.util.*;
 
/**
 * A new source !
 */
@Component
@Provides(specifications = Source.class)
public class MySource extends StreamContainer implements Source {
    /**
     * Internal physical identifier
     */
    private long phyId = 0;
 
    /**
     * Astral properties
     */
 
    /**
     * Schema specification of this source
     */
    @Property
    private final String[] schema = {"attrib1", "attrib2", Tuple.TIMESTAMP_ATTRIBUTE};
    /**
     * Name that will be used by Astral to identify the source. It will be given at the instanciation process.
     */
    @Property
    private String entityname;
 
    @Validate
    private void validate() {
        // Code to prepare threads/register to events
    }
 
    /**
     * Prepare a tuple and send it to the framework
     * @param value1 Value corresponding to attrib1
     * @param value2 Value corresponding to attrib2
     * @param timestamp Timestamp of the tuple in unix style
     */
    private void prepareAndSendTupleResult(String value1, int value2, long timestamp) {
        Tuple t = new Tuple(phyId++);
        t.put("attrib1", value1);
        t.put("attrib2", value2);
        t.put(Tuple.TIMESTAMP_ATTRIBUTE, timestamp);
        try {
            put(t);
        } catch (AxiomNotVerifiedException e) {
            // Report error (previous timestamp greater that this one)
        }
    }

    private void firstSchedule() {
        // Launch threads...
    }
}
```
## Build TupleSets
When you want to put multiple tuples at once inside a stream, OR, if you want to update a relation, you have to build TupleSets. All containers have an [EntityFactory](https://github.com/WydD/astral/tree/master/api/src/main/java/fr/lig/sigma/astral/common/structure/EntityFactory.java) that can be used to do:
```java
TupleSet ts = entityFactory.instanciateTupleSet(getAttributes());
...
Tuple t = ...
ts.add(t);
...
putAll(ts);
```