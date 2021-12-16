* [Description](#description)
* [State-Based Pattern](#state-based-pattern)
* [Event-Based Pattern](#event-based-pattern)

## Description

* [Pattern in the original catalog](http://ps-patterns.wikidot.com/universality-property-pattern)
* Structured English Specification: `[Scope], it is always the case that P [holds] [Time].`
* Universality of a state can be viewed as absence of its negation.
* Pattern Intent: This pattern describes a portion of a system's execution which contains only states that have a desired property [within a given timebound]. Thus, P is a state or a state formula. The latter refers to conditions of global system variables (e.g., `x > 5`). Here, we consider the case that P is a state.

## State-Based Pattern

### Untimed

#### Globally
`A[] P`


#### Before R
![Universality State Before Untimed](img/Universality_State_Before_Untimed.png)

with `A[] not ERROR`

#### After Q

`A[] Q_held_once == 1 imply P`

##### Alternative using the observer technique
![Universality State After Untimed Alt](img/Universality_State_After_Untimed_Alt1.png)

```
A[] INIT imply not Q
A[] SCOPEOPEN imply P
A[] not ERROR
```

We may skip the `ERROR` state:

![Universality State After Untimed](img/Universality_State_After_Untimed_Alt2.png)

```
A[] INIT imply not Q
A[] SCOPEOPEN imply P
```


#### Between Q and R
![Universality state between untimed](img/Universality_State_Between_Untimed.png)

```
A[] INIT imply not Q //as warning
A[] not ERROR
```


#### After Q until R
![Universality State Until Untimed](img/Universality_State_Until_Untimed.png)

with
```
A[] INIT imply not Q //as warning
A[] not ERROR
```

##### Alternative
![Universality state until untimed](img/Universality_State_Until_Untimed_Alt1.png)

with
```
A[] INIT imply not Q //as warning
A[] SCOPEOPEN imply (P and not R)
A[] not ERROR
```



### Timed

#### Globally
`A[] ((gc >= t1 and gc <= t2) imply P)`

where `gc` is a global clock, `t1` is the lower and `t2` the upper time bound. Thus, when the time constrained is satisfied, `P` must hold.


#### Before R
![Universality State Before Timed](img/Universality_State_Before_Timed.png)

with `A[] not ERROR`

_Comments:_
* The observer assures that `P` must hold at the beginning of the time window, that is, at `t1`.
* We consider the case when `R` is reached before `t1` as an error.


#### After Q
![Universality State After Timed](img/Universality_State_After_Timed.png)

with
```
A[] INIT imply not Q (as warning)
A[] (SCOPEOPEN and c == t1) imply P
A[] not ERROR
```

##### Alternative skipping the `ERROR` state:

![Universality State After Timed](img/Universality_State_After_Timed_Alt1.png)

with
```
A[] INIT imply not Q //as warning
A[] (SCOPEOPEN and c>=t1 and c<=t2) imply P
```


#### Between Q and R
![Universality State Between Timed](img/Universality_State_Between_Timed.png)

with
```
A[] INIT imply not Q //as warning
A[] SCOPEOPEN imply not R // needed or already covered by the observer
A[] not ERROR
```

#### After Q until R
![Universality State Until Timed](img/Universality_State_Until_Timed.png)

with
```
A[] INIT imply not Q
A[] (SCOPEOPEN and c == t1) imply P
A[] not ERROR
```

##### Alternative encoding the time interval in the observer

![Universality State Until Timed Alt](img/Universality_State_Until_Timed_Alt1.png)

```
A[] INIT imply not Q
A[] INTERVALOPEN imply P
```

## Event-Based Pattern

See [here](Event-based-Specification-Patterns-for-UPPAAL).
