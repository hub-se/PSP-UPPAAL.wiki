* [Description](#description)
* [State-Based Pattern](#state-based-pattern)
* [Event-Based Pattern](#event-based-pattern)

## Description

*	[Pattern in the original catalog](http://ps-patterns.wikidot.com/maximum-duration)
*	Structured English Specification:
`[Scope], once P [becomes satisfied] it remains so for less than u time units.`
*	Note that this pattern is very similar to the *Minimum-Duration* Pattern.

## State-Based Pattern

### Untimed
The untimed version of this pattern does not make any sense.

### Timed

#### Globally
`A[] (State AND c >= t1) imply not P`

![Maximum Duration Globally](img/MinimumDuration_State_Globally_Timed.png)

#### Before R
`A[] not ERROR`

![Maximum Duration Before R](img/maximumDuration_State_Before_Timed.png)

#### After Q
`A[] Scope imply c < t1`

![Maximum Duration After Q](img/minimumDuration_State_After_Timed.png)

#### Between Q and R
`A[] not ERROR`

![Maximum Duration Before R](img/maximumDuration_State_Between_Timed.png)

#### After Q until R
`A[] (State AND c >= t1) imply not P`

![Maximum Duration After Q until R](img/minimumDuration_State_Until_Timed.png)


## Event-Based Pattern

See [here](Event-based-Specification-Patterns-for-UPPAAL).
