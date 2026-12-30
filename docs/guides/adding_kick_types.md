# Add a kick to the walk

> This needs to be updated for the Booster and its RL Kick policy

The robot can kick while it is walking. The path of the foot during such a kick is defined by a *kick step type*. This page shows how to
add a new one.

You can switch between the existing types while the robot is running: change `forwardKickStepType` of `PathPlanner2018` in the
*Parameter Panel* of RobotControl.

## How a kick is defined

The class `KickType` takes points in time (`t`) and the position of the foot at each of them (`f`). It connects them with a smooth
curve and returns the position with `getX()`, `getY()` and `getZ()`. There is one constructor for kicks in two dimensions (x and z) and
one for three.

## Add the new kick

1. **Name it.** In `WalkRequest.h`, add your type to `KickStepType`:

    ```cpp
    // parameters for the kick steps
    enum KickStepType {
        NORMAL,
        SHORT,
        LONG
    };
    ```

2. **Define the movement.** In `FootTrajectoryGenerator2018.h`, add a `KickType` next to the existing ones:

    ```cpp
    const KickType shortKick = {{0.0, 0.2, 0.5, 0.8, 1.0},
                                {0.0, 0.0, 1.0, 0.2, 0.0},
                                {0.0, 0.125, 0.25, 0.5, 0.75, 0.875, 1.0},
                                {0.0, 0.146, 0.5, 1.0, 0.5, 0.146, 0.0}}; 
    ```

3. **Connect both.** Right below, add your type to the `switch`:

    ```cpp
    inline const KickType& getKickType(WalkRequest::StepControlRequest::KickStepType typeID) const {
        switch (typeID) 
        {
            case WalkRequest::StepControlRequest::NORMAL:
                return defaultKick;
            case WalkRequest::StepControlRequest::SHORT:
                return shortKick;
            case WalkRequest::StepControlRequest::LONG:
                return gewaltKick;
        }

        // this should never be reached
        ASSERT(false);
        return defaultKick;
    }
    ```

4. **Add it to the messages.** In `NaoTHSoccer/Messages/Representations.proto`, add your type **at the end** of the enum. The existing
   numbers must not change, or old logs are read wrongly.

    ```protobuf
    enum KickStepType {
        NORMAL = 0;
        SHORT = 1;
        LONG = 2;
    }
    ```

!!! gap "Missing content"
    - How to test a new kick in simulation and on the robot
    - How to choose good values for the curve
