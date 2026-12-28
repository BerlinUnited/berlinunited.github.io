# Work with logs

Look at what a robot recorded: in RobotControl, by replaying the log as if it was a real robot, or with Python.

What the robots record is described in [How robots record logs](../logging.md).

## Get a log

**In the browser:** all logs and videos are on [logs.naoth.de](https://logs.naoth.de/). You can only read them there.

**With SSH:** on the servers of the institute, the logs are in `/vol/repl261-vol4/naoth/logs`:

```sh
ssh naoth@gruenau6.informatik.hu-berlin.de
```

You need an SSH key for this. Create one with `ssh-keygen` (on Windows in Cygwin) and send the **public** key to somebody on the team who
already has access. They add it to `authorized_keys` in `/vol/home-vol1/wissen/naoth/.ssh`.

## Which way to choose

| You want to | Use |
| --- | --- |
| Look through images and sensor data quickly | [Logfile Inspector](#look-through-a-log) |
| Run our code on the recorded data | [LogSimulator](#replay-a-log) |
| Analyze many frames or logs | [Python](#read-a-log-with-python) |

For the first two you need [RobotControl](../../naoth_tools/rc.md#start-robotcontrol). For the LogSimulator, you also have to
[build our code](../setup/naoth_code_setup.md#clone-and-build).

## Look through a log

1. Open RobotControl and disconnect from any robot. Turn off **Main → Enforce Connection**, or it asks for a robot every time you open
   a dialog.
2. Press ++alt+f++ (on a Mac ++option+f++) and search for *Inspector*. Drag the **LogfileInspector** to the bottom of the window.
3. Drag the log into the LogfileInspector.
4. To see images, open **View → Image** and press **Receive Top** or **Receive Bottom**. Move the slider to go through the frames.

    ![Move through the log with the slider](img/rc_loginspector_image_viewer.png)

5. To see other data, open **Status → Representations (FX)**, choose the tab **Log** and select a representation.

    ![Choose a representation in the Log tab](img/rc_loginspector_representations.png)

## Replay a log

The LogSimulator plays a log and behaves like a robot, so that you can connect to it and test changes to the code.

1. Start the LogSimulator. To try it, use this [example log](https://logs.naoth.de/2017-08-RC17/logs/far_ball_issue/rc17_ball_far.log).

    ```sh
    cd <naoth-2020>/NaoTHSoccer
    ./dist/Native/logsimulator /path/to/game.log
    ```

2. In this terminal, press ++p++ to play and ++l++ to repeat the log. The other keys are shown there as well.
3. In RobotControl, press ++ctrl+k++ and connect to `localhost` with the port `5401`.

    ![Connect to localhost](img/rc_connect.jpg)

4. Open **View → Image** and press **Receive Top** or **Receive Bottom**.

    ![Image from the log](img/rc_imageviewer.jpg)

5. To draw on the images, for example the ball or all pixels detected as green, switch on debug requests in **Debug → DebugRequest**.

    ![Green pixels drawn on the image](img/rc_imagedrawings.jpg)

    *Left: the debug requests for green pixels are on. Right: the parameters.*

Other data is in **Status → Representations**.

## Read a log with Python

### Install our package

```sh
cd <naoth-2020>/Utils/py
pip install -e naoth
```

??? question "A log can't be read"
    The Python package needs to know the format of every message. The files for this are in `Utils/py/naoth/naoth/pb`. If somebody changed
    a `.proto` file, generate them again:

    ```sh
    cd <naoth-2020>/NaoTHSoccer/Make
    premake5 --protoc
    ```

### How a log is structured

A log is a list of **frames**. Each frame has a number and contains **representations**, for example an image or the detected balls. You
get a representation by its name.

```text
game.log
├── frame 0
│   ├── FrameInfo
│   └── ...
├── frame 1
│   ├── FrameInfo
│   └── ...
└── ...
```

### List what a frame contains

The examples use this
[game log from the RoboCup 2019](https://logs.naoth.de/2019-07-02_RC19/2019-07-04_11-00-00_Berlin%20United_vs_NaoDevils_half1/game_logs/3_93_Nao0212_190704-1112/game.log).
Save it as `game.log` next to your script.

```py
from naoth.log import Reader

# open the logfile
with Reader('game.log') as reader:
    
    # read all frames one by one
    for frame in reader.read():
        print("Frame number: {}".format(frame.number))
        print("Representations:")
        print(frame.get_names())
        break
```

```text title="Output"
Frame number: 1
Representations:
dict_keys(['BehaviorStateComplete', 'RobotInfo', 'BehaviorStateSparse', 'OdometryData', 'CameraMatrix', ...])
```

### Read one representation

`FrameInfo` contains the time and the frame number on the robot. This number is not the same as the number of the frame in the log.

```py
from naoth.log import Reader

# open the logfile
with Reader('game.log') as reader:
    
    # read all frames one by one
    for frame in reader.read():
        if 'FrameInfo' in frame:
            f = frame['FrameInfo']
            print(f)
        break
```

```text title="Output"
frameNumber: 1
time: 1417
```

More examples are in `Utils/py/log_parser_examples`, such as exporting images or plotting temperatures.
