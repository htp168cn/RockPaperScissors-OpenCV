# OpenCV Rock Paper Scissors AI

**Developed by Akshay Gurav**
**GitHub:** [RockPaperScissors-OpenCV](https://github.com/Akshay-gurav-31/RockPaperScissors-OpenCV)

A real-time Rock, Paper, Scissors gesture recognition system built using Python, OpenCV, and YOLO object detection, featuring a clean interface, animated feedback, and multi-round gameplay.

---

## Snapshots

![Snapshot 1](images/snapshots-1.jpg)
![Snapshot 2](images/snapshots-2.jpg)

---

## Quick Setup & Run

### 1. Clone Repository

```bash
git clone https://github.com/Akshay-gurav-31/RockPaperScissors-OpenCV.git
cd RockPaperScissors-OpenCV
```

### 2. Install Dependencies

```bash
pip install opencv-python ultralytics numpy
```

### 3. Run the Application

**Static image (default, no camera required):**

```bash
python app.py --image images/snapshots-1.jpg
```

If a display is available, the game window opens and runs on the static frame. If no display is detected (e.g. a headless server), it renders one composited frame, saves it to `output/result_<image>.png`, prints the detections, and exits.

**Live camera:**

```bash
python app.py --camera
```

**Note:** If a virtual camera opens instead of your actual camera, press `N` to switch. Press `ESC` to exit.

---

## Features

* Real-time hand gesture detection (Rock, Paper, Scissors)
* YOLO-based object detection
* AI opponent with automated move selection
* Split-screen interface:

  * Left panel displays AI move
  * Right panel shows live camera feed with detection overlay
  * Center area shows score, round status, and game indicators
* Countdown system before confirming moves
* Multi-round gameplay with score tracking
* Smooth UI rendering with OpenCV

---

## How to Play

1. Show your hand gesture in front of the camera
2. Press `SPACE` to lock the detected move
3. Wait for the countdown to complete
4. The AI reveals its move
5. The result is displayed and scores are updated
6. Continue until all rounds are completed

---

## Controls

| Key   | Action                      |
| ----- | --------------------------- |
| SPACE | Lock detected move          |
| R     | Restart or start a new game |
| N     | Switch camera               |
| ESC   | Quit application            |

---

## Tech Stack

* Python
* OpenCV
* Ultralytics YOLO
* NumPy

---

## Notes

* Ensure adequate lighting for better detection accuracy
* Keep your hand clearly visible within the frame
* Detection performance may vary with background and camera quality

---

## Contributing

Contributions are welcome. You may fork the repository and submit pull requests for improvements.

---

## License

This project is open-source and available under the MIT License.
