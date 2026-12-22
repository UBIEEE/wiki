---
title: MicroMouse Software Unit Testing
---

# Unit Testing

A unit test is a small program that runs one piece of your code with known inputs and checks that it gives the expected result. Unit tests run on your computer in less than a second, so you can run all of them after every change. If a change breaks something that used to work, you will find out right away instead of during a run.

## What to Test

Unit tests work best for code that does not use hardware directly, which is why it is important to [separate your logic from your hardware](code-organization.md#separate-your-logic-from-your-hardware). Good things to test include:

- Your [maze solving algorithm](maze-solving-algorithms.md), using small mazes where you can work out the answer by hand.
- Math such as odometry and unit conversions.
- Your state machines, such as checking that the robot moves to the next state at the right time.

## GoogleTest

Our [example firmware project](https://github.com/UBIEEE/MicroMouseSimulatedFirmwareExample) uses [GoogleTest](https://google.github.io/googletest/), a popular C++ testing framework. CMake downloads it automatically the first time you build the desktop target, so there is nothing extra to install.

Tests go in the `firmware/tests/` folder. Every `.cpp` file in that folder is built into one test program, which is linked with your robot's logic from `lib/` but not with any platform code.

### Running Tests

From the `firmware` folder, build the desktop target and run the tests:

```sh
cmake --preset desktop
cmake --build --preset desktop
ctest --preset desktop
```

To run only some of your tests, add `-R` followed by part of their name, such as `ctest --preset desktop -R MazeTest`.

