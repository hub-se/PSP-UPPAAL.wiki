* [Description](#description)
* [State-Based Pattern](#state-based-pattern)
* [Event-Based Pattern](#event-based-pattern)

## Description

* [Pattern in the original catalog](http://ps-patterns.wikidot.com/response-chain-property-pattern)
* Structured English Specification: `Scope, if P [has occurred], then in response [within Time(0)] S eventually holds [<Chain>].`
* `Chain:= [T]`

## State-Based Pattern

### Untimed

#### Globally
`ONE --> TWO`

![Response chain globally untimed](img/ResponseChain_State_Globally_Untimed.png)

#### Before R
`A[] not ERROR`

![Response chain before untimed](img/ResponseChain_State_Before_Untimed.png)

#### After Q
`ONE --> TWO`

![Response chain after untimed](img/ResponseChain_State_After_Untimed.png)

#### Between Q and R
`A[] not ERROR`

![Response chain between untimed](img/ResponseChain_State_Between_Untimed.png)

#### After Q and until R
`ONE --> TWO`

![Response chain until untimed](img/ResponseChain_State_Until_Untimed.png)

### Timed

#### Globally
`ONE --> TWO`

![Response chain globally timed](img/ResponseChain_State_Globally_Timed.png)

#### Before R
`A[] not ERROR`

![Response chain before timed](img/ResponseChain_State_Before_Timed.png)

#### After Q
`ONE --> TWO`

![Response chain after timed](img/ResponseChain_State_After_Timed.png)

#### Between Q and R
`A[] not ERROR`

![Response chain between timed](img/ResponseChain_State_Between_Timed.png)

#### After Q Until R
`ONE --> TWO`

![Response chain until timed](img/ResponseChain_State_Until_Timed.png)


## Event-Based Pattern

See [here](Event-based-Specification-Patterns-for-UPPAAL).
