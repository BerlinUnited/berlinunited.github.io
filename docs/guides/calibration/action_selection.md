# Tune the action selection

The robot decides which kick to use by simulating the result of each one. RobotControl can draw these simulations, so you can see
what changing a parameter does. The team report explains
[how the action selection works](../../teamreport/modeling.md#simulation-based-selection-of-actions).

## Set up the visualization

1. Connect [RobotControl](../../naoth_tools/rc.md) to a robot, the LogSimulator or the DummySimulator. It makes no difference which
   one you use.
2. In *Module Configuration*, enable **Cognition → Modeling → StaticDebugModelProvider**. You can now set the position of the robot
   and the ball yourself.
3. In *Debug Requests*, enable `drawRobotOnField` under **StaticDebugModelProvider** and the kicks under
   **Simulation → ActionTarget**.
4. In the *Field Viewer*, click **Receive**.

It should look like this:

![Simulated kicks in RobotControl](../../img/calibration/action_selection_robotcontrol.png)

Each dot is one simulated kick. The color shows where the ball ends up:

- **Cyan:** on the field
- **Magenta:** in the opponent's goal
- **Red:** outside the field

## Change something

- Move the robot and the ball in the *Modify* dialog.
- Change the parameters of the action selection in the *Parameter Panel*. They only have an effect if the debug request
  `useParameters` is enabled.

!!! note
    The simulators use the field size from the scheme that is set in `scheme.cfg`, by default `NaoTHLabor`. All decisions depend
    on it.
