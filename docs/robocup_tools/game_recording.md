# Record a game on video

We record games with a GoPro that starts and stops by itself. A Raspberry Pi listens to the GameController and controls the camera
over WiFi:

- It **starts** recording when the game state changes to *Ready*, *Set* or *Playing*.
- It **stops** when the state is *Initial* or *Finished*, or when it hears nothing from the GameController for 5 seconds.
- It doesn't record if one of the teams is *Invisibles*.

??? example "Video: the whole setup (in German)"
    ![type:video](https://www.youtube.com/embed/M_FL3YvP3o8)

## Build the setup

You need a tripod with two extensions, a mounting plate with a ball head, a Raspberry Pi, a GoPro and cables.

![GoPro and Raspberry Pi on the tripod](../img/game_recording/combined_pi_setup.png)

*Left: setup with a GoPro Session. Right: view from the back.*

!!! warning
    Don't screw the Pi on too tightly, or the mount breaks.

1. **Open the side door of the GoPro.** Close the door, put the GoPro into its case and leave the hatch open. You can then
   carefully open the side door and plug in the USB cable.

    ??? example "Video: opening the side door"
        ![type:video](https://www.youtube.com/embed/C7iGkOgB5T0)

2. **Connect the Pi** by cable to the same router as the GameController.
3. **Connect the GoPro** to the Pi to charge it. For a GoPro Session, use its micro USB port and a USB 2 port of the Pi. The camera
   only charges while it isn't recording.
4. **Turn on the WiFi** in the settings of the GoPro.

??? question "The GoPro doesn't charge"
    - Use the high-voltage USB ports of the Pi. We closed the other ones with plugs.
    - The two data lines in the middle of the USB 2 plug have to be covered with tape.

!!! gap "Missing content"
    - A photo of the taped USB cable
    - How the setup differs for a GoPro Hero 5
    - Changes we made to the hardware
    - The full parts list. So far we only have the
      [tripod head](https://www.amazon.de/UTEBIT-Stativkopf-Blitzschuh-Kugelgelenk-Lampenstativ-1-St%C3%BCck/dp/B075SFM1GD/).

## Check the LEDs

| LED | Off | Blinking | On |
| --- | --- | --- | --- |
| **Blue:** GoPro | | Fast: can't connect to the WiFi of the GoPro. Slow: sees the WiFi but isn't connected yet. | Connected |
| **Green:** GameController | No messages | Receives messages, but one team is *Invisibles*, so it doesn't record | Receives messages |
| **Red:** recording | | Tells the GoPro to record. The red LEDs on the front and back of the GoPro should blink too. | |

## Before the game

The WiFi of the GoPro regularly turns itself off. Check early enough that the **blue LED is on** and doesn't blink. If it does, restart
the WiFi:

1. Press the **Mode** button on the side of the GoPro.
2. Swipe down on the display to open the menu.
3. Tap **Connect** and scroll to the bottom.
4. Turn the WiFi off and on again.

## After the game

- **Save the logs of the GameController.** They are in the folders `logs` and `logs_teamcomm` next to `GameController.jar` and have to
  be copied by hand. We need them to analyze the game.
- **Empty the SD card** of the GoPro at the end of the day, so that there is space for the next one.

## Change the address of a Pi

Each Pi has the address `10.0.4.X`, where `X` is the number written on it. The network mask is `255.255.0.0`.

To change the address, log in with SSH as the user `pi`, with the default password of Raspberry Pi OS, and edit this file:

```sh
sudo nano /etc/dhcpcd.conf
```
