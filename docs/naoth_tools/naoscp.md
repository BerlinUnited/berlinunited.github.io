# NaoSCP

NaoSCP copies our program to a NAO. It also prepares new robots and creates USB sticks for deploying without a network. Its parts are
described in the [team report](../teamreport/debugging.md#naoscp).

!!! note "Only for the NAO"
    For the Booster K1, see [Set up and deploy to the K1](../guides/setup/booster_setup.md).

## Start NaoSCP

NaoSCP is part of `naoth-2020`:

```sh
cd <naoth-2020>/NaoSCP
./gradlew run
```

On Windows, use `gradlew.bat`. You can also open the folder as a project in NetBeans.

![NaoSCP after the start](../img/naoscp/naoscp_start.png)

## Initialize a robot

Do this once for a new robot, after its [operating system is installed](../guides/setup/robot_setup.md). It takes a few minutes and
restarts the robot.

1. Click **Initialize Robot**.
2. Select the folder with the libraries for the NAO, for example `<linuxtoolchain>/toolchain_nao/extern/lib`.
3. Enter the current IP address of the robot.

??? example "Example output"
    ```text
    Set up deploy directory '/tmp/nao_scp_init_5537768996652352122/setup/deploy'
    copy libnaosmal.so
    copy lola_adaptor
    copy naoth
    copy reachability_grid.dat
    copy fy1300.json
    copy IKParameters.cfg
    copy modules.cfg
    copy LineGraphProvider.cfg
    ...
    Nao V5 or older
    + chmod +x brainwash_v3v4v5.sh
    + tail -f nohup.out
    + nohup ./brainwash_v3v4v5.sh
    tail: cannot open `nohup.out' for reading: No such file or directory
    nohup: appending output to `nohup.out'
    root@nao [err 1] setup # [K
    Broadcast message from root@nao (Thu Sep 17 00:07:36 2009):
    The system is going down for reboot NOW!
    ```

## Send to robot

Set the head number of the robot, select what you want to copy and click **Send to Robot**.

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

With a USB stick you can deploy without a network.

1. Click **Write to Stick**.
2. Select the folder of the stick. NaoSCP tries to find it by itself.
3. Choose **Write & unmount**, so that you can remove the stick safely when it is done.

??? tip "Writing is very slow on Ubuntu"
    By default, Ubuntu waits after every file until it is written. To turn this off for all sticks with the name `GAME`, add these lines to
    `/etc/udisks2/mount_options.conf`:

    ```ini
    [/dev/disk/by-label/GAME]
    vfat_defaults=uid=$UID,gid=$GID,shortname=mixed,utf8=1,showexec
    ```
