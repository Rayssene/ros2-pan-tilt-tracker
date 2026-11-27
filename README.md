# ROS 2 Pan-Tilt Object Tracker

A camera on a two-servo pan-tilt mount finds a coloured ball and follows it in real time.
Perception runs in Python with OpenCV, ROS 2 connects the parts, and an Arduino drives the servos.

> **Status:** in progress — see [Milestones](#milestones).

<!-- Add a GIF or a 20-second video here once it works: ![demo](media/demo.gif) -->

## Why this project

It is a small version of the loop every "Physical AI" robot runs: **see → decide → act**.

| Step | Here | On a real robot |
| --- | --- | --- |
| See | Webcam + OpenCV finds the ball | Cameras + vision / AI models |
| Decide | Controller turns the pixel error into new angles | Planner / learned policy |
| Act | Arduino moves two servos | Motor controllers move joints |

## Architecture

```mermaid
flowchart LR
    CAM[Webcam] --> A[camera_node<br/>OpenCV]
    A -- /target --> B[tracker_node<br/>P-controller]
    B -- /servo_cmd --> C[serial_bridge<br/>pyserial]
    C -- USB serial --> D[Arduino<br/>Servo library]
    D --> S[Pan + tilt servos]
```

| Node | Subscribes | Publishes | Job |
| --- | --- | --- | --- |
| `camera_node` | – | `/target` (`geometry_msgs/Point`) | Read webcam, find the ball, publish its position (x, y normalised to −1…1, z = 1 if found, 0 if not) |
| `tracker_node` | `/target` | `/servo_cmd` | Turn the position error into new pan/tilt angles (P-controller), clamp to safe limits |
| `serial_bridge` | `/servo_cmd` | – | Send the angles to the Arduino over USB serial |

### Serial protocol (PC → Arduino)

One text line per command, 115200 baud:

```
P<pan> T<tilt>\n      e.g.  P92 T47\n
```

Angles in degrees, 0–180. The Arduino ignores lines that don't match and clamps values to the mechanical limits.

## Hardware

- Arduino Uno (or compatible)
- 2 × SG90 servo
- USB webcam or laptop camera
- A brightly coloured ball (single colour, not red/orange if your room is warm-lit)
- Pan-tilt mount (3D-printed, e.g. the KI-Ranger mount)
- External 5 V supply for the servos (recommended)

### Wiring

| Servo wire | Connect to |
| --- | --- |
| Pan signal (orange) | Arduino D9 |
| Tilt signal (orange) | Arduino D10 |
| Red (+5 V) | External 5 V supply |
| Brown (GND) | External supply GND **and** Arduino GND (common ground) |

Two servos moving at once can draw more current than the Arduino's 5 V pin should supply, which causes resets or jitter. Use a separate 5 V supply and connect the grounds.

## Software

- Phase 1: Windows or Linux, Python 3, `opencv-python`, `pyserial`, Arduino IDE
- Phase 2: Ubuntu 24.04, ROS 2 Jazzy, `rclpy`, `cv_bridge` (optional)

Note: in WSL, webcams usually do not work. Use a native Ubuntu install (dual boot) for Phase 2.

## Repository structure (target)

```
ros2-pan-tilt-tracker/
├── arduino/pan_tilt_serial/pan_tilt_serial.ino
├── prototype/              # Phase 1: plain Python, no ROS
│   ├── detect_ball.py
│   └── track_ball.py
├── ros2_ws/src/pan_tilt_tracker/
│   ├── pan_tilt_tracker/
│   │   ├── camera_node.py
│   │   ├── tracker_node.py
│   │   └── serial_bridge.py
│   ├── launch/tracker.launch.py
│   ├── config/params.yaml
│   ├── package.xml
│   └── setup.py
├── media/                  # photos, GIF, rqt_graph screenshot
└── README.md
```

## Milestones

### Phase 1 — working tracker without ROS

- [ ] **M1 – Repo.** Create the GitHub repo, clone it, commit this README.
  *Done when:* the repo is public and has its first commit made from the command line (`git add`, `git commit`, `git push`).
- [ ] **M2 – Servos over serial.** Arduino sketch reads `P.. T..` lines and moves both servos.
  *Done when:* typing `P90 T90` in the Serial Monitor centres the camera; `P0 T0` and `P180 T180` reach the limits without the mount hitting anything.
- [ ] **M3 – Find the ball.** `detect_ball.py`: webcam → HSV → colour mask → largest contour → centre point. Draw a circle on the live image and print x, y.
  *Done when:* the circle stays on the ball while you move it, and nothing is detected when the ball is out of view.
- [ ] **M4 – Close the loop.** `track_ball.py` combines M2 and M3: compute the error from the image centre, update the angles with a P-controller, send them over serial.
  *Done when:* the camera follows the ball slowly moved across the table, without shaking.

### Phase 2 — the same system in ROS 2

- [ ] **M5 – ROS 2 basics.** Finish the official ROS 2 Jazzy beginner tutorials (CLI tools and Python client library).
- [ ] **M6 – Three nodes.** Split the prototype into `camera_node`, `tracker_node`, `serial_bridge`.
  *Done when:* `ros2 topic echo /target` shows the ball position and the camera follows the ball.
- [ ] **M7 – Launch file and parameters.** One `ros2 launch` starts everything; HSV range, controller gain and serial port come from `params.yaml`.
  *Done when:* you can change the gain without editing code.
- [ ] **M8 – Show it.** `rqt_graph` screenshot, a short demo video/GIF, and the "How to run" section below filled in.

### Phase 3 — optional extras

- [ ] Record a run with `ros2 bag record` and replay it.
- [ ] Limit servo speed for smoother motion; compare P vs. PI control.
- [ ] Measure and report: loop rate (Hz) and how far off-centre the ball stays (pixels).
- [ ] Simulate the pan-tilt in Gazebo and drive it with the same `tracker_node`.
- [ ] Rewrite one node in C++.

## How to run

*To be filled in as the milestones are completed.*

## Results

*To be filled in: loop rate, tracking error, what worked, what didn't.*

## What I learned

*To be filled in.*

## Author

Mohamed Rayssene Jemli — Mechatronics student, Munich University of Applied Sciences
