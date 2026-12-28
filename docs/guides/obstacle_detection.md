---
status: incomplete
---

# Obstacles and path planning

Planning a path is easy on an empty field. In a game, other robots move around and get in the way. We notice them in two ways: by
bumping into them (*collision detection*) and by seeing them from a distance (*obstacle detection*). Our teammates also send us
their positions.

## Collision detection

| Module | Detects |
| --- | --- |
| `ArmCollisionDetector2018` | Something blocks an arm. The robot then moves its arms back to become narrower. |
| `BumperCollisionDetector` | A foot bumper is pressed for some time, for example by a fallen robot or a goalpost. |
| `BodyCollisionDetector` | The robot was pushed. |

![Collision detection](../img/obstacle_detection/collision_detection.png)

## Obstacle detection

| Module | Uses |
| --- | --- |
| `UltraSoundObstacleDetector` | Ultrasound sensors |
| `NoGreenObstacleDetector` | Areas of the image that are not green |

We also detect robots in the image with a neural network.

![Obstacle detection](../img/obstacle_detection/obstacle_detection.png)

!!! gap "Missing content"
    - How the detections are combined into one obstacle model
    - How the path planner (`PathPlanner2018`) avoids obstacles
    - Which of these detectors work on the K1
