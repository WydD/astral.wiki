
# The root node
The root node is <em>astral</em> and a XML schema describes the content.
```xml
<?xml version="1.0" encoding="UTF-8"?>
<astral>
   ...
</astral>
```
Only three nodes are allowed inside this root. The <em>sources</em>, the <em>query</em> and the <em>handlers</em>
## Sources declaration
```xml
<sources>
    <source id="RegisteredSourceName"/>
    <source id="SourceToCreate" impl="ImplementationClass" arg1="value1" arg2="value2">
         <filter name="requiresFilter1" value="(ldapfilter=1)"/>
    </source>
</sources>
```

The sources node is not required by the astral interpreter if all the sources has already been registered. If a source is used inside the query, then the interpreter will directly infer the source from the SourceManager and adds it to the sources section.
If you need to create a new source. You must specify its component name (implementation class by default). You can give to the factory some configuration parameters by giving attributes. You can also add a ldap filter to a iPojo require field in order to have a specific behaviour on creation.

The interpreter will infer the type of the source and will add a <em>type</em> attribute.

## Query declaration
```xml
<query>
     ...
</query>
```
The <em>query</em> section have only one optional attribute, the '''t0''' which tells the base timestamp to the scheduler, "auto" is accepted and will take the first valid timestamp in the stack. In the query, there must be operators and sources only.

## Handler declaration
As of now, only one handler can be set for one query. The declaration is similar to sources.
```xml
<handlers>
     <handler impl="HandlerClassName" parameter1="5000"/>
</handlers>
```

# Expressions
Astral does not specify any language to handle expressions. In the implementation, we used a Javascript evaluator ([Mozilla Rhino](http://www.mozilla.org/rhino/)). Therefore any [Javascript expression](https://developer.mozilla.org/en/JavaScript) is valid inside this framework. The attributes of the input entity will be indeed replaced in the scope of evaluation. Some examples:
  * id == 1
  * temp1 > temp2
  * Math.round((Size2-Size1)`*`100/(T2-T1))
  * userFunction(id, value)

# Operators
This section show all the operations that are supported inside the core of Astral.
## Unary operators
This section describes unary operators that can be applied to a stream or relations. They can be described as a function of tuple. Therefore, at runtime, for each tuple in a stream or a relation, all the unary operations will be applied in one pass.
### sigma - selection
**Definition**

| **Type** | **Algebra** | **Description** | **Children** |
|:---------|:------------|:----------------|:-------------|
| inherit  | [Sigma](http://sigma.imag.fr/astral/index.php/Sigma_%28relation%29) | Filter the tuples based on a condition | 1 entity     |

**Attributes**

| condition | R | Boolean expression that acts as ''c'' in the algebra |
|:----------|:--|:-----------------------------------------------------|

**Example**
```xml
<sigma condition="temp&lt;30">
    <source id="S"/>
</sigma>
```


### pi - projection
**Definition**

| **Type** | **Algebra** | **Description** | **Children** |
|:---------|:------------|:----------------|:-------------|
| inherit  | [Pi](http://sigma.imag.fr/astral/index.php/Pi_%28relation%29) | Keep only a list of attributes | 1 entity     |

**Attributes**

| attributes | R | Comma separated list of attributes to keep |
|:-----------|:--|:-------------------------------------------|

**Example**
```xml
<pi attributes="temp,T">
    <source id="S"/>
</pi>
```

### rho - rename
**Definition**

| **Type** | **Algebra** | **Description** | **Children** |
|:---------|:------------|:----------------|:-------------|
| inherit  | [Rho](http://sigma.imag.fr/astral/index.php/Rho_%28relation%29) | Rename attributes | 1..n rename, 1 entity |

**Child: rename**

| attributes | R | Original attribute to rename |
|:-----|:--|:-----------------------------|
| to   | R | Target attribute             |

**Example**
```xml
<rho>
    <rename from="temp" to="temp2"/>
    <source id="S"/>
</rho>
```

### evaluate
**Definition**

| **Type** | **Algebra** | **Description** | **Children** |
|:---------|:------------|:----------------|:-------------|
| inherit  | [Evaluate](http://sigma.imag.fr/astral/index.php/Evaluate) | Evaluate an expression and put it into a new attribute | 1 entity     |

**Attributes**

| expression | R | Expression to evaluate on each tuple |
|:-----------|:--|:-------------------------------------|
| to         | R | Target attribute to write the result |

**Example**
```xml
<evaluate expression="temp2-temp" to="tempDiff">
    <source id="S"/>
</evaluate>
```

## Relational operators
This section describes operators that have been inherited from the relational algebra and therefore performs relation-to-relation operations.
### aggregation
**Definition**

| **Type** | **Algebra** | **Description** | **Children** |
|:---------|:------------|:----------------|:-------------|
| relation | [Aggregation](http://sigma.imag.fr/astral/index.php/Aggregation) | Aggregates attributes (max, avg...) grouped by a set of other attributes | 1..n aggregate, 1 relation |

**Attributes**

| groupBy | O | Comma separated values of attributes to group by |
|:--------|:--|:-------------------------------------------------|

**Child: aggregate**

| function | R | Aggregate function to use (available: max, min, avg, count, countd) |
|:---------|:--|:--------------------------------------------------------------------|
| attribute | R | Attribute to aggregate                                              |
| to       | R | Target attribute where the result will be                           |

**Example**
```xml
<aggregation groupBy="id">
    <aggregate function="avg" attribute="temp"/>
    <source id="R"/>
</aggregation>
```

### join
**Definition**

| **Type** | **Algebra** | **Description** | **Children** |
|:---------|:------------|:----------------|:-------------|
| relation | [Relational Join](http://sigma.imag.fr/astral/index.php/Relational%20Join) | Joins two relations with the given condition | 2 relations  |

Note: If no condition is given, the [Cartesian Product](http://sigma.imag.fr/astral/index.php/Cartesian%20Product) is made. As of today, only 2 relations are supported

**Attributes**

| condition | O | Applies a condition on the join. Note that it is applied before the left outer join. Therefore, if the condition is not verified, the right part is considered as null. |
|:----------|:--|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| defaultOuter | O | Performs a left outer join. As ''null'' does not exists directly, it is replaced by this value                                                                          |
| outer     | O | Allows ''left'' (default if defaultOuter is set) or ''full'' as value. The ''full'' value performs a full outer join.                                                   |

**Example**
```xml
<join condition="temp_room_a &gt;= temp_room_b">
    <source id="R1"/>
    <source id="R2"/>
</join>
```


### union
**Definition**

| **Type** | **Algebra** | **Description** | **Children** |
|:---------|:------------|:----------------|:-------------|
| inherit  | [Union](http://sigma.imag.fr/astral/index.php/Union_%28relation%29) | Performs the set union with the given streams or relation | 2..n entities |

Note: As a reminder, all the entities MUST share the same type and schema

```xml
<union>
    <source id="S1"/>
    <source id="S2"/>
</union>
```

## Stream operators
This section describes operators that are specific to the data stream management.
### window
**Definition**

| **Type** | **Algebra** | **Description** | **Children** |
|:---------|:------------|:----------------|:-------------|
| relation | [Window Sequence](http://sigma.imag.fr/astral/index.php/Window) | Groups tuples from a stream to form a relation | 1 description, 1 stream |

**Attributes**

| partitionedBy | O | Comma separated list of attribute. Partition the stream before the window |
|:--------------|:--|:--------------------------------------------------------------------------|

**[Supported descriptions](WindowDescriptions.md)**

**Example**
```xml
<window>
    <description type="L"/>
    <source id="S"/>
</window>
```

### streamer
**Definition**

| **Type** | **Algebra** | **Description** | **Children** |
|:---------|:------------|:----------------|:-------------|
| stream   | [Streamer](http://sigma.imag.fr/astral/index.php/Streaming_operator) | Forms a stream given one relation | 1 relation   |

**Attributes**

| stype | R | Streamer type (Is, Ds, Rsu, Rsr) |
|:------|:--|:---------------------------------|
| rate  | O | Rate of the independant streamer if any |

```xml
<streamer stype="Is">
    <source id="R"/>
</streamer>
```

### spread
**Definition**

| **Type** | **Algebra** | **Description** | **Children** |
|:---------|:------------|:----------------|:-------------|
| stream   | [Spread](http://sigma.imag.fr/astral/index.php/Spread) | Redefine the batch assignements  | 1 stream     |

**Attributes**

| on | O | Comma separated list of attributes to spread the batches. If none, spread each tuple. |
|:---|:--|:--------------------------------------------------------------------------------------|
| all | O | If present, must have the value "all". Performs a spread all instead of a refine      |
| nospread | O | "true" or "false" (default "false"). In case of a spread all, do not spread the relation at each timestamp. |

**Example**
```xml
<spread all="all" on="id">
    <source id="S"/>
</spread>
```

### domain
**Definition**

| **Type** | **Algebra** | **Description** | **Children** |
|:---------|:------------|:----------------|:-------------|
| domain   | [Domain Manipulator](http://sigma.imag.fr/astral/index.php/Domain%20Manipulator) | Manipulates the time given to the relation  | 1 description, 1 relation |

**[Supported descriptions](DomainDescriptions.md)**

**Example**
```xml
<domain>
    <description type="periodic" rate="5000"/>
    <source id="S"/>
</domain>
```

**Syntactic sugar**

<table><tr><td> <b>Sugar</b> </td><td> </td><td> <b>Effect</b> </td></tr>
<tr><td>
<pre><code>&lt;domain dtype="test" a="b"&gt;<br>
    &lt;source id="S"/&gt;<br>
&lt;/domain&gt;<br>
</code></pre>
</td><td /><td>
<pre><code>&lt;domain&gt;<br>
    &lt;description type="test" a="b"/&gt;<br>
    &lt;source id="S"/&gt;<br>
&lt;/domain&gt;<br>
</code></pre>
</td></tr></table>

## Syntactic sugars
This section describes the operators that are defined as a composition of core operators but useful in pratice to quickly write queries. Note that the optimizer will work on the deployed query and may rewrite or choose macro-operators to efficiently execute it.
### ssjoin
**Definition**

| **Type** | **Description** | **Children** |
|:---------|:----------------|:-------------|
| relation | Semi-sensitive join. Performs a join without reacting to the right branch. | 2 relations  |

**Attributes**
Same as the join operation

**Transformation**

<table><tr><td> <b>Sugar</b> </td><td> </td><td> <b>Effect</b> </td></tr>
<tr><td>
<pre><code>&lt;ssjoin a="b"&gt;<br>
    &lt;source id="S1"/&gt;<br>
    &lt;source id="S2"/&gt;<br>
&lt;/ssjoin&gt;<br>
</code></pre>
</td><td /><td>
<pre><code>&lt;join a="b"&gt;<br>
    &lt;source id="S1" rid="#GENERATEDNAME"/&gt;<br>
    &lt;domain&gt;<br>
        &lt;description type="depends" dependentRId="#GENERATEDNAME"/&gt;<br>
        &lt;source id="S2"/&gt;<br>
    &lt;/domain&gt;<br>
&lt;/join&gt;<br>
</code></pre>
</td></tr></table>

## streamjoin
**Definition**

| **Type** | **Description** | **Children** |
|:---------|:----------------|:-------------|
| stream   | Joins two stream with the given condition with a temporal band | 2 streams    |

**Attributes**
Same as the join operation plus:

| band | R | Maximum time distance (in milliseconds) between the two tuples. Can be 0 or infinity. |
|:-----|:--|:--------------------------------------------------------------------------------------|

**Transformation**

<table><tr><td> <b>Sugar</b> </td><td> </td><td> <b>Effect</b> </td></tr>
<tr><td>
<pre><code>&lt;streamjoin band="d" a="b" condition="cond"&gt;<br>
    &lt;source id="S1"/&gt;<br>
    &lt;source id="S2"/&gt;<br>
&lt;/ssjoin&gt;<br>
</code></pre>
</td><td /><td>
<pre><code>&lt;pi removeAttributes="T2"&gt;<br>
    &lt;streamer stype="Is"&gt;<br>
        &lt;join a="b" condition="(cond) &amp;&amp; Math.abs(T2-T)&lt;=d"&gt;<br>
            &lt;window&gt;<br>
                &lt;description type="unbounded"/&gt;<br>
                &lt;source id="S1"/&gt;<br>
            &lt;/window&gt;<br>
            &lt;rho&gt;<br>
                &lt;rename from="T" to="T2"/&gt;<br>
                &lt;window&gt;<br>
                    &lt;description type="unbounded"/&gt;<br>
                    &lt;source id="S1"/&gt;<br>
                &lt;/window&gt;<br>
            &lt;/rho&gt;<br>
        &lt;/join&gt;<br>
    &lt;/streamer&gt;<br>
&lt;/pi&gt;<br>
</code></pre>
</td></tr></table>

**Note:** As of today, there is no macro-operator or optimizer rule to change the windows type. Be aware that this operator may use a large amount of memory.

## fix
**Definition**

| **Type** | **Description** | **Children** |
|:---------|:----------------|:-------------|
| relation | Freeze a relation at a given timestamp  | 1 relation   |

**Attributes**

| at | O | The necessary timestamp. If none, T0 will be used. |
|:---|:--|:---------------------------------------------------|

**Transformation**

<table><tr><td> <b>Sugar</b> </td><td> </td><td> <b>Effect</b> </td></tr>
<tr><td>
<pre><code>&lt;fix at="123"&gt;<br>
    &lt;source id="R"/&gt;<br>
&lt;/fix&gt;<br>
</code></pre>
</td><td /><td>
<pre><code><br>
&lt;domain dtype="fix" at="123"&gt;<br>
    &lt;source id="R"/&gt;<br>
&lt;/fix&gt;<br>
</code></pre>
</td></tr></table>