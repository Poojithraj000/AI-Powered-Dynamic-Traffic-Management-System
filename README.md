# Traffic Signal AI

Fixed-time traffic signals waste time. A lane can be empty while its 
light is still green, and a busy lane still has to wait its turn. 
This project tries to fix that by watching the actual traffic and 
adjusting the signal timing based on it.

## What it does
A camera watches a traffic lane. YOLO detects and counts the vehicles 
in the frame, cars, buses, trucks, motorcycles. Based on how many 
vehicles are waiting, the system decides how long the green light 
should stay on, instead of using a fixed timer.

## How the timing is calculated
Tg = Tmin + (N × k)

Tg = green signal duration
Tmin = minimum time given to every lane, even if it's empty
N = number of vehicles detected
k = extra time added per vehicle

So a lane with more vehicles gets more green time, but every lane 
still gets a minimum amount, so no lane is ignored.

## Hardware used
- NVIDIA Jetson Nano Orin, runs the detection model
- USB/CSI camera, captures the traffic feed
- LED lights for red, yellow, green
- Relay module, lets the Jetson switch the LEDs on and off
- 12V power supply

## Software used
- Python
- OpenCV, for reading and processing video frames
- PyTorch, to run the YOLO model
- TensorRT, to make the model run faster on the Jetson

## How it works, step by step
1. Camera captures a frame
2. YOLO detects vehicles in the frame and counts them
3. The signal timing formula runs using that count
4. The Jetson sends a signal through GPIO to switch the LEDs

## What I tested
Tested on [describe your actual test setup, e.g. a single lane, a small 
prototype junction with model vehicles, or whatever you actually did]. 
Detection worked well in normal lighting. Signal timing adjusted 
correctly when vehicle count changed.

## Limitations
- Accuracy drops in low light or heavy rain
- Vehicles overlapping in the frame can be missed
- Camera angle and placement affects detection accuracy
- Currently tested on a single intersection setup, not multiple 
  connected junctions

## What I'd add next
- Test with more lanes at once
- Try detecting emergency vehicles and giving them priority
- Improve detection in bad lighting

## Cost
Rough parts cost came to about ₹51,500. Breakdown in hardware/components_list.md

## Team
Built by Lakshmi Nair, Melvin, Niranjan K S, Poojith Raj R
Guided by Dr. Bejoy Varghese, Dept. of ECE, FISAT

## License
MIT
