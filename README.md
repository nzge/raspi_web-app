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
Raspberry Pi Zero 2 W (on the router's 2.4 GHz Wi-Fi)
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
- **micro-ROS agent.** It is not in the Jazzy apt packages. Use the prebuilt
  `microros/micro-ros-agent:jazzy` Docker image (it has an arm64 build) rather than
  compiling it on the Pi. rosbridge is available from apt.
- **Memory.** The Zero 2 W has 512 MB of RAM. Run Ubuntu Server without a desktop and
  add a swap file. Not yet measured with rosbridge and the agent both running.
- **Works offline.** No CDN scripts or web fonts: the router has no internet.
- **Fails safe.** The Teensy checks limits and handles lost commands itself. It
  must not rely on the browser or the Pi to do so.

## Wiring changes before connecting USB

The current build follows the wiring diagram in the `stewart-platform` repo, which
joins servo power to the Teensy's 5V pin. That pin is also joined to USB power, so do
not connect the Teensy to the Pi or a laptop with the servo supply attached until:

- [ ] The wire from PCA9685 V+ to the Teensy 5V pin is removed (USB powers the Teensy).
- [ ] The ground wire between the Teensy and PCA9685 is still in place.
- [ ] PCA9685 VCC is on the Teensy's 3.3V pin, not 5V and not left unconnected.
- [ ] A multimeter shows no connection between V+ and the Teensy 5V pin.

## Status

The original Next.js app was removed; it is still in the git history at `faf354d`.
No server or UI code has been written yet.
