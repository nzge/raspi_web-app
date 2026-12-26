# Stewart platform: Raspberry Pi side

A small web server on a Raspberry Pi serves a hand-written UI that controls a
[Stewart platform](https://github.com/nzge/stewart-platform). Everything runs on
a self-contained travel-router network, with no internet needed at runtime.

The app is being built from first principles: no frontend framework, no build
step, and the code is written by hand. AI is for guidance and debugging help.

## Architecture

```
Browser (phone/laptop, on the travel router's network)
   |  HTTP       loads the page
   |  WebSocket  JSON messages, port 9090
   v
Raspberry Pi
   |- web server       serves static HTML/CSS/JS
   |- rosbridge        WebSocket <-> ROS 2 topics
   `- micro-ROS agent  ROS 2 topics <-> Teensy
   |
   |  USB serial (see "Teensy link")
   v
Teensy 4.0
   |- micro-ROS client  receives the target pose
   |- inverse kinematics  pose -> 6 servo angles (planned)
   `- PCA9685 over I2C  -> 6x MG996R servos
```

## Constraints

- **Teensy link.** The Teensy 4.0 has no Ethernet or Wi-Fi, and micro-ROS supports
  only serial on it. It plugs into the Pi by USB. Putting the Teensy itself on the
  router's network needs a Teensy 4.1 with an Ethernet jack.
- **ROS 2 Jazzy everywhere.** It needs 64-bit Ubuntu 24.04 on the Pi, or Docker on
  64-bit Raspberry Pi OS. `micro_ros_platformio` defaults to Kilted, so set
  `board_microros_distro = jazzy` in the firmware's `platformio.ini`.
- **micro-ROS agent.** It is not in the Jazzy apt packages. Build it with
  `micro_ros_setup` or run it in Docker. rosbridge is available from apt.
- **Works offline.** No CDN scripts or web fonts: the router has no internet.
- **Fails safe.** The Teensy checks limits and handles lost commands itself. It
  must not rely on the browser or the Pi to do so.

## Status

The original Next.js app was removed; it is still in the git history at `faf354d`.
No server or UI code has been written yet.
