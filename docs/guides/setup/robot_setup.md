# Set up and deploy to the NAO

A new NAO first needs an operating system that can run our code. You only do this once per robot.

For the Booster K1, see [Set up and deploy to the K1](booster_setup.md).

## NAO V5

1. Download the [image from Softbank](https://www2.informatik.hu-berlin.de/~naoth/ressources/Softbank/nao-2.8.5.11_ROBOCUP_ONLY_with_root.opn).
2. Write it to a USB stick with the
   [NAO Flasher](http://doc.aldebaran.com/2-8/software/naoflasher/naoflasher.html?highlight=naoflasher). The stick must not have a file
   system.
3. Turn the robot off and put it in the **monkey pose**.

    ![The two poses of the robot](../../img/naoth_setup/robot_poses.png)

    *Left: monkey pose. Right: sitting pose.*

4. Plug in the stick and press the chest button until its LED blinks blue. Flashing takes a few minutes.
5. Set the robot upright on an even floor. If this is the first time, it stands up and calibrates its joints.

!!! warning "Our code no longer supports the NAO V5"
    The scripts that prepared it for our code were removed in April 2026. NaoSCP can only
    [initialize a NAO V6](../../naoth_tools/naoscp.md#initialize-a-robot).

## NAO V6

These robots use our own image, which is based on Ubuntu. How to build and install it is described in the repository *NaoImage* in our
GitLab, which is not public.

## Deploy our code

[Build the code](naoth_code_setup.md#clone-and-build) and copy it with [NaoSCP](../../naoth_tools/naoscp.md#send-to-robot), either over
the network or [with a USB stick](../../naoth_tools/naoscp.md#write-to-stick). The team report explains
[what happens during a deployment](../../teamreport/debugging.md#robot-setup-and-deployment).

!!! gap "Missing content"
    - How to use the network stick, which connects a robot to a WiFi

## Calibrate the joints

Joints can lose their alignment, for example during a competition. The robot then walks less steadily. The original software of the NAO
can calibrate them again. The result is stored in the robot and stays there when you change the operating system.

1. Write the original image to a USB stick as [described above](#nao-v5), with **factory reset**.
2. Turn the robot off, put it in the monkey pose and plug in the stick.
3. Press the chest button for about 3 seconds until it turns blue, then let go. It now blinks fast. Flashing can take 10 minutes.
4. Wait until the robot speaks:
    - **"Good morning. Please put me in an open space on the floor …"** It is ready. Continue with the next step.
    - **"I'm not safe like this …"** or something similar. First [delete the old calibration](#delete-the-old-calibration).
5. Put the robot in a crouching position on a hard floor, not on a carpet or a table. Leave 50 cm of space around it.
6. Touch its head or a foot bumper. The robot stands up and moves.
7. Wait until it sits down and says "Thanks, now I feel great". The joints are calibrated.
8. Turn the robot off and install [our image](#nao-v6) again.

### Delete the old calibration

1. Connect the robot to the router with a cable and wait a few seconds.
2. Press the chest button. The robot says its IP address.
3. Log in with SSH and move the old calibration away:

    ```sh
    sudo mkdir -p /media/internal/diagnostic.bak
    sudo mv /media/internal/diagnostic_* /media/internal/diagnostic.bak
    sudo reboot
    ```

4. After the restart, the robot should say "Good morning …". Continue with step 5 above.

Source: [RobotLAB support](https://www.robotlab.com/support/nao-will-not-stand-up)
