# Representation-of-a-Real-World-Problem-as-a-Markov-Decision-Process


## Aim

To represent a Smart Parking System as a Markov Decision Process (MDP) by defining its states, actions, transition probabilities, rewards, and implementing the MDP using Python.
---

## Problem Statement

### Problem Description

A Smart Parking System helps drivers find available parking spaces in a parking facility. The system continuously monitors the occupancy of different parking zones and directs incoming vehicles to the most suitable parking area. The objective is to maximize parking efficiency, reduce traffic congestion inside the parking lot, and minimize the number of drivers leaving without finding a parking space.

---
## MDP Components

A Markov Decision Process is represented as:

$$
MDP = (S, A, P, R, \gamma)
$$

Where:

| Symbol | Meaning |
|---|---|
| $S$ | Set of states |
| $A$ | Set of actions |
| $P$ | Transition probability function |
| $R$ | Reward function |
| $\gamma$ | Discount factor |

---

## State Space

The possible states of the parking system are:

```text
S = {
    Many Parking Spaces Available,
    Few Parking Spaces Available,
    Parking Full
}
```



---
## Sample State

Current State = Few Parking Spaces Available



---

## Action Space

The parking system can perform the following actions:

```text
A = {
     Direct Vehicle to Zone A,
    Direct Vehicle to Zone B,
    Suggest Alternate Parking
}
```


---

## Sample Action

Action = Direct Vehicle to Zone A

---

## Transition Probability

The transition probability explains how the environment moves from one state to another after an action is taken.

General form:

$$
P(s' \mid s,a)
$$

This means:

> Probability of reaching next state $s'$ after taking action $a$ in current state $s$.


---

## Reward Function

The reward function defines the feedback received by the agent after taking an action.

General form:

$$
R(s,a,s')
$$



---
## Graphical Representation

print("Name: Hanshika Varthini R")
print("Register Number: 212223240046\n")

# States
states = [
    "Many Parking Spaces Available",
    "Few Parking Spaces Available",
    "Parking Full"
]

# Actions
actions = [
    "Direct to Zone A",
    "Direct to Zone B",
    "Suggest Alternate Parking"
]

# Transition Probabilities
transition_probability = {
    ("Many Parking Spaces Available", "Direct to Zone A"):
        ("Few Parking Spaces Available", 0.80),

    ("Many Parking Spaces Available", "Direct to Zone B"):
        ("Many Parking Spaces Available", 0.20),

    ("Few Parking Spaces Available", "Direct to Zone A"):
        ("Parking Full", 0.70),

    ("Few Parking Spaces Available", "Direct to Zone B"):
        ("Few Parking Spaces Available", 0.30),

    ("Parking Full", "Suggest Alternate Parking"):
        ("Parking Full", 1.00)
}

# Rewards
```

rewards = {
    "Driver Parks Successfully": 15,
    "Reduced Congestion": 10,
    "Driver Redirected Successfully": 5,
    "Driver Leaves Without Parking": -10
}

discount_factor = 0.9

print("States:")
for state in states:
    print("-", state)

print("\nActions:")
for action in actions:
    print("-", action)

print("\nTransition Probabilities:")
for key, value in transition_probability.items():
    print(f"{key} -> {value}")

print("\nRewards:")
for key, value in rewards.items():
    print(f"{key}: {value}")

print("\nDiscount Factor:", discount_factor)
```


## Output

<img width="1024" height="591" alt="image" src="https://github.com/user-attachments/assets/d0689749-048d-42b1-88f2-2938217d371a" />


## Result

The Smart Parking System was successfully represented as a Markov Decision Process (MDP).


