# Patterns

The following specification patterns follow a **state-based formalism**, that is, we specify properties in terms of states.

## Occurrence
Occurrence patterns detail the circumstances for a given state to arise during system execution.

* [Absence Property Pattern](Absence-Property-Pattern)
* [Universality Property Pattern](Universality-Property-Pattern)
* [Existence Property Pattern](Existence-Property-Pattern)
* [Bounded Existence Property Pattern](Bounded-Existence-Property-Pattern)
* [Recurrence Property Pattern](Recurrence-Property-Pattern)

### Duration
* [Minimum Duration](Minimum-Duration)
* [Maximum Duration](Maximum-Duration)

## Order
Order patterns describe the relative sequences in which multiple states can occur during system execution.

### Precedence
* [Precedence Property Pattern](Precedence-Property-Pattern)
* [Precedence Chain Property Pattern 1 Cause N Effects](Precedence-Chain-Property-Pattern-1-Cause-N-Effects)
* [Precedence Chain Property Pattern N Causes 1 Effect](Precedence-Chain-Property-Pattern-N-Causes-1-Effect)
* [Constrained Precedence Chain Property Pattern 1 Cause N Effects](Constrained-Precedence-Chain-Property-Pattern-1-Cause-N-Effects)
* [Constrained Precedence Chain Property Pattern N Causes 1 Effect](Constrained-Precedence-Chain-Property-Pattern-N-Causes-1-Effect)

### Response
* [Response Property Pattern](Response-Property-Pattern)
* [Constrained Response Property Pattern](Constrained-Response-Property-Pattern)
* [Response Chain Property Pattern 1 Stimulus N Responses](Response-Chain-Property-Pattern-1-Stimulus-N-Responses)
* [Response Chain Property Pattern N Stimuli 1 Response](Response-Chain-Property-Pattern-N-Stimuli-1-Response)
* [Constrained Response Chain Property Pattern 1 Stimulus N Responses](Constrained-Response-Chain-Property-Pattern-1-Stimulus-N-Responses)
* [Constrained Response Chain Property Pattern N Stimuli 1 Response](Constrained-Response-Chain-Property-Pattern-N-Stimuli-1-Response)
* [Response Invariance Property Pattern](Response-Invariance-Property-Pattern)

### Until
* [Until Property Pattern](Until-Property-Pattern)



# Verification

To enable the verification with UPPAAL, we use the observer or flag techniques (see discussion [here](Specification-Patterns-for-UPPAAL)).
* For the observer technique, we adjust the system model to emit events when the system enters or leaves state `X`, that is, `X_reached` or `X_left` is respectively sent through broadcast channels to the observer.
* An observer may have a local clock `c`.
* For the flag technique, we adjust the system model by adding a global variable `X_holds` that is set to `1` when the system enters state `X` and that is set to `0` when the system leaves state `X`. Consequently, we can check whether `X_holds == 1` or `X_holds == 0` in a formula and especially in guards of the observers.
* For the flag technique, we adjust the system model by adding a global variable `X_held_once = 0` (i.e., it is initialized with `0`) that is set to `1` iff state `X` has been reached. When leaving state `X`, the variable is not reset such that it provides information whether the state `X` has been reached once yet or not.


# Status

For each pattern for either the untimed or timed version, we consider five scopes.

|   | Pattern                                               | Untimed | Timed   |
| -:| ----------------------------------------------------- |:-------:|:-------:|
| 1 | Absence                                               | ✓       | ✓       |
| 2 | Universality                                          | ✓       | ✓       |
| 3 | Existence                                             | ✓       | ✓       |
| 4 | Bounded Existence                                     | ✓       | N/A     |
| 5 | Recurrence                                            | ✓	      | ✓       |
| 6 | Response                                              | ✓       | ✓       |
| 7 | Minimum Duration                                      | N/A     | ✓       |
| 8 | Maximum Duration                                      | N/A     | ✓       |
| 9 | Until                                                 | ✓       | ✓       |
|10 | Constrained Response                                  | ✓       | ✓       |
|11 | Response Chain: 1 stimulus - N responses              | ✓       | ✓       |
|12 | Response Chain: N stimuli - 1 response                | ✓       | ✓       |
|13 | Response Invariance                                   | ✓       | ✓       |
|14 | Constrained Response Chain: 1 stimulus - N responses  | ✓       | ✓       |
|17 | Constrained Response Chain: N stimuli - 1 response    | ✓       | ✓       |
|16 | Precedence                                            | ✓       | ✓       |
|17 | Precedence Chain: N causes - 1 effect                 | ✓       | --      |
|18 | Precedence Chain: 1 cause - N effects                 | ✓       | --      |
|19 | Constrained Precedence Chain: N causes - 1 effect     | ✓       | --      |
|20 | Constrained Precedence Chain: 1 cause - N effects     | ✓       | --      |
