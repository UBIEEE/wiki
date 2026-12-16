---
title: MicroMouse Simulation
---

# Simulation

Testing every change on your physical MicroMouse is slow, especially early on when your robot might not even be built yet. A simulator lets you find most of your bugs on your computer, where you can pause your code, inspect variables, and repeat the same test as many times as you want.

We recommend two simulators. They solve different problems, and most teams will benefit from using both:

| | [mms](#mms) | [MicroMouse ROS 2 Simulator](#micromouse-ros-2-simulator) |
| --- | --- | --- |
| __Use it to work on__ | Maze solving algorithms | Wall detection, odometry, and motion control |
| __What it simulates__ | A maze made of cells | A robot with sensors and wheels |
| __Your code asks__ | "Is there a wall in front of me?" | "What does my front left IR sensor read?" |
| __Your code commands__ | "Move forward one cell" | "Drive at 0.3 m/s while turning at 2 rad/s" |
| __Movement__ | Always perfect | Continuous, with collisions and optional hardware errors |
| __Languages__ | Any | Any with ROS 2 support (usually C++ or Python) |
| __Runs on__ | Windows, macOS, Linux | macOS, Linux (use WSL on Windows) |
| __Setup__ | Download and run | Install ROS 2, then build from source |

## mms

![The mms simulator running a maze solving algorithm](https://raw.githubusercontent.com/mackorone/mms/main/img/mms.gif){ width=500 }

[mms](https://github.com/mackorone/mms) was made by a former UB IEEE club member, and is a popular way to test [maze solving algorithms](maze-solving-algorithms.md). Your mouse moves from cell to cell and always knows exactly which walls are around it, so you can focus on the algorithm itself.

### When to Use It

- You are writing or debugging FloodFill or another search algorithm.
- You want to compare how efficient different algorithms are.

mms will not tell you whether your robot can actually drive the path that your algorithm chooses. Movements never drift, and walls are never misread.

### How to Use It

1. Download mms from its [releases page](https://github.com/mackorone/mms/releases). If your computer refuses to open it, see the [download instructions](https://github.com/mackorone/mms#download).
2. Clone the template for your language, such as [mms-cpp](https://github.com/mackorone/mms-cpp), [mms-c](https://github.com/mackorone/mms-c), or [mms-python](https://github.com/mackorone/mms-python). The [mms README](https://github.com/mackorone/mms#quick-start) lists several more.
3. In mms, click the "+" button and enter your algorithm's name, directory, build command, and run command. Each template's README shows an example.
4. Choose a maze, then click "Build" (if your language needs it) and "Run".

The C++ template starts with a simple left wall follower:

```cpp
while (true) {
    if (!API::wallLeft()) {
        API::turnLeft();
    }
    while (API::wallFront()) {
        API::turnRight();
    }
    API::moveForward();
}
```

Replace it with your own algorithm. Use `API::setWall()`, `API::setColor()`, and `API::setText()` to draw what your mouse is thinking, such as the walls it has found and the FloodFill value of each cell. The [Mouse API](https://github.com/mackorone/mms#mouse-api) section of the README describes every command.

!!! warning
    Your program talks to mms through stdout, so do not use it for debug messages. Print them to stderr instead (e.g. `std::cerr` in C++).

## MicroMouse ROS 2 Simulator

![The MicroMouse ROS 2 Simulator, with a robot driving through a maze while its sensor readings update](https://raw.githubusercontent.com/UBIEEE/MicroMouseSimulatorROS2/main/docs/demo.gif){ width=600 }

Our [MicroMouse ROS 2 Simulator](https://github.com/UBIEEE/MicroMouseSimulatorROS2) simulates your robot at the level of its hardware. You send it velocities, and it sends back readings from IR sensors, wheel encoders, an IMU, and buttons. You can configure it to match your robot's shape and sensor placement.

It communicates over [ROS 2](https://docs.ros.org), which lets separate programs exchange messages through named "topics". For example, your code publishes velocities to the `cmd_vel` topic and subscribes to `encoders/left` to read the left encoder.

### When to Use It

- You are working on [robot control and navigation](robot-control-and-navigation.md): detecting walls, staying centered, tracking your robot's position, or turning smoothly.
- You want to try different sensor positions and angles before you build your robot.
- You want to run your robot's actual code on your computer and step through it with a debugger (see [Running Your Robot's Code in the Simulator](#running-your-robots-code-in-the-simulator)).
- You want to know how well your code handles noisy sensors, mismatched wheels, and wheel slip.

### How to Use It

First, install ROS 2 and the other dependencies by following the [simulator's README](https://github.com/UBIEEE/MicroMouseSimulatorROS2#building), which has instructions for Ubuntu and macOS.

Then, in a terminal with ROS 2 sourced, build and run the simulator:

```sh
git clone https://github.com/UBIEEE/MicroMouseSimulatorROS2.git
cd MicroMouseSimulatorROS2
cmake --preset release
cmake --build --preset release
./build/release/micromouse_simulator
```

You can control the robot without writing any code. In a second terminal, also with ROS 2 sourced, try these commands:

```sh
# Drive forward at 0.2 m/s while turning left
ros2 topic pub -r 50 /cmd_vel geometry_msgs/msg/Twist \
    "{linear: {x: 0.2}, angular: {z: 0.5}}"

# Turn on an IR emitter, then watch its sensor's readings
ros2 topic pub --once /ir/front_left/emitter std_msgs/msg/Bool "{data: true}"
ros2 topic echo /ir/front_left/reading
```

The robot keeps its last velocity after you stop the first command. Click "Reset to start" to stop it and put it back at the start.

The README describes [every topic](https://github.com/UBIEEE/MicroMouseSimulatorROS2#topics).

!!! tip "Sharing a network"
    ROS 2 programs automatically find each other over the local network. If another team is using the simulator on the same Wi-Fi, you could end up driving each other's robots! To prevent this, run this in each terminal before starting a ROS 2 program:

    ```sh
    export ROS_AUTOMATIC_DISCOVERY_RANGE=LOCALHOST
    ```

### Simulating Your Own Robot

Describe your robot in a configuration file, then pass it to the simulator with `--config`. You only need to include the settings that differ from the defaults. For example:

```yaml
robot:
  # Units are millimeters and degrees. (0, 0) is the middle of the axle.
  # +x is forward, +y is left, and angles are counter-clockwise.
  track_width: 70
  wheel_diameter: 32
  encoder_resolution: 600  # Counts per wheel revolution, after gearing

  ir:
    sensors:
      - {name: left, x: 30, y: 25, angle: 90}
      - {name: front, x: 45, y: 0, angle: 0}
      - {name: right, x: 30, y: -25, angle: -90}
```

See [example.yaml](https://github.com/UBIEEE/MicroMouseSimulatorROS2/blob/main/config/example.yaml) for all of the settings.

### Adding Realistic Errors

By default, the simulated robot is perfect: it moves exactly as commanded and its sensors have no noise. Start with this, since it makes bugs in your logic easier to find.

Once your code works, run the simulator with `--realistic` to add sensor noise, gyro bias, mismatched wheels, and wheel slip. You can also adjust each error while the simulator is running from Pages > Errors. If your robot drifts into walls with errors turned on, it will almost certainly do the same in a real maze.

To measure how far off your position tracking is, compare it to the robot's true position from the `ground_truth/pose` topic. Only use this for testing, since your real robot will not have it.

## Running Your Robot's Code in the Simulator

The best way to use the ROS 2 simulator is to run the same code that runs on your robot. Our [example firmware project](https://github.com/UBIEEE/MicroMouseSimulatedFirmwareExample) shows how to do this. It can be built for either an STM32F405 or your computer.

### How It Works

The project separates the code that decides what to do from the code that controls hardware:

| Folder (in `firmware/`) | Contents | Robot | Desktop |
| --- | --- | :---: | :---: |
| `include/`, `lib/` | Your robot's logic, such as driving and maze solving | :material-check: | :material-check: |
| `platform/robot/` | Hardware functions that control the STM32's peripherals | :material-check: | |
| `platform/desktop/` | Hardware functions that talk to the simulator | | :material-check: |
| `tests/` | Unit tests for your robot's logic | | :material-check: |

The logic only controls hardware through a small set of functions. For example, these are the functions for the motors and encoders:

```cpp
void MotorsSetPercentOutputs(float left, float right);
void MotorsGetEncoderVelocities(float &leftMMPS, float &rightMMPS);
```

Each platform has its own version of these functions. On the robot, `MotorsSetPercentOutputs()` should set the PWM outputs. On desktop, it converts the outputs to a velocity and publishes it to `cmd_vel`. The rest of your code does not know the difference.

This only works if your logic never uses the hardware directly, so do not call any STM32 HAL functions from `lib/`.

### Trying the Example

You will need the simulator from the previous section. Clone the example project next to it, then build the desktop version with ROS 2 sourced:

```sh
git clone https://github.com/UBIEEE/MicroMouseSimulatedFirmwareExample.git
cd MicroMouseSimulatedFirmwareExample/firmware
cmake --preset desktop
cmake --build --preset desktop
```

Start the simulator using the example robot's configuration:

```sh
../../MicroMouseSimulatorROS2/build/release/micromouse_simulator \
    --config platform/desktop/simulator.yaml
```

In a second terminal, run the firmware from the same folder:

```sh
./build_desktop/micromouse-firmware
```

Click "Button a" in the simulator. The robot should drive forward until its front sensors see a wall.

To build for the STM32 instead, install the Arm toolchain and use the `robot` preset. The project's [README](https://github.com/UBIEEE/MicroMouseSimulatedFirmwareExample#readme) explains this, along with how to flash your robot and run the unit tests.

### Using It for Your Robot

1. Update `include/MicroMouse/RobotConstants.hpp` and `platform/desktop/simulator.yaml` to match your robot. The dimensions in these two files must always agree.
2. Add functions for any other hardware you have, such as an IMU, to both platforms.
3. Write your robot's logic in `lib/`, starting from `RobotProcess()` in `Robot.cpp`, which runs every 10 ms. Test it in the simulator as you go.
4. Fill in the functions in `platform/robot/Core/Src/Hardware/`. They are empty in the example because they depend on how your robot is wired. If you use a different STM32, you will also need to generate a new project for it with STM32CubeMX.

If you are not using an STM32, you can still use the same structure. Most of your changes will be in the `platform/robot/` folder and the build files.

## Suggested Workflow

1. __Write your algorithm in mms__ until it reliably solves many different mazes.
2. __Develop your robot's movement in the ROS 2 simulator__, first with a perfect robot and then with realistic errors.
3. __Add your algorithm to your robot's code__ and solve full mazes in the ROS 2 simulator.
4. __Test on your real robot.__ Tune your motor controllers and calibrate your sensors, then go back to the simulator whenever you need to track down a bug in your logic.

Both simulators can load mazes from the [mazefiles](https://github.com/micromouseonline/mazefiles) collection, which has hundreds of mazes from real competitions.
