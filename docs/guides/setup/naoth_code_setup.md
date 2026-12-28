# Set up your computer

Install what you need to build our code, run it in a simulator and copy it to a robot.

!!! note "NAO or Booster K1?"
    This page describes the setup for the NAO and the simulators. To build for the K1, install the packages under
    [Install the software](#install-the-software), then continue with [Set up and deploy to the K1](booster_setup.md).

On Windows you can also use WSL. Then follow the steps for Linux.

## Install the software

=== "Linux"

    On Ubuntu:

    ```sh
    # RobotControl, NaoSCP and XabslEditor
    sudo apt install openjdk-21-jdk openjfx

    # compiler and build tools
    sudo apt install build-essential cmake git gettext unzip

    # cross compiler for the robots
    sudo apt install clang llvm lld

    # libraries. libreadline is only needed for our Lua experiments
    sudo apt install zlib1g-dev uuid-dev libreadline-dev

    # only needed to build the Ubuntu image for the NAO
    sudo apt install pigz debootstrap
    ```

    ??? warning "CMake 4 doesn't work"
        Some of our libraries can't be built with CMake 4. Check your version with `cmake --version`. If it is too new:

        1. Download the latest [CMake 3](https://cmake.org/download/) and install it to `~/.local`.
        2. Make sure that `~/.local/bin` comes before the system folders in your `PATH`.

    ??? warning "Clang 21 doesn't work with the NAO code (Ubuntu 26.04)"
        Install clang 17 and make it the default:

        ```sh
        sudo ln -sf /usr/bin/clang-17 /usr/bin/clang
        sudo ln -sf /usr/bin/clang++-17 /usr/bin/clang++
        sudo ln -sf /usr/bin/llvm-ar-17 /usr/bin/llvm-ar
        ```

        You find older versions of clang at [apt.llvm.org](https://apt.llvm.org/).

        The branch `booster_2027` for the K1 is the exception: it is built with clang 21.

=== "Windows"

    1. **Visual Studio:** install [Visual Studio 2019 Community](https://visualstudio.microsoft.com/vs/community/). Our project is set up
       for this version. Afterwards:
        - Set the tab and indent size and turn on **Insert spaces** under *Tools → Options → Text Editor → C++ → Tabs*.
        - Turn on the **Build** toolbar with a right click on the toolbar at the top.
    2. **Cygwin:** install [Cygwin](http://www.cygwin.com) with the packages `make` and `mintty`.
    3. **Java:** install [JDK 21](https://learn.microsoft.com/de-de/java/openjdk/download#openjdk-21).
    4. **Clang** (only to build for the NAO with our Ubuntu image): install [LLVM](https://github.com/llvm/llvm-project/releases), for
       example [version 14.0.6](https://github.com/llvm/llvm-project/releases/download/llvmorg-14.0.6/LLVM-14.0.6-win64.exe).

    ??? tip "Open Cygwin with a right click on a folder"
        Install the Cygwin package `chere` and run this in a Cygwin console with admin rights:

        ```sh
        chere -i -t mintty -s bash
        ```

### Optional tools

- **Git client:** many of us use [SmartGit](https://www.syntevo.com/smartgit/). It is free for
  [academic use](https://www.syntevo.com/register-non-commercial/#academic).
- **Editor:** use the one you like, for example VS Code or Qt Creator.
- **NetBeans:** only needed to change the user interface of our Java tools. Install Java first. We tested
  [NetBeans 21](https://netbeans.apache.org/front/main/download/).
- **CMake with a user interface:** `cmake-curses-gui` or `cmake-qt-gui` on Ubuntu.

## Set up the toolchain

The toolchain contains the libraries and compilers for our code.

=== "Linux"

    1. Clone it from our [GitLab](https://scm.cms.hu-berlin.de/berlinunited/tools/linuxtoolchain), where we develop:

        ```sh
        git clone --depth 1 https://scm.cms.hu-berlin.de/berlinunited/tools/linuxtoolchain toolchain
        ```

        Without access, use the yearly release on [GitHub](https://github.com/BerlinUnited/linuxtoolchain).

    2. Build the libraries. Change `12` to the number of your CPU cores:

        ```sh
        cd toolchain
        CMAKE_BUILD_PARALLEL_LEVEL=12 ./setup.sh -j 12
        ```

    3. Restart your computer, so that the changes to your `PATH` take effect.

=== "Windows"

    1. Clone the `windowstoolchain` from our [GitLab](https://scm.cms.hu-berlin.de/berlinunited/tools/windowstoolchain), where we develop,
       or from [GitHub](https://github.com/BerlinUnited/windowstoolchain).
    2. Run `setup.bat` in this folder as admin.

The script creates the file `projectconfig.user.lua`. You need it in the next step.

!!! gap "Missing content"
    How to compile NaoSMAL. It needs the NAOqi toolchain in `AL_DIR`.

## Clone and build

1. Clone the code. We call this folder `<naoth-2020>` everywhere in this documentation.

    ```sh
    git clone https://scm.cms.hu-berlin.de/berlinunited/naoth-2020.git
    ```

2. Copy `projectconfig.user.lua` from the toolchain to `<naoth-2020>/NaoTHSoccer/Make`.
3. Build it for your computer or for a robot.

### For your computer

This builds the simulators.

=== "Linux"

    ```sh
    cd <naoth-2020>/NaoTHSoccer/Make
    ./compile_linux_native.sh -j 4
    ```

=== "Windows"

    1. Run `generate-vs2019.bat` in `<naoth-2020>/NaoTHSoccer/Make`.
    2. Open `NaoTHSoccer.sln` in `<naoth-2020>/NaoTHSoccer/build/vs2019`.
    3. Right-click a project and choose **Build**.

### For the NAO

!!! note "Not in `booster_2027`"
    The branch `booster_2027` can only be built for the K1 and the simulators. For the NAO, use the branch `develop` of `naoth-2020`
    and the branch `master` of the toolchain.

There are two versions, depending on the operating system of the robot. On Windows, run the commands in Cygwin.

=== "Softbank image"

    ```sh
    cd <naoth-2020>/NaoTHSoccer/Make
    ./compileGame.sh -j 4
    ```

=== "Our Ubuntu image"

    1. Change these lines in `projectconfig.user.lua`:

        ```lua
        NAO_CTC="<toolchain>/toolchain_nao_ubuntu/"
        if PLATFORM == "Nao" then
            _OPTIONS["crosscompiler"] = "clang"
        end
        ```

    2. Build with clang:

        ```sh
        cd <naoth-2020>/NaoTHSoccer/Make
        ./compileGame.sh -j 4
        ```

!!! gap "Missing content"
    How to compile the LoLA adaptor and NaoSMAL

## Set up the other tools

| Tool | For |
| --- | --- |
| [RobotControl](../../naoth_tools/rc.md) | Watching and debugging a robot |
| [XabslEditor](../../naoth_tools/xabsleditor.md) | Editing the behavior |
| [NaoSCP](../../naoth_tools/naoscp.md) | Copying our program to a NAO |
| [SimSpark](../../naoth_tools/simspark.md) | Simulating robots |
| [Python package](../working-with-logfiles/working-with-logfiles.md#read-a-log-with-python) | Reading logs |

### Code completion in VS Code on Linux

[Bear](https://github.com/rizsotto/Bear) records how our code is compiled, so that `clangd` can understand it. You then don't need the C++
extension from Microsoft.

```sh
sudo apt install bear
cd <naoth-2020>/NaoTHSoccer

# everything has to be compiled again
rm -r build

cd Make
bear -- ./compileGame.sh -j 12   # for the K1: ./compileBooster.sh -j 12
mv compile_commands.json <naoth-2020>
```

## Known issues

### Premake

**`premake5` is not found (Windows)**

:   This happens if your `PATH` is longer than 1024 characters. `setup.bat` then cuts off the end, which can also break other programs.
    Add the folder of premake to the `PATH` by hand.

### Java

**Our tools look too small on a high-resolution display**

:   Set a scale when you start them: `GDK_SCALE=1.5 ./gradlew run`

**A window is just a grey box**

:   Set `_JAVA_AWT_WM_NONREPARENTING=1`. We saw this on Arch Linux with the window manager niri and Java 17.

**RobotControl can't open a dialog**

:   Add these options to the `java` command. We saw this on Arch Linux with Java 17.

    ```sh
    --add-opens java.desktop/javax.swing=ALL-UNNAMED
    --add-opens java.desktop/javax.swing.plaf.basic=ALL-UNNAMED
    ```

**The Video Analyzer in RobotControl doesn't work (Arch Linux)**

:   You may need the package `ffmpeg-compat-55`. See the
    [Arch wiki](https://wiki.archlinux.org/index.php/java#JavaFX.27s_MediaPlayer_constructor_throws_an_exception).

### NetBeans

**`apt` doesn't find NetBeans**

:   Not every version of Ubuntu includes it. Try Flatpak: `flatpak install netbeans`

**NetBeans doesn't find Java**

:   ![Error message of NetBeans](../../img/build/netbeans_issue.png)

    Set `netbeans_jdkhome` in the file `netbeans.conf`. On Windows, for example, this file is in
    `C:/Program Files/NetBeans-12.0/netbeans/etc`:

    ```ini
    netbeans_jdkhome="C:\Program Files\Java\<jdk folder>"
    ```
