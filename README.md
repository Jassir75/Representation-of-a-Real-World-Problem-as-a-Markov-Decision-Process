# Representation-of-a-Real-World-Problem-as-a-Markov-Decision-Process


## Aim
To identify a real-world sequential decision-making problem and represent it as a Markov Decision Process (MDP) by defining its states, actions, transition probabilities, rewards, and discount factor, and implementing the model in Python.


Example:

> To identify a real-world sequential decision-making problem and represent it formally as a Markov Decision Process by defining its states, actions, rewards, transitions, and Python representation.

---

## Problem Statement

### Problem Description

Traffic congestion at road intersections causes delays, fuel waste, and increased pollution. A fixed-duration traffic signal may not respond well when traffic density changes. This project represents an adaptive traffic signal controller as an MDP. The controller observes the current traffic-density category and chooses a green-light duration. Traffic conditions then change probabilistically, and the controller receives a reward that reflects how suitable its decision was.

The probabilities and rewards in this educational example are illustrative assumptions, not measurements from a real intersection.

---

## MDP Components

A Markov Decision Process is represented as:

\[
MDP = (S, A, P, R, \gamma)
\]

- **S — States:** traffic density (`Low`, `Medium`, `High`).
- **A — Actions:** choose `Short Green` or `Long Green`.
- **P — Transition probabilities:** probability of each next traffic state given the current state and chosen action.
- **R — Reward function:** immediate feedback for the chosen action in the current traffic state.
- **γ — Discount factor:** `0.90`, giving importance to future rewards as well as immediate rewards.

## State Space

\[
S = \{Low, Medium, High\}
\]

- **Low:** few vehicles are waiting.
- **Medium:** a moderate queue of vehicles is waiting.
- **High:** a long queue or heavy congestion is present.

```text
S = {
    State 1: Low traffic density,
    State 2: Medium traffic density,
    State 3: High traffic density,
    State 4: Very high traffic density
}
```

## Sample State

`High` is a sample state. It means that the intersection currently has heavy traffic and the controller should consider allowing more vehicles to pass.

---

## Action Space

\[
A = \{Short\ Green, Long\ Green\}
\]

- **Short Green:** provide a shorter green-light interval.
- **Long Green:** provide a longer green-light interval.

Example format:

```text
A = {
    Action 1,
    Action 2,
    Action 3,
    ...
}
```


---

## Sample Action

When the current state is `High`, the controller may select `Long Green` to allow more queued vehicles to pass through the intersection.

---

## Transition Probability

The transition probability is :

\[
P(s' \mid s,a)
\]

It is the probability of reaching next state `s'` after taking action `a` in current state `s`. The model uses the following illustrative transitions:

| Current state | Action | Next Low | Next Medium | Next High |
|---|---|---:|---:|---:|
| Low | Short Green | 0.70 | 0.25 | 0.05 |
| Low | Long Green | 0.85 | 0.13 | 0.02 |
| Medium | Short Green | 0.20 | 0.60 | 0.20 |
| Medium | Long Green | 0.45 | 0.45 | 0.10 |
| High | Short Green | 0.05 | 0.35 | 0.60 |
| High | Long Green | 0.20 | 0.55 | 0.25 |

Each row sums to 1.0, representing all possible next traffic states for that state-action pair.

---

## Reward Function

The reward function is represented by `R(s,a)`. The example rewards are:

| Current state | Short Green | Long Green |
|---|---:|---:|
| Low | 5 | 3 |
| Medium | 1 | 6 |
| High | -5 | 8 |

Positive rewards represent a useful signal decision for the current traffic condition. A negative reward represents a poor decision that may leave congestion unresolved. The values are selected for demonstration and can be calibrated using actual traffic data.

General form:

$$
R(s,a,s')
$$



---

## Graphical Representation

A simplified conceptual diagram is:

```text
                 Short/Long Green
        +--------------------------------+
        |                                v
   +---------+                       +---------+
   |   LOW   | <---- transitions --->| MEDIUM  |
   +---------+                       +---------+
        ^                                ^
        |                                |
        +-----------+  +-----------------+
                    v  v
                  +--------+
                  |  HIGH  |
                  +--------+

The transition probabilities determine the likelihood of each next state.
The reward depends on the current state and selected action.
```
## Python Representation

The complete implementation is in `main.py`. Python lists and dictionaries represent the states, actions, transition probabilities, rewards, and discount factor. The program also checks that every state-action transition distribution sums to 1.0 before printing the model.

---
## Output

Write your Python output here.


---

## Result

Write your result here.



---

