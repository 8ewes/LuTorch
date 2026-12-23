# LuTorch

An independent, modular neural network framework built from scratch in Luau, designed for machine learning applications within Roblox without external machine learning libraries.

## Features

- Customizable sequential neural network architectures
- Fully connected linear layers
- ReLU and LeakyReLU activation functions
- Forward propagation and backpropagation
- Mean squared error and gradient descent
- Neural network cloning
- Deep reinforcement learning demonstration

## Quick Start

```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local NN = require(ReplicatedStorage.LuTorch.NeuralNetwork) --everything held here so coding feels like PyTorch!

local model = NN.Sequential({
    NN.Linear(2, 8),
    NN.LeakyReLU(),
    NN.Linear(8, 1),
}, 0.01) --neural network architecture, followed with the learning rate at the end.

--forward propagation
local output = model:forward({1, 2})

--backpropagation and parameter optimization
NN.MSELoss(model, {3})
```

## Autonomous NPC Demonstration

To demonstrate LuTorch's capabilities, I created an autonomous NPC that learns to complete four consecutive tasks:

1. Navigate toward a box.
2. Pick up the box.
3. Transport the box to a designated destination.
4. Place the box at the destination.

The agent uses a custom Deep Q-learning implementation that integrates environmental observations, action selection, reward calculation, and neural network training.

![LuTorch NPC Demonstration](demo.png)

[Watch the demonstration video](https://youtu.be/grDDwP4VF4w)

### Reinforcement Learning Features

- Experience replay
- Target networks
- Reward shaping
- Action masking
- Oscillation detection
- Reward exploitation mitigation

Navigation decisions are learned through experience rather than programmed using Roblox's built-in pathfinding service.

## Why 
After spending months studying neural networks, reinforcement learning, and AI, I wanted to bring some of the ideas I once thought were impossible to life. Instead of using existing machine learning libraries, I challenged myself to build my own framework from scratch and apply everything I had learned to something I was already passionate about: Roblox development.

## Author

Nicholas Chou.
