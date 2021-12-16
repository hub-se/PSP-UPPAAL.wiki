* [Description](#description)
* [State-Based Pattern](#state-based-pattern)
* [Event-Based Pattern](#event-based-pattern)

## Description

* [Pattern in the original catalog](http://ps-patterns.wikidot.com/response-chain-property-pattern)
* Structured English Specification: `Scope, if S[<Chain>] [has occurred], then in response [within Time(0)] P eventually holds.`
* `Chain:= [T1, T2, T3]`

## State-Based Pattern

```
How to add an element t4 to the chain:
1. Make END a committed state.
2. Add states 1, 2.
3. Add transition from END to 1, one with guard T4_holds == 0.
4. Add transition from END to 2 with guard T4_holds == 1.
5. Add transition from 1 to 2 with sync T4_reached?.
6. Rename END.
7. Rename 2 to END.
8. If the observer is timed, update timeguards on added transitions and states.
9. Follow scope-specific instructions.
```
### Untimed

#### Globally

`Nothing further to do for adding elelemts to the chain.`

` P --> END `

![Response Chain Globally untimed observer](img/ResponseChainN1_State_Globally_Untimed.png)


#### Before R

```
To add an element to the chain, do the following:
Update the transition to EVALUATE.
```

` A[] not ERROR `

![Response Chain Before untimed observer](img/ResponseChainN1_State_Before_Untimed.png)


#### After Q

`Nothing further to do for adding elelemts to the chain.`

` (Q_held_once == 1 and P) --> END `

![Response Chain After untimed observer](img/ResponseChainN1_State_After_Untimed.png)


#### Between Q and R

```
To add an element to the chain, do the following:
Update the transitions to EVALUATE and ERROR.
```

` A[] not ERROR `

![Response Chain Between untimed observer](img/ResponseChainN1_State_Between_Untimed.png)

#### After Q Until R


```
To add an element to the chain, do the following:
Update the transitions to EVALUATE and ERROR.
```

` P --> END `

![Response Chain Until untimed observer](img/ResponseChainN1_State_Until_Untimed.png)


### Timed

#### Globally

`Nothing further to do for adding elelemts to the chain.`

` P --> END `

![Response Chain Globally timed observer](img/ResponseChainN1_State_Globally_Timed.png)


#### Before R

```
To add an element to the chain, do the following:
Update the transitions to EVALUATE and ERROR.
```

` A[] not ERROR `

![Response Chain Before timed observer](img/ResponseChainN1_State_Before_Timed.png)


#### After Q

`Nothing further to do for adding elelemts to the chain.`

` (Q_held_once == 1 and P) --> END `

![Response Chain After timed observer](img/ResponseChainN1_State_After_Timed.png)


#### Between Q and R

```
To add an element to the chain, do the following:
Update the transitions to EVALUATE and ERROR.
```

` A[] not ERROR `

![Response Chain Between timed observer](img/ResponseChainN1_State_Between_Timed.png)


#### After Q Until R

```
To add an element to the chain, do the following:
Update the transition to EVALUATE.
```

` P --> END `

![Response Chain Until timed observer](img/ResponseChainN1_State_Until_Timed.png)


## Event-Based Pattern

See [here](Event-based-Specification-Patterns-for-UPPAAL).
