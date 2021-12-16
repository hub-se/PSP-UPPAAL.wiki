* [Description](#description)
* [State-Based Pattern](#state-based-pattern)
* [Event-Based Pattern](#event-based-pattern)

## Description

* [Pattern in the original catalog](http://ps-patterns.wikidot.com/response-property-pattern)
* Structured English Specification: `[Scope], if P [has occurred], then in response S eventually holds [Time].`
* Pattern Intent: To describe cause-effect relationships between a pair of states. An occurrence of the first, the cause `P`, must be followed by an occurrence of the second, the effect `S` within a time bound.

## State-Based Pattern

### Untimed

#### Globally
`P --> S`

In UPPAAL, `-->` is the leads-to or response operator; `P --> S` is equivalent to `A[] (P imply A<> S)`.

#### Before R
![Response before R untimed observer](img/Response_State_Before_Untimed.png)

with `A[] not ERROR`

#### After Q
![Response after Q untimed observer](img/Response_State_After_Untimed.png)

with `P_happens-->S_happens`

#### Between Q and R
![Response between Q and R untimed observer](img/Response_State_Between_Untimed.png)

with `A[] not ERROR`

#### After Q Until R
![Response after Q until R untimed observer](img/Response_State_Until_Untimed.png)

with `P_happens-->S_happens`



### Timed

#### Globally

One possible solution using an automaton is:

![Response states globally timed](img/Response_State_Globally_Timed.png)

with `A[] not ERROR`

#### Before R
![Response before Q timed observer](img/Response_State_Before_Timed.png)

with `A[] not ERROR`

#### After Q
![Response after R timed observer](img/Response_State_After_Timed.png)

with `P_happens-->S_happens`

#### Between Q and R
![Response between Q and R timed observer](img/Response_State_Between_Timed.png)

with `A[] not ERROR`

#### After Q Until R
![Response after Q until R timed observer](img/Response_State_Until_Timed.png)

with `P_happens-->S_happens`

## Event-Based Pattern

See [here](Event-based-Specification-Patterns-for-UPPAAL).
