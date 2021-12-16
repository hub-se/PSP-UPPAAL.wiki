* [Description](#description)
* [State-Based Pattern](#state-based-pattern)
* [Event-Based Pattern](#event-based-pattern)

## Description

* [Pattern in the original catalog](http://ps-patterns.wikidot.com/precedence-chain-property-pattern)
*	Structured English Specification:
`Scope, if S [has occurred] and afterwards [<Chain>] [hold] then it must have been the case that P [has occurred] [ Interval(S) ] before S [holds].`
* `Chain := [T1, T2, T3]`

## State-Based Pattern

To add an element `T4` to the chain, do the following:
```
1. Turn state END into committed state
2. Add a new states: 0, 1.
3. Add transition from END to 0 with guard T4_holds == 1.
4. Add transition from END to 1 with guard T4_holds == 0.
5. Add transition from 1 to 0 with sync T4_reached?.
6. Add missing transitions for individual scope.
7. Delete name END.
8. Rename 0 to END.
```

### Untimed

#### Globally
`A[] END imply P_Flag == 1`

```
Nothing more to do for adding objects to the chain.
```

![Precedence Chain globally untimed](img/PrecedenceChain1N_State_Globally_Untimed.png)


#### Before R
```
A[] EVALUATE imply P_Flag
A[] R_Flag == 0
```

```
For adding objects to the chain:
Delete transition from END to EVALUATE.
Add transistion with sync R_reached? from 0 to EVALUATE.
Add state 2 as committed state.
Add transition from 1 to 2 with sync R_reached? and update R_Flag = 1.
Add transition from 2 to 1.
```

![Precedence Chain before untimed](img/PrecedenceChain1N_State_Before_Untimed.png)


#### After Q
`A[] END imply P_Flag == 1`

```
Nothing more to do for adding objects to the chain.
```

![Precedence Chain after untimed](img/PrecedenceChain1N_State_After_Untimed.png)

#### Between Q and R
```
A[] R_Flag == 0
A[] END imply P_Flag == 1
```

```
For adding objects to the chain:
Same procedure as in scope Before R
```

![Precedence Chain between untimed](img/PrecedenceChain1N_State_Between_Untimed.png)


#### After Q and until R
```
A[] R_Flag == 0
A[] EVALUATE imply P_Flag == 1
```

```
For adding objects to the chain:
Same procedure as in scope Before R
```

![Precedence Chain until untimed](img/PrecedenceChain1N_State_Until_Untimed.png)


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
