> CS4278 - Assignment 2: Deep Reinforcement Learning

# Classic-Control-DQN

![Demo agents](https://github.com/BaguetteJet/Classic-Control-DQN/releases/download/v2.0.1/demo_agents.gif)

## Introduction

The objective of this assignment was to implement a **Reinforcement Learning** (RL) agent using a **Deep Q Network** (DQN).

**MountainCar-v0** was chosen because of its simple setup and challenging problem. 

A car sits in a sinusoidal valley and cannot climb the steep hill directly. It must move left and right to build enough momentum to climb the right side wall and reach the goal. The state space is continuous (position, velocity), while the action space is discrete (left, none, right). A constant reward of -1 is provided at each time step, encouraging the agent to reach the goal in as few steps as possible. However, this reward provides no immediate information between beneficial and detrimental actions, requiring the agent to learn their long term consequences.

> Get started by following [`GUIDE.md`](docs/GUIDE.md)
