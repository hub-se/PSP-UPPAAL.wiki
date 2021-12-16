* [Description](#description)
* [State-Based Pattern](#state-based-pattern)
* [Event-Based Pattern](#event-based-pattern)

## Description

* [Pattern in the original catalog](http://ps-patterns.wikidot.com/existence-property-pattern)
* Structured English Specification: `[Scope], P eventually [holds] [Time].`
* Pattern Intent: This pattern aims at describing a portion of a system's execution bounded by a time interval that contains an instance of certain states.

## State-Based Pattern

### Untimed

#### Globally
`A<> P`

#### Before R
![Existence State Before R untimed](img/Existence_State_Before_Untimed.png)

with `A[] not ERROR`

#### After Q
```
A[] not Q
A<> (Q_held_once == 1 and P)
```
Either one of the formulas has to be satisfied. The first one connotes that Q may never hold, which is fine. However, if Q does hold, P has to hold sometime later as well. 

#### Between Q and R
![Existence State Between Q and R untimed](img/Existence_State_Between_Untimed.png)

with
```
A[] INIT imply not Q // warning
A[] not ERROR
```

#### After Q Until R
![Existence State After Q Until R untimed](img/Existence_State_Until_Untimed.png)

with
```
A[] INIT imply not Q // warning
SCOPEOPEN --> FULFILLED
```

### Timed

#### Globally
`A<>(gc >= t1 and gc <= t2 and P)`

where `gc` is a global clock, `t1` the lower time bound, and `t2` the upper time bound.

#### Before R
![Existence State Before R Timed](img/Existence_State_Before_Timed.png)

with
```
A[] INIT imply not R // warning
A[] not ERROR
```
`P` occurring before `t1` or after `t2` is not considered as an error.

#### After Q
![Existence State After Q Timed](img/Existence_State_After_Timed.png)

with
```
A[] INIT imply not Q // warning
A[] not ERROR
```

#### Between Q and R
![Existence State Between Q and R Timed](img/Existence_State_Between_Timed.png)

with
```
A[] INIT imply not Q // warning
A[] not ERROR
```

#### After Q Until R
![Existence State After Q Until R Timed](img/Existence_State_Until_Timed.png)

with
```
A[] INIT imply not R // warning
SCOPEOPEN --> P_happens
```

## Event-Based Pattern

See [here](Event-based-Specification-Patterns-for-UPPAAL).
