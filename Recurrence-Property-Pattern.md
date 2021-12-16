* [Description](#description)
* [State-Based Pattern](#state-based-pattern)
* [Event-Based Pattern](#event-based-pattern)

## Description

* [Pattern in the original catalog](http://ps-patterns.wikidot.com/recurrence-property-pattern)
* Structured English Specification: `[Scope], P [holds] repeatedly every t timeunits.`
* Pattern Intent: This pattern describes a portion of a system's execution that contains an unspecified number of instances of a designated state, which must not be absent longer than the timebound.
*	In the observers below, `t` is the time bound.

## State-Based Pattern

### Untimed

#### Globally

`START --> GOAL`

![Recurrence State Globally Untimed](img/Recurrence_State_Globally_Untimed.png)   


#### Before R

`START --> GOAL`

![Recurrence State Before Untimed](img/Recurrence_State_Before_Untimed.png)


#### After Q

`START --> GOAL`

![Recurrence State After Untimed](img/Recurrence_State_After_Untimed.png)   


#### Between Q and R

This scope is hardly applicable.

`VALIDATION --> (P_ or INIT)`

![Recurrence State Between Untimed](img/Recurrence_State_Between_Untimed.png)

#### After Q Until R

`VALIDATE --> (P or R)`

![Recurrence State Until Untimed](img/Recurrence_State_Until_Untimed.png)


### Timed

#### Globally
The following observer reaches an `ERROR` state when `P` is not true repeatedly in time. Whenever P is left, the clock is reset.

`A[] not ERROR`

![Recurrence property state globally](img/Recurrence_State_Globally_Timed.png)    


#### Before R
The following observer reaches an `ERROR` state when `P` is not true repeatedly in time and afterwards it observes an `R`. Whenever P is left, the clock is reset. The `ERROR` state is unreachable once `R` happened.

`A[] not ERROR`

![Recurrence property state before R](img/Recurrence_State_Before_Timed.png)


#### After Q
After observing `Q`, the following observer reaches an `ERROR` state when `P` is not true repeatedly in time. Whenever P is left, the clock is reset.

`A[] not ERROR`

![Recurrence property state after Q](img/Recurrence_State_After_Timed.png)


#### Between Q and R
`A[] not ERROR`

![Recurrence property state between Q R](img/Recurrence_State_Between_Timed.png)


#### After Q Until R
`A[] not ERROR`

![Recurrence property state after Q until R](img/Recurrence_State_Until_Timed.png)


## Event-Based Pattern

See [here](Event-based-Specification-Patterns-for-UPPAAL).
