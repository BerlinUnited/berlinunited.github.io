# NaoSCP

NaoSCP copies our program to a NAO. It also prepares new robots and creates USB sticks for deploying without a network. Its parts are
described in the [team report](../teamreport/debugging.md#naoscp).

!!! note "Only for the NAO"
    For the Booster K1, see [Set up and deploy to the K1](../guides/setup/booster_setup.md).
    The branch `booster_2027` no longer builds the program for the NAO, so build it in the branch `develop`.

## Start NaoSCP

You need Java 17 or newer. NaoSCP is part of `naoth-2020`:

```sh
cd <naoth-2020>/NaoSCP
./gradlew run
```

On Windows, use `gradlew.bat`. You can also open the folder as a project in NetBeans.

![NaoSCP after the start](../img/naoscp/naoscp_start.png)

## The window

| Part | What it is for |
| --- | --- |
| *Network* | Addresses of the robots and the WiFi. **Send to Robot** uses the two subnets to find the robot. |
| *NaoTH* | What is copied, and with which settings |
| Right side | Progress and errors |
| Bottom row | The actions described below |

NaoSCP finds the folder `NaoTHSoccer` by itself. With **...** you can choose another one. Click **Refresh** after you compiled the code
or changed a configuration file.

| Setting in *NaoTH* | Meaning |
| --- | --- |
| **Scheme** | The configuration for a place or an event, a folder in `Config/scheme` |
| **TeamNr**, **TeamComm** | Our team number and the port for the team communication. Press ++enter++ after changing the team number to set the matching port. |
| **copyNaoTH(exe)** | Copy our program, `dist/Nao/naoth` |
| **copyConfig** | Copy the folder `Config` with the settings above |
| **copyLibNaoSMAL** | Copy `libnaosmal.so`, only for the NAO V5 |
| **copyLolaAdaptor** | Copy `lola_adaptor`, only for the NAO V6 |
| `nao15: 1`, ... | The player number of each robot. Click a field and type another number to change it. |

If a box is grey, the file doesn't exist yet. [Build the code](../guides/setup/naoth_code_setup.md#clone-and-build) first.

## Send to robot

1. Select in *NaoTH* what you want to copy.
2. Enter the number of the robot in the field to the left of **Send to Robot**. It is the last part of its address, for example `95` for
   `10.0.4.95`.
3. Click **Send to Robot**.

NaoSCP tries the cable first and then the WiFi. On the robot, our program is stopped, replaced and started again. The robot keeps the
previous version in `/home/nao/tmp/backup` until the next deployment.

??? tip "Look for errors after the start"
    The robot saves the first messages of our program in `/home/nao/tmp/braindump.txt`.

??? tip "Turn off ZIP"
    With **ZIP** switched on, NaoSCP sends one packed file, which is faster. Without it, all files are copied one by one. The switch also
    applies to **Write to Stick**.

??? example "Example output"
    ```text
    check 192.168.13.95
    192.168.13.95 not reachable
    check 10.0.4.95
    connecting to nao@10.0.4.95
    Permanently added '10.0.4.95' (RSA) to the list of known hosts.
    Set up deploy directory '/tmp/nao_scp_deploy_12282646039945354470/deploy'
    copy libnaosmal.so
    copy lola_adaptor
    copy naoth
    ...
    + chmod 755 /home/nao/bin/naoth
    + naoth start
    removing old log files
    starting naoth cognition process
    + sleep 4
    + tail -n 1024 /var/log/messages
    + echo DONE
    DONE
    root@nao95 [0] tmp # DONE (22.59)
    ```

## Write to stick

With a USB stick you can deploy without a network, for example to the whole team before a game. The stick must be formatted with FAT32.

1. Select in *NaoTH* what you want to copy.
2. If you like, enter a short description in the field to the left of **Write to Stick**, for example `new-kick`.
3. Click **Write to Stick**. NaoSCP opens the folder of the stick if it finds one. Otherwise, open the folder yourself.
4. Click **Write & unmount**, so that you can remove the stick safely when it is done. This button only exists on Linux and only works
   if NaoSCP found the stick. Otherwise, click **Write** and eject the stick yourself.
5. Plug the stick into the robot. It plays a sound, copies everything by itself and plays another sound when you can remove the stick.

If there already is a version on the stick, NaoSCP keeps it and renames it to its date and description, for example
`2026-12-28-15-11-45-new-kick.zip`. To use it again, rename it back to `deploy.zip` and remove the other one.

??? tip "Writing is very slow on Ubuntu"
    By default, Ubuntu waits after every file until it is written. To turn this off for all sticks with the name `GAME`, add these lines to
    `/etc/udisks2/mount_options.conf`:

    ```ini
    [/dev/disk/by-label/GAME]
    vfat_defaults=uid=$UID,gid=$GID,shortname=mixed,utf8=1,showexec
    ```

## Set the network

This connects a robot with our Ubuntu image to another WiFi, for example at a competition.

1. Enter the addresses, the name of the WiFi (**SSID**) and its password (**WLAN Key**) in *Network*.
2. Click **Set Network**.
3. Enter the current address of the robot.

The robot looks up its number in the file `robots.cfg` and adds it to the subnets. If it isn't in the list, it gets the number 99.

!!! warning "The connection can break"
    If the robot gets a new address, NaoSCP reports `Lost the connection to the robot.` This is normal. Use the new address from then on.

NaoSCP doesn't save the values in *Network*. After a restart, you see the defaults again.

## Initialize a robot

Do this once for a new NAO V6 with the original software from Softbank. It copies our libraries, scripts, program and configuration, sets
the network and restarts the robot. It takes a few minutes.

1. [Build the code](../guides/setup/naoth_code_setup.md#clone-and-build), including `lola_adaptor`.
2. Enter the network settings in *Network*.
3. Click **Initialize Robot** and then **Initialize Nao**.
4. Select the folder with the libraries for the NAO, `<linuxtoolchain>/toolchain_nao/extern/lib`. It is in the branch `master` of the
   [linuxtoolchain](https://scm.cms.hu-berlin.de/berlinunited/tools/linuxtoolchain), not in `booster_2027`.
5. Enter the current address of the robot. The port is `22`.

The menu item **Initialize Booster** has no function yet.

??? example "The end of the output"
    ```text
    + '[' '!' -f ./noreboot ']'
    + reboot
    The system is going down for reboot NOW!
    + echo DONE
    DONE
    ```

## Control a robot

The button **?** opens a menu with actions for the robot whose number you entered to the left of **Send to Robot**:

| Action | What it does |
| --- | --- |
| **Shutdown nao**, **Restart nao** | Turn the robot off or restart it. NaoSCP asks first. |
| **Restart naoth** | Restart only our program |
| **Mute**, **Un-Mute**, **Volume: 80%**, **Volume: 40%** | Change the volume of the loudspeaker |
| **Sync Time** | Set the clock of the robot to the time of your computer |

## Make the text larger

NaoSCP saves its settings in `~/.naoth/naoscp/config` when you close it. Close NaoSCP, add this line to the file and start it again.
The normal size is 12. With much larger text, parts of the window are cut off.

```ini
naoscp.font-size=14
```
