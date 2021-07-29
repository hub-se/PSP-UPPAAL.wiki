# Property Specification Patterns for UPPAAL

The following property specification patterns follow a state-based formalism, that is, properties related to the locations of the timed automata.
For each pattern, either the untimed or timed version, we consider five scopes: Globally, Before R, After Q, Between Q and R, and Between Q and R.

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


# Status of the catalog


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
|15 | Constrained Response Chain: N stimuli - 1 response    | ✓       | ✓       |
|16 | Precedence                                            | ✓       | ✓       |
|17 | Precedence Chain: N causes - 1 effect                 | ✓       | --      |
|18 | Precedence Chain: 1 cause - N effects                 | ✓       | --      |
|19 | Constrained Precedence Chain: N causes - 1 effect     | ✓       | --      |
|20 | Constrained Precedence Chain: 1 cause - N effects     | ✓       | --      |
