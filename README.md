# GazeClicker

GazeClicker is an experimental macOS app that lets you left-click by looking at a target and then glancing left. It uses a standard webcam and [OpenFace](https://github.com/TadasBaltrusaitis/OpenFace) to estimate where you're looking on the screen.

![A red gaze marker moves between two folders on the macOS desktop](docs/images/gaze-tracking.gif)

The red dot tracks the user's gaze. The blue highlight shows which folder is selected. In this demo, the model learned two patterns from the user's gaze just before each mouse click.

- **Folder 44 (left)** was the likely target when the user looked down (↓).
- **Folder 45 (right)** was the likely target when the user shifted their gaze from right to left (←).

These patterns were specific to the experiment. The current app uses the confirmation gesture described under [Usage](#usage).

## Requirements

- macOS, a webcam, and a C++17 compiler
- CMake, OpenCV 4, OpenBLAS, Boost, dlib, and wget
- Camera access for gaze tracking and Accessibility access for mouse clicks

## Build and run

Download the face models before configuring CMake so it can copy them into the build directory.

```bash
git clone https://github.com/JungahGoak/GazeClicker.git
cd GazeClicker
bash download_models.sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --target GazeClicker
./build/bin/GazeClicker -device 0
```

To use another webcam, replace `0` with its device index.

## Usage

GazeClicker starts in learning mode. Each mouse click trains a model on the gaze movements that preceded it.

1. Choose **GazeClicker → predict mode** from the macOS menu bar.
2. Look at the target for 1.5 seconds until the confirmation prompt appears.
3. Look left to confirm or right to cancel. Hold your gaze there until the prompt closes 1.5 seconds later.

If you confirm, GazeClicker clicks the original target. Start with large buttons, since small targets are harder to select accurately.

## How it works

### Reducing gaze jitter

GazeClicker estimates where each eye is looking on the screen and averages the two positions. Watch the red dot in these recordings. The raw estimate jumps between frames, especially when the user blinks. A Kalman filter combines each new measurement with a prediction based on previous frames to smooth the movement.

| Raw gaze estimate | With a Kalman filter |
| --- | --- |
| ![The red dot jitters and jumps vertically](docs/images/gaze-raw.gif) | ![The red dot follows a smoother path across the desktop](docs/images/gaze-filtered.gif) |

### Reaching the screen edges

After smoothing, the red dot still tended to stop short of the corners. GazeClicker adjusts the scale based on the gaze point's distance and direction from the screen center. This lets the dot travel farther near the edges.

![With directional scaling, the red dot reaches the corners of the desktop](docs/images/gaze-scaled.gif)

### Predicting the click target

An experimental hidden Markov model estimates the intended region from recent gaze movements. The [click handler](lib/local/DwellClick/src/Click.cpp) currently uses the position recorded when you held your gaze on the target. The model's prediction does not change where the click lands.

## License and citation

See the [OpenFace license](OpenFace-license.txt) and [copyright notice](Copyright.txt) for terms of use. If you use OpenFace in research, please cite the original paper.

Tadas Baltrušaitis, Amir Zadeh, Yao Chong Lim, and Louis-Philippe Morency. *OpenFace 2.0: Facial Behavior Analysis Toolkit*. IEEE International Conference on Automatic Face and Gesture Recognition, 2018.
