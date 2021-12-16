* [Description](#description)
* [State-Based Pattern](#state-based-pattern)
* [Event-Based Pattern](#event-based-pattern)

## Description

* [Pattern in the original catalog](http://ps-patterns.wikidot.com/constrained-response-property-pattern)
* Structured English Specification: `Scope, if P [has occurred], then in response S eventually holds without ZS [holding] in between.`
* Pattern Intent: To describe cause-effect relationships between a pair of events/states. An occurrence of the first, the cause P, must be followed by an occurrence of the second, the effect S.

## State-Based Pattern

### Untimed

#### Globally

```
P_happens --> S_happens
A [] P_happens imply (not ZS_holds)
```

![ Constrained Response Globally untimed observer](img/ResponseConstrained_State_Globally_Untimed.png)


#### Before R
`A[] not ERROR`

![Constrained Response before R untimed observer](img/ResponseConstrained_State_Before_Untimed.png)


#### After Q

```
P_happens --> S_happens
A [] P_happens imply (not ZS_holds)
```

![Constrained Response after Q untimed observer](img/ResponseConstrained_State_After_Untimed.png)


#### Between Q and R
`A[] not ERROR`

![Constrained Response between Q and R untimed observer](img/ResponseConstrained_State_Between_Untimed.png)


#### After Q Until R

```
P_happens --> S_happens
A [] P_happens imply (not ZS_holds)
```

![Constrained Response after Q until R untimed observer](img/ResponseConstrained_State_Until_Untimed.png)

### Timed

#### Globally


```
P_happens --> S_happens
A [] P_happens imply ((not ZS_holds) OR c > t2)
```

![ Constrained Response Globally untimed observer](img/ResponseConstrained_State_Globally_Untimed.png)


#### Before R

`A[] not ERROR`

![Response before R timed observer](img/ResponseConstrained_State_Before_Timed.png)


#### After Q

```
P_happens --> S_happens
A [] P_happens imply (not ZS)
```

![Response after Q timed observer](img/ResponseConstrained_State_After_Timed.png)


#### Between Q and R

`A[] not ERROR`

![Response between Q and R timed observer](img/ResponseConstrained_State_Between_Timed.png)


#### After Q Until R

```
P_happens --> S_happens
A [] P_happens imply (not ZS)
```

![Response after Q until R timed observer](img/ResponseConstrained_State_Until_Timed.png)


## Event-Based Pattern

See [here](Event-based-Specification-Patterns-for-UPPAAL).
