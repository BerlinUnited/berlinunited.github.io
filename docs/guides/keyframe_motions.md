# Keyframe motions

Some motions, most importantly standing up, are not calculated but played back from a list of poses. Each pose is a *keyframe*,
and a *transition* says how long the robot takes from one keyframe to the next.

The files end in `.mef` and are in the `motionnet` folder of a platform, for example `NaoTHSoccer/Config/platform/Nao/motionnet`.

## File format

```text
nao

# a comment
HeadYaw;
HeadPitch;
...

keyframe;<id>;<x>;<y>;<one angle per joint>
...

transition;<from id>;<to id>;<duration>;<condition>
...
```

The parts must be in this order:

1. **`nao`** in the first line. Files without it are rejected.
2. **Joint names**, one per line, each followed by a semicolon. The names must match those in `JointData`. Names the parser
   doesn't know are skipped.
3. **Keyframes.** `x` and `y` are only the position in the motion editor. The angles are in degrees and in the same order as the
   joint names.
4. **Transitions.** The duration is in milliseconds.

The robot starts with the first keyframe in the file. It moves there at a limited speed, so this first step takes longer the further
away the robot is.

### Conditions

After each keyframe the robot looks for a transition that starts there. The condition decides which one it takes:

| Condition | Taken |
| --- | --- |
| `run` | While the behavior still requests this motion |
| `stop` | As soon as the behavior requests another motion |
| `*` | Always, unless a transition with a matching `run` or `stop` exists |

If no transition fits, the motion is finished.

A motion that should hold a pose has a `run` transition from the keyframe to itself. It ends when the behavior asks for something
else.

!!! gap "Missing content"
    - How to use the motion editor
    - How to develop and test a new motion without damaging the robot
    - Whether and how we use keyframes on the K1
