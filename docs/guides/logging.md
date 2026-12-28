# How robots record logs

Robots record what they see and decide, so that we can find out after a game why something happened. This page explains what is
recorded. To open a log, see [Work with logs](working-with-logfiles/working-with-logfiles.md).

## Game log and image log

The module `GameLogger` writes both files automatically while the robot is playing.

| File | Content | On the K1 | On the NAO |
| --- | --- | --- | --- |
| Game log | Behavior, percepts, ball and robot position, team decisions | `/home/booster/game.log` | `/home/nao/game.log` |
| Image log | One uncompressed image per camera every 2 seconds | `/home/booster/images.log` | `/home/nao/images.log` |

In the states *initial*, *finished* and *unstiff* only the first frame is recorded.

You can change what is recorded in `GameLogger.cfg` or in RobotControl:

| Parameter | Default | Records |
| --- | --- | --- |
| `logPlainImages` | on | The image log |
| `logPlainImagesDelay` | 2000 | Time between two images in milliseconds |
| `logBallCandidates` | on | Image patches that could be a ball |
| `logJPEGImages` | off | Compressed images in the game log |
| `logAudioData` | off | Microphone data |
| `logBodyStatus` | off | State of the body |
| `logUltraSound` | off | Ultrasound data |
| `gameLogPath`, `imageLogPath` | see above | Where the files are written |

!!! warning "Before you change a path"
    The stick that collects the logs of the NAO expects these paths and has to be changed as well.

## After the game

1. Collect the logs of every robot. On the NAO, plug in the log stick.
2. Upload them to [logs.naoth.de](https://logs.naoth.de/). The folder structure is described in
   [Prepare training data](deeplearning/data_prep.md#folder-structure-of-the-logs).

!!! gap "Missing content"
    - How to create a log stick, and how to collect the logs of a K1
    - How to upload to logs.naoth.de
    - What happens to an old log when the robot restarts

## Team communication log

The GameController records the messages that robots send to each other. See
[Replay the team communication](../naoth_tools/rc.md#replay-the-team-communication) for how to look at them.

## Your own logs

You can record any representation by hand with the *Logfile Recorder* in RobotControl, for example for an experiment.

!!! gap "Missing content"
    Steps and a screenshot for recording a log with RobotControl
