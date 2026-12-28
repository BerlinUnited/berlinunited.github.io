---
status: incomplete
---

# Tracking system in the lab

The tracking system measures where a robot really is, so that we can compare it with where the robot thinks it is.

## Prepare the robot

Enable multicast on the robot before you start our program. Otherwise the tracking code crashes with a segmentation fault.

```sh
sudo route add -net 224.0.0.0 netmask 240.0.0.0 dev wlan0
```

!!! gap "Missing content"
    - How to calibrate the system
    - How to set up and start a recording, with screenshots
    - Tips for good recordings
