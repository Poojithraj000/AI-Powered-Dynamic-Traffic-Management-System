# AdaptiveFlow
A traffic signal system that uses YOLOv11 to detect vehicles in real time and change signal timing based on how much traffic is actually there, instead of using fixed timers.

# Traffic Signal AI

[Short video or GIF showing detection working]

## What this project does
Most traffic signals run on fixed timers, so they don't adjust to real 
traffic conditions. This project uses YOLOv8 to detect vehicles from 
camera footage and adjusts the green light duration based on how many 
vehicles are actually waiting.

## Why I built this
A short honest paragraph. Talk about the actual problem you noticed 
(traffic jams, wasted time at empty intersections, whatever your real 
motivation was). Keep it personal, not corporate.

## How it works
Explain the pipeline in normal words:
1. Camera feed comes in
2. YOLOv8 detects and counts vehicles
3. The system decides how long the green light should stay on
4. Signal timing updates

Add a simple diagram if you can.

## Results
What did you actually measure. Even rough numbers help:
"In my test videos, average wait time dropped by X percent compared 
to a fixed 30 second signal."

## How to run it
Plain steps. Assume someone with basic Python knowledge is reading it.

## What I would improve next
Be honest about weak points. This is normal and expected, not a 
weakness to hide.

## Tools used
YOLOv8, OpenCV, Python (list what you actually used)

## License
MIT
