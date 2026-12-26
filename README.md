# Flappy Bird RL

A reinforcement learning project that trains an AI agent to play Flappy Bird using a Deep Q-Network (DQN).

## Project Overview

The agent learns when to flap by interacting with the game environment and using rewards to improve its decisions over time.

## Tech Stack

- Python
- PyTorch
- Gymnasium
- Flappy Bird Gymnasium
- YAML

## Project Structure

```text
FLAPPYBIRD_RL/
├── agent.py
├── dqn.py
├── experience_replay.py
├── game_flappy_bird.py
├── parameters.yaml
└── README.md
```

## Key Components

- **DQN:** Estimates the value of possible actions.
- **Experience replay:** Stores past interactions for training.
- **Agent:** Selects actions and trains the network.
- **Configuration:** Keeps training parameters in `parameters.yaml`.

## Getting Started

Install the project dependencies in a Python virtual environment:

```bash
pip install torch gymnasium flappy-bird-gymnasium pyyaml
```

Review `parameters.yaml` for training settings, then run:

```bash
python agent.py
```

## Learning Goals

- Apply deep reinforcement learning to a game.
- Understand action selection and experience replay.
- Experiment with training parameters.
```