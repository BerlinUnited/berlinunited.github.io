# SimSpark

SimSpark is the simulator of the RoboCup 3D Simulation League. We use it to run our code with simulated robots. The team report
explains [why we simulate](../teamreport/debugging.md#simulation).

## Run it

Download the latest [AppImage](https://github.com/BerlinUnited/SimSpark-SPL/releases/latest) and start it. Then add a robot with our
code:

```sh
cd <naoth-2020>/NaoTHSoccer
./dist/Native/naoth-simspark --sync
```

!!! warning "Always use `--sync`"
    Without it, SimSpark and the robot freeze as soon as the robot is added to the field.

### SimSpark crashes when it starts

The AppImage contains an old C++ library that doesn't work on newer versions of Ubuntu. Start it with the library of your system:

```bash
#!/bin/bash
LD_PRELOAD=/usr/lib/x86_64-linux-gnu/libstdc++.so.6 /<path to the AppImage>/Linux.Simspark_v0.7.2-naoth-6-gl.AppImage $@
```

!!! gap "Missing content"
    - How to install SimSpark on Windows
    - How to run a whole game with two teams

## Build a new AppImage

An [AppImage](https://appimage.org/) contains a program and all its libraries in one file. You only need this section to publish a new
version of SimSpark.

1. Set up a clean system in a chroot, with [tempenv.sh](https://github.com/boolean-world/appimage-resources/blob/master/tempenv.sh):

    ```sh
    tempenv.sh setup
    tempenv.sh start
    ```

2. In the same terminal, install the libraries that SimSpark needs, then compile and install SimSpark. Leave the chroot with `exit`.
3. Collect the files and build the AppImage with our script. The `appimage-tool` has to be in the same folder.

    ```sh
    sudo simspark_appimage_v0.7.0m.sh ./tempenv
    ```

    Scripts: [version 0.7.0](https://gist.github.com/StellaASchlotter/ff536baf56ceaa6bb8783f01ce06bb91),
    [version 0.6.7](https://gist.github.com/StellaASchlotter/f8ac88d2420a0d8971fcccc4d99583fc)

Background: [create an AppImage by hand](https://github.com/AppImage/AppImageKit/wiki/Creating-AppImages#6-manually-create-an-appdir)
and [a longer tutorial](https://www.booleanworld.com/creating-linux-apps-run-anywhere-appimage/).
