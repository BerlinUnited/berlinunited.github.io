# XabslEditor

XabslEditor is our editor for XABSL, the language in which we write the behavior of our robots. It highlights the code, checks the
syntax and draws each behavior as a graph of its states.

To learn how our behavior works, read the [team report](../teamreport/behavior.md).

## Start XabslEditor

XabslEditor has its own repository and needs Java 11 or newer:

```sh
git clone https://github.com/BerlinUnited/xabsleditor.git
cd xabsleditor
./gradlew run
```

On Windows, use `gradlew.bat`. To use another Java version than the rest of your system, set `JAVA_HOME` as described for
[RobotControl](rc.md#start-robotcontrol).

## Open a behavior

Our behavior is in `naoth-2020`, in this folder:

```text
NaoTHSoccer/Source/Cognition/Modules/Behavior/XABSLBehaviorControl
```

Open a file from it, for example `Options/Roles/role_default.xabsl`. The code is on the left. The graph on the right has one node for
each `state` in the code.

!!! tip "Find out why a robot did something"
    The robot records its behavior during a game. Compare the recorded states with the graph to see how it got into a situation.

!!! gap "Missing content"
    - An overview of our current behavior: which option is active when, for example before kick-off or while idle
    - How to use symbols
    - How to compile a behavior and send it to a robot
