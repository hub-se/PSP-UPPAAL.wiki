* [Description](#description)
* [State-Based Pattern](#state-based-pattern)
* [Event-Based Pattern](#event-based-pattern)

## Description

*	[Pattern in the original catalog](http://ps-patterns.wikidot.com/constrained-precedence-chain-property-pattern)
* Structured English Specification:
`Scope, if P [holds] then it must have been the case that S and afterwards [<Chain>] [have occurred] before P [holds] without Z0 holding between S and the chain and without Z1,Z2,..,Zn holding between the elements of the chain.`

## State-Based Pattern

### Untimed

#### Globally

```
E<> ((END && P) && (Z_Flag == 1)) /should evaluate to false/
A[] P imply END /should evaluate to true/
```

![Precedence Chain Constrained globally untimed observer](img/PrecedenceChainConstrainedN1_State_Globally_Untimed.png)


#### Before R

```
(R && SCOPE_CLOSED == 0) --> (P && END && Z_Flag == 0)
A[] (P && R_Flag == 1) imply (END && Z_Flag == 0)
```

![Precedence Chain Constrained before R untimed observer](img/PrecedenceChainConstrainedN1_State_Before_Untimed.png)


#### After Q

```
E<> ((END && P) && (Z_Flag == 1)) /should evaluate to false/
A[] P imply END /should evaluate to true/
```

![Precedence Chain Constrained after Q untimed observer](img/PrecedenceChainConstrainedN1_State_After_Untimed.png)


#### Between Q and R

```
A[] (R_Flag == 1 && P) imply (END && Z_Flag == 0 && Z0_Flag == 0)
A[] (EVALUATE && P_Flag == 1) imply (Z_Flag == 0 && Z0_Flag == 0)
```

![Precedence Chain Constrained between Q and R untimed observer](img/PrecedenceChainConstrainedN1_State_Between_Untimed.png)


#### After Q Until R

```
A[] (P && not EVALUATE) imply CLOSED
A[] (P && not CLOSED) imply EVALUATE
E<> (EVALUATE && (Z_Flag == 1)) /should evaluate to false/
E<> (EVALUATE && (Z0_Flag == 1)) /should evaluate to false/
```

![Precedence Chain Constrained after Q until R untimed observer](img/PrecedenceChainConstrainedN1_State_Until_Untimed.png)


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
