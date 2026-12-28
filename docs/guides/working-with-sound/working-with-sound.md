# Sound

Our robots listen for the whistle of the referee. This page shows where the code for it is and how to work with recordings.

## Our code

| Part | Where | What it does |
| --- | --- | --- |
| `AudioRecorder` | [Header](https://github.com/BerlinUnited/NaoTH/blob/develop/Framework/Platforms/Source/DCM/NaoRobot/AudioRecorder.h), [source](https://github.com/BerlinUnited/NaoTH/blob/develop/Framework/Platforms/Source/DCM/NaoRobot/AudioRecorder.cpp), [test program](https://github.com/BerlinUnited/NaoTH/tree/develop/NaoTHSoccer/Test/Source/AudioRecorder) | Records from the microphones with PulseAudio (NAO) |
| `AudioControl` | [Header](https://github.com/BerlinUnited/NaoTH/blob/develop/Framework/Commons/Source/Representations/Infrastructure/AudioControl.h) | Starts and stops the recording |
| `AudioData` | [Header](https://github.com/BerlinUnited/NaoTH/blob/develop/Framework/Commons/Source/Representations/Infrastructure/AudioData.h), [message](https://github.com/BerlinUnited/NaoTH/blob/develop/Framework/Commons/Messages/AudioData.proto) | One block of recorded sound |
| Whistle detection | [Modules](https://github.com/BerlinUnited/NaoTH/tree/develop/NaoTHSoccer/Source/Cognition/Modules/Perception/WhistleDetector) | Decides whether there was a whistle |

## Get recordings

**From a game:** sound is only in a log if `logAudioData` was [switched on](../logging.md#game-log-and-image-log). Our
[Python scripts](https://github.com/BerlinUnited/NaoTH/tree/develop/Utils/py/WhistleDetector) read it from the
[logs](https://logs.naoth.de/).

**Directly on the robot:** record all four microphones with PulseAudio:

```sh
parecord -r --raw --format=s16le --rate=8000 --channel-map=rear-left,rear-right,front-left,front-right --channels=4 > test.raw
```

## Useful tools

- [Audacity](https://www.audacityteam.org/) opens, plots and edits recordings.
- [Pyroomacoustics](https://pyroomacoustics.readthedocs.io/) simulates how sound spreads in a room, to test algorithms for several
  microphones.

!!! gap "Missing content"
    - How the whistle detection works and how to tune it
    - Which microphones the K1 has and how we record with them

## Further reading

* [Akustische Ortung im Roboterfußball](https://www2.informatik.hu-berlin.de/~naoth/docs/theses/2022-masterthesis-duebel.pdf), Jakob Dübel, Master's thesis (German).
    * Code (Internal): <https://scm.cms.hu-berlin.de/berlinunited/papers/2020-jakob-duebel-masterarbeit>
* [Acoustic Communication between Two Robots Based on the NAO Robot System](https://hulks.de/_files/BA_Florian-Bergmann.pdf), Florian Bergmann, Bachelor Thesis.  
    * Includes hardware measurement of the NAO V5 (p. 7-10). Loudspeakers are usable between 600 Hz and 7000 Hz. Microphone measurement is unintelligible. Also states transfer bit-rate limit. For moving robots, the Doppler Effect has very small impact.
* [Implementation and Evaluation of Audio Based Methods for Robust Inter-Robot Communication](https://hulks.de/_files/PA_Finn-Poppinga.pdf), Finn Poppinga, Project Thesis.  
    * Chirp-signal based acoustic communication on the NAO robotic platform.