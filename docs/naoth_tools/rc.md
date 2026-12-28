# RobotControl

RobotControl is our program for watching and debugging robots. It shows what a robot sees and thinks, such as camera images, its
position and its behavior. It can also change parameters while the robot is running.

The dialogs are described with screenshots in the [team report](../teamreport/debugging.md#robotcontrol).

## Start RobotControl

You need Java 21. RobotControl is part of `naoth-2020`:

```sh
cd <naoth-2020>/RobotControl
./gradlew
```

On Windows, use `gradlew.bat`.

??? tip "Use another Java version than the rest of your system"
    1. Download [JDK 21](https://adoptium.net/temurin/releases/?version=21) and unpack it, for example to `~/.local`.
    2. Start RobotControl with the path to it:

        ```sh
        JAVA_HOME=~/.local/<jdk folder> ./gradlew
        ```

If a window stays grey or looks too small, see [known issues](../guides/setup/naoth_code_setup.md#java).

## Connect to a robot

Press ++ctrl+k++ and enter the address of the robot. The port is `5401`. To connect to a simulator on your computer, use
`localhost`.

## Find a dialog

Press ++alt+f++ and type its name. On a Mac, press ++option+f++.

| Dialog | Use it to |
| --- | --- |
| Image | See what the top and bottom camera see |
| Field Viewer | See where the robots think they are |
| Plot 2D | Plot values over time. The code has to send them, or you switch them on in *Debug Requests*. |
| Debug Requests | Switch debug drawings and outputs on and off |
| Parameter Panel | Change parameters of the running program |
| Representations | Read the data that modules exchange |
| Logfile Inspector | Look through a log without a simulator |

!!! gap "Missing content"
    - The dialogs in the menus *Log*, *Status* and *Tools*
    - How RobotControl talks to the robot, and how to write a new dialog

## Replay the team communication

Robots send messages to their teammates during a game. From a recorded team communication log you can see what each robot knew and
where it thought it was.

1. Open the dialog *TeamCommLogViewer* and open a log in it.

    ![Open a log in the TeamCommLogViewer](../img/screenshot_open_teamcommlog.png)

2. Open the *Field Viewer* and the *TeamCommViewer* next to each other.
3. Click the log button in the *Field Viewer* **first**, then **Listen to TeamComm** in the *TeamCommViewer*. It only works in this
   order.

    ![Field Viewer and TeamCommViewer next to each other](../img/screenshot_teamcomm_fieldviewer.png)

4. Go back to the *TeamCommLogViewer* and click play. You see the current message on the left and the robots on the field on the
   right.

    ![Replaying the team communication](../img/screenshot_play_teamcomm.png)

The positions are what the robots reported, so you also see when a robot was wrong about where it is.
