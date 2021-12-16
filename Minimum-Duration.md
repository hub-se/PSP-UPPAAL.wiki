* [Description](#description)
* [State-Based Pattern](#state-based-pattern)
* [Event-Based Pattern](#event-based-pattern)

## Description

*	[Pattern in the original catalog](http://ps-patterns.wikidot.com/minimum-duration)
*	Structured English Specification:
`[Scope], once P [becomes satisfied] it remains so for at least l time units.`

## State-Based Pattern

### Untimed
An untimed version of this pattern is not applicable.

### Timed

#### Globally
`A[] Scope imply P`

![Minimum Duration Globally](img/MinimumDuration_State_Globally_Timed.png)

#### Before R
`A[] not ERROR`

![Minimum Duration Before R](img/minimumDuration_State_Before_Timed.png)

#### After Q
`A[] Scope imply P`

![Minimum Duration After Q](img/minimumDuration_State_After_Timed.png)

#### Between Q and R
`A[] not ERROR`

![Minimum Duration Converting](img/minimumDuration_State_Between_Timed.png)

#### After Q until R
`A[] (State AND c <= t1) imply P`

![Minimum Duration After Q until R](img/minimumDuration_State_Until_Timed.png)


## Event-Based Pattern

See [here](Event-based-Specification-Patterns-for-UPPAAL).
