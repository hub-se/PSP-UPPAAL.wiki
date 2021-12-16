* [Description](#description)
* [State-Based Pattern](#state-based-pattern)
* [Event-Based Pattern](#event-based-pattern)

## Description

*	[Pattern in the original catalog](http://ps-patterns.wikidot.com/constrained-precedence-chain-property-pattern)
* Structured English Specification:
`Scope, if S [has occurred] and afterwards [<Chain>] [hold] then it must have been the case that P [has occurred] before S [holds] without Z0 holding between S and the chain and without Z1,Z2,..,Zn holding between the elements of the chain`

## State-Based Pattern

### Untimed

#### Globally

```
E<> (END && (Z_Flag == 1)) /should evaluate to false/
E<> (END && (P_Flag == 0)) /should evaluate to false/
```

![Precedence Chain Constrained globally untimed observer](img/PrecedenceChainConstrained_State_Globally_Untimed.png)


#### Before R

```
A[] R_Flag == 0 /should evaluate to true/

E<> (END && (Z_Flag == 1)) /should evaluate to false/
E<> (END && (P_Flag == 0)) /should evaluate to false/
```

![Precedence Chain Constrained before R untimed observer](img/PrecedenceChainConstrained_State_Before_Untimed.png)


#### After Q

```
E<> (END && (Z_Flag == 1)) /should evaluate to false/
E<> (END && (P_Flag == 0)) /should evaluate to false/
```

![Precedence Chain Constrained after Q untimed observer](img/PrecedenceChainConstrained_State_After_Untimed.png)

#### Between Q and R

```
A[] R_Flag == 0 /should evaluate to true/

E<> (EVALUATE && (Z_Flag == 1)) /should evaluate to false/
E<> (EVALUATE && (P_Flag == 0)) /should evaluate to false/
```

![Precedence Chain Constrained between Q and R untimed observer](img/PrecedenceChainConstrained_State_Between_Untimed.png)


#### After Q Until R

```
A[] R_Flag == 0 /should evaluate to true/

E<> (EVALUATE && (Z_Flag == 1)) /should evaluate to false/
E<> (EVALUATE && (P_Flag == 0)) /should evaluate to false/
```

![Precedence Chain Constrained after Q until R untimed observer](img/PrecedenceChainConstrained_State_Until_Untimed.png)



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
