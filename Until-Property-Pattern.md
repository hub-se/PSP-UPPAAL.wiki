* [Description](#description)
* [State-Based Pattern](#state-based-pattern)
* [Event-Based Pattern](#event-based-pattern)

## Description

*	[Pattern in the original catalog](http://ps-patterns.wikidot.com/until-property-pattern)
* As the formulae in the original catalogue do not distinguish between the `Between Q and R` and the `After Q and Until R` scopes, the formulae for the `Between Q and R` scope are worked out by ourselves, they DO NOT match to the formulae!
* Structured English Specification:
`Scope, P [holds] without interruption until S [holds].`

## State-Based Pattern

### Untimed

#### Globally

```
A[] INIT imply P /as precondition/
A[] INIT imply S /as exit condition/
INIT --> O1
```

![Until Globally untimed observer](img/Until_State_Globally_Untimed.png)


#### Before R

```
A[] not R /as exit condition, property is satisfied if true/
A[] INIT imply P /as precondition/
A[] INIT imply R /as exit condition/
A[] INIT imply S /as exit condition/
INIT --> O1
```

![Until before R untimed observer](img/Until_State_Before_Untimed.png)


#### After Q

```
A[] INIT imply P /as precondition/
A[] INIT imply S /as exit condition/
INIT --> O1
```

![Until after Q untimed observer](img/Until_State_After_Untimed.png)


#### Between Q and R
_observer does not match the original formula_

Our revised version of the formula:
`AG ( (Q /\ not(R) /\ AF(R)) -> ( (P U S) U R) )`

```
A[] not Q /as exit condition/
A[] not R /as exit condition/
A[] INIT imply Q /as exit condition/
A[] O2 imply R /as exit condition/
A[] O2 imply S /as exit condition/
A[] not ERROR
```

![Until between Q and R untimed observer](img/Until_State_Between_Untimed.png)

#### After Q until R

```
A[] not ERROR
O1 --> O2
```

![Until Until Q and R untimed observer](img/Until_State_Until_Untimed.png)


### Timed

#### Globally

```
A[] INIT imply P /as precondition/
INIT --> O1
```

![Until Globally timed observer](img/Until_State_Globally_Timed.png)


#### Before R

```
A[] INIT imply R /as exit condition/
A[] INIT imply S /as exit condition/
A[] not ERROR
```

![Until before R timed observer](img/Until_State_Before_Timed.png)


#### After Q

```
A[] INIT imply P /as precondition/
INIT --> O1
```

![Until after Q timed observer](img/Until_State_After_Timed.png)


#### Between Q and R
_observer does not match the original formula_

Our revised version of the formula:
`AG ( (Q /\ AF(R) /\ AG[0,t1]( not(R) )) -> ( (P U[t1,t2] S) U R) )`


```
A[] not ERROR
```

![Until between Q and R timed observer](img/Until_State_Between_Timed.png)

#### After Q until R

```
A[] not ERROR
```

![Until Until Q and R timed observer](img/Until_State_Until_Timed.png)


## Event-Based Pattern

See [here](Event-based-Specification-Patterns-for-UPPAAL).
