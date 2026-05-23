# Actor-Critic & PPO

While DQN is great for simple button presses, it struggles with smooth, continuous actions (like steering a car 12.5 degrees or controlling a robot arm). For that, we use Policy-based methods.

## 1. The Actor-Critic Split
Instead of one big network doing everything, we split the job between two cooperative networks:

```mermaid
graph TD
    State[Current State] --> Actor[Actor Network]
    State --> Critic[Critic Network]
    Actor -->|Chooses Action| Action[Take Action]
    Critic -->|Rates the Action| Feedback[Was it good or bad?]
```