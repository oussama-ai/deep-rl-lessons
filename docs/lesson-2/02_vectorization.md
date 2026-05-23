# The Simulation Bottleneck

In standard AI, training speed depends entirely on your GPU. In Reinforcement Learning, **the CPU is often your biggest enemy.**

## 1. The GPU Starvation Problem
The simulation game runs on your computer's **CPU**, but the AI learning happens on your **GPU**. 

Because CPUs are much slower than GPUs, the GPU finishes its calculations instantly and then sits around doing nothing, waiting for the CPU to finish running the next frame of the game.

```mermaid
sequenceDiagram
    CPU->>GPU: Here is the game frame
    Note over GPU: GPU calculates instantly!
    GPU->>CPU: Here is my action
    Note over CPU: CPU takes a long time to run the next frame...
    Note over GPU: GPU is idling/wasting time
```