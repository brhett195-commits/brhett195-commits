# Rhett Brewer

<p>
  <img src="https://github.com/brhett195-commits/hexapod-ik-controller/raw/main/media/hexapod-patio.gif" height="220" alt="My hexapod walking">
  <img src="https://github.com/brhett195-commits/robot-dog-controller/raw/main/media/dog-walk.gif" height="220" alt="My robot dog walking">
  <img src="https://github.com/brhett195-commits/robot-dog-controller/raw/main/media/dog-getup.gif" height="220" alt="My robot dog getting back up">
</p>

I'm 16 and I build robots from start to finish: CAD, printing, wiring, code, and training them with
reinforcement learning. Student at Alpha School in Austin, Texas. Portfolio: [rhettbrewer.dev](https://rhettbrewer.dev)

## Robots

- **Hexapod**: 18 servos, an Android phone for a brain, self-balancing with the phone's gyro, under $500.
  - [hexapod-rl-controller](https://github.com/brhett195-commits/hexapod-rl-controller): the phone runs a walking
    policy I trained in simulation (ONNX, Pololu Maestro over USB, driven from a browser).
  - [hexapod-ik-controller](https://github.com/brhett195-commits/hexapod-ik-controller): the earlier version with
    hand-written inverse kinematics, five gaits and a calibration panel for mixed servos.
- **Robot dog**: [robot-dog-controller](https://github.com/brhett195-commits/robot-dog-controller). 12 ST3215 bus
  servos, policies trained to walk, run and get back up after a fall, each one checked against a simulator
  recording on the phone before it can move the legs.
- **Shoulder joint**: [shoulder-joint-firmware](https://github.com/brhett195-commits/shoulder-joint-firmware).
  Cable-driven, returns to the same spot within ±0.22 mm. ESP32, AS5600 encoder, closed-loop control.

I train all of these in my own MuJoCo-based simulator, which I'm keeping private for now.

The portfolio site's source is in [portfolio](https://github.com/brhett195-commits/portfolio).

**What I work in:** Kotlin and Android, Python, C++ on the ESP32, MuJoCo and reinforcement learning, React and three.js, CAD and 3D printing
