# MDPs & Why Deep RL is Hard

To build an RL system, we need a way for the computer brain to talk to the environment.

## 1. The Core Feedback Loop (MDP)
An **MDP (Markov Decision Process)** is just a formal name for the continuous loop between the AI and the game/simulator. 

```mermaid
graph LR
    Agent[AI Agent] -->|1. Takes Action| Env[Environment]
    Env -->|2. Sends New State & Reward| Agent
```