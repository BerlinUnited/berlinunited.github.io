# Train the K1 to walk

Booster provides the training environment [Booster Gym](https://github.com/BoosterRobotics/booster_gym) for walking with
reinforcement learning. It runs on NVIDIA's Isaac Gym.

You can follow the instructions in that repository, which use conda. The steps below do the same with uv.

!!! warning "Don't use conda on our lab servers"
    Use the uv setup there.

## Install

```sh
mkdir rl_walk && cd rl_walk
uv init --python 3.8
uv sync
uv pip install torch==2.0.1 torchvision==0.15.2 torchaudio==2.0.2 --index-url https://download.pytorch.org/whl/cu118

# Isaac Gym
wget https://developer.nvidia.com/isaac-gym-preview-4
tar -xzvf isaac-gym-preview-4
cd isaacgym/python
uv pip install -e .
uv add numpy==1.21.6
cd ../..

# Booster Gym
git clone https://github.com/BoosterRobotics/booster_gym.git
cd booster_gym
uv pip install -r requirements.txt
```

## Train

```sh
uv run train.py --task=T1 --headless=True
```

!!! gap "Missing content"
    - The example trains the T1, another robot from Booster. How do we train the K1?
    - How to watch a trained policy in simulation
    - How to run a trained policy on the robot
