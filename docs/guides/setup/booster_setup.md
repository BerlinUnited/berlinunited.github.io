# Set up and deploy to the K1

Build our code for the Booster K1, copy it to the robot and start it.

!!! warning "Work in progress"
    These steps are for the branch `booster_2027`. Use it in both repositories, `naoth-2020` and `linuxtoolchain`. The latest version
    is always in `Utils/Booster-K1/readme.md` of `naoth-2020`.

The examples use the robot with the address `10.0.4.41`. Replace it with the address of yours.

## 1. Set up the toolchain

1. Clone the [linuxtoolchain](https://scm.cms.hu-berlin.de/berlinunited/tools/linuxtoolchain) and switch to the branch
   `booster_2027`.
2. Run `./setup.sh`. If you only build for the K1, it is enough to install `premake5` when the script asks.
   Answer `y` when it asks to extend `~/.profile` and `~/.bashrc`.
3. Open a new terminal, so that `naoth-2020` finds the toolchain.

??? tip "Without changing `~/.profile` and `~/.bashrc`"
    Copy the generated `projectconfig.user.lua` to `NaoTHSoccer/Make`. It contains the path to your toolchain.

## 2. Build

```sh
cd <naoth-2020>/NaoTHSoccer/Make
./compileGameBooster.sh
```

This compiles the robot code and the XABSL behavior.

## 3. Prepare the robot

Do this once per robot. It creates the folder for our program and copies the libraries it needs.

```sh
ssh booster@10.0.4.41 "rm -rf naoth/lib && mkdir -p naoth/bin"
scp -r <toolchain_repo>/toolchain_booster_aarch64/robot/lib booster@10.0.4.41:naoth/lib
```

??? question "Why is the old `lib` folder deleted?"
    Older versions of it contain an old GLib.

## 4. Deploy

Repeat this step whenever you change something.

```sh
cd <naoth-2020>/NaoTHSoccer/Make

# program
scp ../dist/Booster/naoth-booster booster@10.0.4.41:naoth/bin/

# configuration
scp -r ../Config booster@10.0.4.41:naoth/

# bridges to the robot's own software
scp ../../Framework/Platforms/Source/Booster/BoosterRobot/*.py booster@10.0.4.41:naoth/bin/
```

## 5. Start

The bridges pass images, sensor data and body commands between our program and the software of the K1. Start each one in its own
shell on the robot, always from `~/naoth`:

```sh
cd ~/naoth
python bin/ros_image_bridge.py
```

```sh
cd ~/naoth
python bin/body_bridge.py
```

```sh
cd ~/naoth
python bin/ros_sensor_bridge.py
```

Then start our program in another shell:

```sh
cd ~/naoth
bin/naoth-booster
```

To check that it works, connect with [RobotControl](../../naoth_tools/rc.md) and look at the camera images.

!!! gap "Missing content"
    - How to give a new K1 its name and address
    - How to connect to a K1 for the first time
    - How to start everything automatically for a game
