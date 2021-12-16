* [Description](#description)
* [State-Based Pattern](#state-based-pattern)
* [Event-Based Pattern](#event-based-pattern)

## Description

* [Pattern in the original catalog](http://ps-patterns.wikidot.com/bounded-existence-pattern)
* Structured English Specification: `[Scope], P [holds] at most n times.`
* Pattern Intent: This pattern describes a portion of a system's execution that contains at most a specified number of instances of a designated state transition.
* _A time-constrained extension for the bounded existence is not applicable._
Indeed, we could not find any use case, in published papers and other available documents we searched, justifying the need of such a pattern.

## State-Based Pattern
In the observers, the threshold `n` is named `n_`.

### Untimed

#### Globally
![Bounded Existence State Globally Untimed](img/BoundedExistence_State_Globally_Untimed.png)

with `A[] not ERROR`

#### Before R
![Bounded Existence State Before Untimed](img/BoundedExistence_State_Before_Untimed.png)

with
```
A[] not ERROR
A[] INIT imply not R // warning
```

#### After Q
![Bounded Existence State After Untimed](img/BoundedExistence_State_After_Untimed.png)

with
```
A[] not ERROR
A[] INIT imply not Q // warning
```

#### Between Q and R
![Bounded Existence State Between Untimed](img/BoundedExistence_State_Between_Untimed.png)

with
```
A[] not ERROR
A[] INIT imply not Q // warning
```

#### After Q Until R
![Bounded existence state after Q until R](img/BoundedExistence_State_Until_Untimed.png)


with
```
A[] not ERROR
A[] INIT imply not Q // warning
```

### Timed
_A time-constrained extension for the bounded existence is not applicable._


## Event-Based Pattern

See [here](Event-based-Specification-Patterns-for-UPPAAL).
