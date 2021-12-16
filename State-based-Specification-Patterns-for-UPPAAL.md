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

|   | Pattern                                               | Untimed | Timed   | QA* | Tool**|
| -:| ----------------------------------------------------- |:-------:|:-------:|:---:|:-----:|
| 1 | Absence                                               | ✓       | ✓       | ✓   | ✓     |
| 2 | Universality                                          | ✓       | ✓       | ✓   | ✓     |
| 3 | Existence                                             | ✓       | ✓       | ✓   | ✓     |
| 4 | Bounded Existence                                     | ✓       | N/A     | ✓   | ✓     |
| 5 | Recurrence                                            | ✓	      | ✓       | ✓   | ✓     |
| 6 | Response                                              | ✓       | ✓       | ✓   | ✓     |
| 7 | Minimum Duration                                      | N/A     | ✓       | ✓   | ✓     |
| 8 | Maximum Duration                                      | N/A     | ✓       | ✓   | ✓     |
| 9 | Until                                                 | ✓       | ✓       | ✓   | ✓     |
|10 | Constrained Response                                  | ✓       | ✓       |     | ✓     |
|11 | Response Chain: 1 stimulus - N responses              | ✓       | ✓       |     | ✓     |
|12 | Response Chain: N stimuli - 1 response                | ✓       | ✓       |     | ✓     |
|13 | Response Invariance                                   | ✓       | ✓       |     | ✓     |
|14 | Constrained Response Chain: 1 stimulus - N responses  | ✓       | ✓       |     | ✓     |
|17 | Constrained Response Chain: N stimuli - 1 response    | ✓       | ✓       |     | ✓     |
|16 | Precedence                                            | ✓       |(✓)      | --  | ✓     |
|17 | Precedence Chain: N causes - 1 effect                 | ✓       | --      | --  | ✓     |
|18 | Precedence Chain: 1 cause - N effects                 | ✓       | --      | --  | ✓     |
|19 | Constrained Precedence Chain: N causes - 1 effect     | ✓       | --      | --  | ✓     |
|20 | Constrained Precedence Chain: 1 cause - N effects     | ✓       | --      | --  | ✓     |


\* __Quality Assurance__

For each pattern:
* Review correctness of the pattern
* If there are alternatives of solutions (e.g., multiple observers), select __one__ of them to be used in the tool.
  * If there is an observer for used alternative, the corresponding __UPPAAL file__ as well as the __name of the template__ in the UPPAAL model should be named `<pattern name>_State_<scope name>_Timed|Untimed`.
  * Any alternative observer should be named `<pattern name>_State_<scope name>_Timed|Untimed_Alt<n>` where `n` is the number of the alternative starting with `1` while the template name should not have the `Alt` suffix.
  * The image files of observers used in the Wiki should be named identically and consistent to the observer UPPAAL models.
  * Check the folder of observer files (`/observer_templates`) and the folder of images of the Wiki (`/img`) that there are no useless files left for the pattern.
* Observer
  * In the observer model, the instance of the observer should be called `Observer`.
  * If there are time bounds, the lower time bound is named `t1`, the upper time bound is named `t2`. Change observers and queries accordingly (sometimes we used `l`and `u` instead of `t1` and `t2`).
  * If the observer automaton has parameters, remove these parameters and declare global attributes for them in `Declarations` (_not_ in `System declarations`).
  * If the observers uses local variables such as a local clock, these should be declared _locally_.
  * Names of locations of the observer must not contain any `_` except that the `_` comes after a placeholder such as `P` as in `P_happens`. Thus, names such as `SCOPE_OPEN` should be avoided.
  * Check that synchronizations with the system model uses the channels suffixed with `_reached?` and `_left?`, and attributes suffixed with `_holds` and `_held_once`.
* Queries
  * Check that all needed queries are contained in the UPPAAL model. Queries that are not needed should be removed from the model.
  * All queries use the name `Observer` when referring to an observer location: `Observer.<location name>`
  * Placeholders in queries have the prefix `$`, for instance, `$t1` and `$Q`.
* Clean Wiki page of the pattern.
* Create example for testing the pattern with a case study.

\*\* __Tool integration__

For each pattern:
* For the cases that do not require an observer, integrate the formulas in the properties file. In the tool, placeholders must be prefixed by `$`.
* Test the pattern by examples created in the QA step.


***

# Literature

* <a name="Aceto98"></a> Luca Aceto, Augusto Burgueño and Kim G. Larsen [*Model checking via reachability testing for timed automata*](http://dx.doi.org/10.1007/BFb0054177). In: Tools and Algorithms for the Construction and Analysis of Systems. TACAS 1998. Lecture Notes in Computer Science, vol 1384. Springer, Berlin, Heidelberg.
* <a name="Aceto03"></a> Luca Aceto, Patricia Bouyer, Augusto Burgueño, Kim G Larsen: [*The power of reachability testing for timed automata*](http://www.sciencedirect.com/science/article/pii/S0304397502003341), Theoretical Computer Science, Volume 300, Issue 1, 2003, Pages 411-475.
* <a name="Autili"></a> Marco Autili, Lars Grunske, Markus Lumpe, Patrizio Pelliccione and Antony Tang: [*Aligning Qualitative, Real-Time, and Probabilistic Property Specification Patterns Using a Structured English Grammar*](http://dx.doi.org/10.1109/TSE.2015.2398877). IEEE TSE Vol. 41, No. 7, 2015.
* <a name="Dwyer"></a> Matthew B. Dwyer, George S. Avrunin, and James C. Corbett: [*Patterns in property specifications for finite-state verification*](http://dx.doi.org/10.1145/302405.302672). In International conference on Software engineering (ICSE '99). ACM, 411-420.
* <a name="Gruhn"></a> Volker Gruhn and Ralf Laue: [*Patterns for Timed Property Specifications*](https://doi.org/10.1016/j.entcs.2005.10.035). In Electronic Notes in Theoretical Computer Science 153 (2006) 117–133
* <a name="Havelund99"></a> Klaus Havelund, Kim Guldstrand Larsen, and Arne Skou: [*Formal Verification of a Power Controller Using the Real-Time Model Checker UPPAAL*](https://dx.doi.org/10.1007/3-540-48778-6_17). In Formal Methods for Real-Time and Probabilistic Systems. ARTS 1999. Lecture Notes in Computer Science, vol 1601. Springer, 277-298
* <a name="Konrad"></a> Sascha Konrad and Betty H. C. Cheng. [*Real-time specification patterns*](http://dx.doi.org/10.1145/1062455.1062526). In ICSE'05. ACM, 372-381
