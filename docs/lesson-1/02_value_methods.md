# Value-Based Methods: DQN

The easiest way to start with Deep RL is **DQN (Deep Q-Network)**. This is the exact algorithm Google DeepMind used to play classic Atari 2600 video games.

## 1. How DQN Works
Instead of a human telling the AI what to do, we feed raw game pixels into a Neural Network. The network outputs a score for every possible button it can press.

To stop the AI from crashing and forgetting everything, engineers use two clever tricks:

### Trick A: The Experience Replay (Memory Pool)
* **The Problem:** If the AI only learns from what is happening *right now*, it gets hyper-focused and forgets the past.
* **The Fix:** We save all the AI's memories into a big storage pool. During training, we grab a random mix of old and new memories to train the network. It's like shuffling a deck of cards so the data isn't predictable.

### Trick B: Fixed Target Networks
* **The Problem:** The AI tries to calculate its score targets using a network that is actively changing. It's like trying to shoot a basketball at a hoop that keeps moving around.
* **The Fix:** We make a temporary copy of the hoop (the network) and freeze it in place. The AI aims at the frozen hoop for a while, and we only update its position once every few thousand steps.