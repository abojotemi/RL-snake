# RL Snake 🐍🤖

A Reinforcement Learning agent that learns to play the classic Snake game from scratch. This project features a custom-built Neural Network library implemented using NumPy, without relying on high-level DL frameworks like PyTorch or TensorFlow.

## 🌟 Features

- **Reinforcement Learning**: Uses Deep Q-Learning (DQN) to train the agent.
- **Custom Neural Network**: A fully functional Neural Network implementation built from the ground up using NumPy (supports Dense layers, ReLU, Softmax, MSE Loss, etc.).
- **Interactive Visualization**: The game is rendered using `pygame-ce`, allowing you to watch the agent learn in real-time.
- **Experience Replay**: The agent learns from past experiences to improve stability and convergence.

## 🛠️ Installation

1.  **Clone the repository** (if you haven't already):
    ```bash
    git clone <repository-url>
    cd RL-snake
    ```

2.  **Install Dependencies**:
    This project requires Python 3.12+. You can install the required packages using pip:
    ```bash
    pip install numpy pygame-ce
    ```

## 🚀 Usage

To start the training process and watch the agent play, simply run the `main.py` script:

```bash
python main.py
```

The game window will open, and you will see the snake attempting to eat the food. Initially, the movements will be random, but as the agent explores and learns from rewards/penalties, it will become better at the game.

## 📂 Project Structure

- **`main.py`**: The entry point of the application. It handles the game loop, renders the game using Pygame, and coordinates the agent's actions.
- **`agent.py`**: Contains the `Agent` class which defines the Q-Learning logic, memory management (Experience Replay), and the training loop.
- **`nn.py`**: The heart of the custom Deep Learning framework. It contains classes for `Dense` layers, Activations (`ReLU`, `Softmax`), Loss functions, and the `Sequential` model.
- **`helper.py`**: Utility functions and constants for the game (screen size, colors, asset loading).
- **`Graphics/` & `Font/`**: Assets used for rendering the game.

## 🧠 How it Works

The agent makes decisions based on the current **State** of the game.

### State
The state is a vector representing the environment, including:
- Danger direction (Straight, Right, Left)
- Current direction of the snake
- Relative location of the food

### Action
The neural network outputs an action:
- `[1, 0, 0]` -> Keep Straight
- `[0, 1, 0]` -> Turn Right
- `[0, 0, 1]` -> Turn Left

### Reward System
- **+10**: Eating food 🍎
- **-10**: Game Over (hitting wall or self) 💀
- **0**: Standard move

The agent uses the **Bellman Equation** to update its Q-values and minimize the loss between predicted Q-values and target Q-values.
