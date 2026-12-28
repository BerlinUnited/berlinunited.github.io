# Known issues with the NAO

## The robot can't move its joints after a repair { #lola-failure-writing-data }

This sometimes happens when a robot comes back from repair and runs our own operating system.

**Symptoms:** Cognition is running and the LEDs work, but the robot doesn't move.

**How to check:** log in with SSH and run `journalctl`. The output repeats the error *LOLA: Failure Writing Data*:

![Terminal output with the repeated LOLA error](./img/output.png)

**Cause:** probably the firmware of the joints doesn't match the LoLA protocol version of our operating system.

**Solution:**

1. Flash the original operating system from Aldebaran.
2. Flash our operating system again.

Both steps are described in [Set up and deploy to the NAO](../setup/robot_setup.md).
