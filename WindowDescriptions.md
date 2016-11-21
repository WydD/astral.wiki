
# Reminder
As all descriptions, the XML syntax to write them is
```
<description type="TYPE" attr1="blabla" .../>
```

Also, be aware that the descriptions are given as [Window Sequence Description](http://sigma.imag.fr/astral/index.php/Window_Sequence) with _alpha_, _beta_ and _r_.

# Core descriptions
## Linear descriptions

The following description are the most classical descriptions that can be made. Although, it is enough for most of the applications.

### Temporal

| **Type** |
|:---------|
| T        |

**Attributes**

| a | R | Coefficient of _alpha_ |
|:--|:--|:-----------------------|
| b | R | Offset of _alpha_      |
| c | R | Coefficient of _beta_  |
| d | R | Offset of _beta_       |
| r | R | Rate                   |

This description describes a simple linear temporal (bounds and rate) description. The corresponding functions are

| _alpha_ | max(ai+b,0)+t0 |
|:--------|:---------------|
| _beta_  | ci+d+t0        |
| _r_     | r              |

### Positional

| **Type** |
|:---------|
| P        |

**Attributes**

| a | R | Coefficient of _alpha_ |
|:--|:--|:-----------------------|
| b | R | Offset of _alpha_      |
| c | R | Coefficient of _beta_  |
| d | R | Offset of _beta_       |
| r | R | Rate                   |

This description describes a simple linear positional (bounds and rate) description. The corresponding functions are

| _alpha_ | max(ai+b,0) |
|:--------|:------------|
| _beta_  | ci+d        |
| _r_     | r           |

Therefore, for positional and temporal, negative values for _b_ are authorized to perform varying window size during the elaboration period.

## Last Batch

| **Type** |
|:---------|
| B        |

This description describes the window that forms the current state of the relation as the last batch from the stream.

| _alpha_ | `Tau{-1}(Tau(i)-)+1` |
|:--------|:---------------------|
| _beta_  | i                    |
| _r_     | 1                    |

Which is equivalent to `S[B](t,i) = {s in S, Bs(s) = (Tau o Tau{-1})(t,i)}`.

# Syntactic Sugars

The following section shows descriptions that are equivalent (and will be transformed) to core descriptions.

## Sliding/Tumbling windows

The famous window descriptions can be transformed into linear descriptions.

### Rows
Sliding positional window sequence description.

| **Type** |
|:---------|
| P        |

**Attributes**

| rows | R | Number of rows that must be in the window |
|:-----|:--|:------------------------------------------|
| slide | R | Rate of evaluation.                       |

This description is equivalent to
```
<description type="P" a="slide" b="(1-rows)" c="slide" d="0" r="slide"/>
```

### Range
Sliding temporal window sequence description.

| **Type** |
|:---------|
| T        |

**Attributes**

| range | R | Temporal width of each window state |
|:------|:--|:------------------------------------|
| slide | R | Rate of evaluation.                 |

This description is equivalent to
```
<description type="T" a="slide" b="(1-range)" c="slide" d="0" r="slide"/>
```

## Last tuple
This description selects the last tuple of the stream. If there is more than one tuple in the last batch, the last one from the positional order is selected.

| **Type** |
|:---------|
| L        |

This description is equivalent to
```
<description type="P" a="1" b="0" c="1" d="1" r="1"/>
```

## Accumulative window
This description accumulates all the tuple from the start.

| **Type** |
|:---------|
| unbounded |

This description is equivalent to
```
<description type="P" a="0" b="0" c="1" d="0" r="1"/>
```