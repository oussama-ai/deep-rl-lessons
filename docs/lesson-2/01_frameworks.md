# AI Frameworks: General Overview

As an engineer, you don't build neural networks from scratch. You use established software frameworks. Here is a simple look at the major tools used in the industry today:

## The Big Three Frameworks

| Framework | Who made it | What it's best for | Student Vibe |
| :--- | :--- | :--- | :--- |
| **PyTorch** | Meta (Facebook) | Fast coding, easy debugging, most popular in research. | Highly recommended, very friendly code. |
| **TensorFlow / Keras** | Google | Great for large enterprise servers and production. | Clean and structured, but a bit rigid. |
| **JAX** | Google Research | Extreme speed. Uses pure math functions to run super fast. | Advanced, but amazing for parallel computing. |

## Which one should an RL Engineer pick?
For standard assignments, **PyTorch** is the undisputed king because packages like *Stable-Baselines3* let you train an RL model in just 5 lines of code. 

However, if you need to simulate 10,000 environments at the exact same time, companies are moving to **JAX** because it forces the hardware to run at maximum speed.