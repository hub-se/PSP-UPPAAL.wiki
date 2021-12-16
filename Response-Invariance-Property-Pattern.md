* [Description](#description)
* [State-Based Pattern](#state-based-pattern)
* [Event-Based Pattern](#event-based-pattern)

## Description

* [Pattern in the original catalog](http://ps-patterns.wikidot.com/response-invariance-property-pattern)
* Structured English Specification:
`Scope, if P [has occurred], then in response S holds continually.`

## State-Based Pattern

### Untimed

#### Globally
This scope is equivalent to 'Universality, After Q' where `Q` is `P` and the original `P` is `S`.


#### Before R
`A[] not ERROR`

![Response Invariance before R untimed observer](img/ResponseInvariance_State_Before_Untimed.png)


#### After Q
`A[] not ERROR`

![Response Invariance after Q untimed observer](img/ResponseInvariance_State_After_Untimed.png)


#### Between Q and R
`A[] not ERROR`

![Response Invariance between Q and R untimed observer](img/ResponseInvariance_State_Between_Untimed.png)


#### After Q Until R
`A[] not ERROR`

![Response Invariance after Q until R untimed observer](img/ResponseInvariance_State_Until_Untimed.png)

### Timed
*	`u` specifies the upper time bound, `l` specifies the lower time bound

#### Globally
`A[] (waiting AND l < c AND c < u) imply S`

![Response Invariance state globally timed](img/ResponseInvariance_State_Globally_Timed.png)


#### Before R
`A[] not ERROR`

![Response Invariance before Q timed observer](img/ResponseInvariance_State_Before_Timed.png)


#### After Q
`A[] not ERROR`

![Response Invariance after R timed observer](img/ResponseInvariance_State_After_Timed.png)


#### Between Q and R
`A[] not ERROR`

![Response Invariance between Q and R timed observer](img/ResponseInvariance_State_Between_Timed.png)


#### After Q Until R
`A[] not ERROR`

![Response Invariance after Q until R timed observer](img/ResponseInvariance_State_Until_Timed.png)


## Event-Based Pattern

See [here](Event-based-Specification-Patterns-for-UPPAAL).
