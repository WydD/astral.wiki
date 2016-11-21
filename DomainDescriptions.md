
# Reminder
As all descriptions, the XML syntax to write them is
```
<description type="TYPE" attr1="blabla" .../>
```

Also, be aware that the descriptions are given as [a domain manipulation description](http://sigma.imag.fr/astral/index.php/Domain_manipulator) with _f_, and _c_.

# Core Descriptions
## Previous
Previous state of a relation.

| **Type** |
|:---------|
| previous |

The corresponding functions are:

| _f_ | `(t,i)-` |
|:----|:---------|
| _c_ | `true`   |

## Hold

| **Type** |
|:---------|
| hold     |

Keep the relation empty until the given timestamp.

**Attributes**

| at | O | The timestamp to use. If lower than 0 or absent, the query's initial timestamp is used |
|:---|:--|:---------------------------------------------------------------------------------------|

The corresponding functions are:

| _f_ | `(t,i)` |
|:----|:--------|
| _c_ | `t >= at` |

## Fix

| **Type** |
|:---------|
| fix      |

Freeze a relation at a given timestamp.

**Attributes**

| at | O | The timestamp to use. If lower than 0 or absent, the query's initial timestamp is used |
|:---|:--|:---------------------------------------------------------------------------------------|

The corresponding functions are:

| _f_ | `(at,0)` |
|:----|:---------|
| _c_ | `t >= at` |

## Periodic

| **Type** |
|:---------|
| periodic |

Updates the content of the relation at a specific pace.

**Attributes**

| rate | R | the rate (r) |
|:-----|:--|:-------------|

The corresponding functions are:

| _f_ | `(floor((t-t_0)/r)*r+t0,0)` |
|:----|:----------------------------|
| _c_ | `true`                      |

## Depends

| **Type** |
|:---------|
| depends  |

Aligns its change state with the events produced by one other entity on the query.

**Attributes**

| dependentRId | R | The identifier that has been tagged in the xml with the argument rid on the other entity |
|:-------------|:--|:-----------------------------------------------------------------------------------------|

Let _S_ be the other entity (stream).
The corresponding functions are:

| _f_ | `(TauS o TauS{-1})(t,i)` |
|:----|:-------------------------|
| _c_ | `true`                   |

Let _R_ be the other entity (relation).
The corresponding functions are:

| _f_ | `CR(k)` such that `CR(k)<=(t,i)<CR(k+1)` |
|:----|:-----------------------------------------|
| _c_ | `true`                                   |
