* [Description](#description)
* [State-Based Pattern](#state-based-pattern)
* [Event-Based Pattern](#event-based-pattern)

## Description

* [Pattern in the original catalog](http://ps-patterns.wikidot.com/precedence-chain-property-pattern)
*	Structured English Specification:
`Scope, if P [holds] then it must have been the case that S and afterwards [<Chain>] [have occurred] [Interval(P)] before P [holds]`
* `Chain := [T]`
* To add elements to the chain, add states to the observer after states that checked whether `T_holds`.

## State-Based Pattern


### Untimed

#### Globally
`A[] not ERROR`

![Precedence Chain globally untimed](img/PrecedenceChain2_State_Globally_Untimed.png)

#### Before R
`A[] not ERROR`

![Precedence Chain before untimed](img/PrecedenceChain2_State_Before_Untimed.png)

#### After Q
`A[] not ERROR`

![Precedence Chain after untimed](img/PrecedenceChain2_State_After_Untimed.png)

#### Between Q and R
`A[] not ERROR`

![Precedence Chain between untimed](img/PrecedenceChain2_State_Between_Untimed.png)

#### After Q Until R
`A[] not ERROR`

![Precedence Chain until untimed](img/PrecedenceChain2_State_Until_Untimed.png)


### Timed

#### Globally
_SKIPPED_

#### Before R
_SKIPPED_

#### After Q
_SKIPPED_

#### Between Q and R
_SKIPPED_

#### After Q Until R
_SKIPPED_


## Event-Based Pattern

See [here](Event-based-Specification-Patterns-for-UPPAAL).
