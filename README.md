# SignalSense

**AI-powered adaptive traffic signal control on NVIDIA Jetson**

Fixed-time traffic signals waste time. A lane can be empty while its
light is still green, and a busy lane still has to wait its turn.
This project tries to fix that by watching the actual traffic and
adjusting the signal timing based on it.

<p align="center">
  <img src="images/model-junction-detection.jpg" width="48%" alt="YOLO detecting toy vehicles on the model junction">
  <img src="images/simulation-detection.png" width="48%" alt="YOLO detecting vehicles and an ambulance in the simulated intersection">
</p>
<p align="center"><em>Live detection on our model junction (left) and on the simulated intersection (right)</em></p>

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

## System overview

<p align="center">
  <img src="images/block-diagram.png" height="520" alt="Block diagram: camera, Jetson, detection, density estimation, timing logic, signal control">
</p>

## Hardware used
- NVIDIA Jetson Nano Orin, runs the detection model
- USB/CSI camera, captures the traffic feed
- ESP32, drives the traffic-light LEDs (connected to the Jetson over USB)
- LED lights for red, yellow, green
- Relay module, lets the Jetson switch the LEDs on and off
- 12V power supply

<p align="center">
  <img src="images/wiring-diagram.jpg" width="60%" alt="Wiring diagram: Jetson, ESP32 and traffic-light LEDs">
</p>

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
Tested on two setups:

1. **A small model junction** built with toy vehicles, with the camera
   looking down on the road.
2. **A simulated four-way intersection**, run as a video feed through
   YOLO on the Jetson.

<p align="center">
  <img src="images/simulation-intersection.jpg" width="60%" alt="Simulated four-way intersection used for testing">
</p>

Traffic was tested at low, medium and high density. Detection worked well
in normal lighting. Signal timing adjusted correctly when vehicle count
changed, and we observed reduced waiting time and smoother traffic flow.

The model also has an ambulance class. It was confident on the simulated
ambulance (0.91), but less reliable on the toy model, where it labelled
the white car as an ambulance at only 0.51 confidence.

## Limitations
- Accuracy drops in low light or heavy rain
- Vehicles overlapping in the frame can be missed
- Camera angle and placement affects detection accuracy
- Emergency-vehicle detection is less reliable on the toy-model setup
- Currently tested on a single intersection setup, not multiple
  connected junctions

## What I'd add next
- Test with more lanes at once
- Improve emergency-vehicle detection and test priority handling
- Improve detection in bad lighting
- Multi-junction coordination and IoT/cloud integration

## Project poster

<p align="center">
  <img src="images/poster.jpg" width="70%" alt="Project poster">
</p>

## Cost
Rough parts cost came to about ₹51,500. Breakdown in hardware/components_list.md

## Team
Built by Lakshmi Nair, Melvin, Niranjan K S, Poojith Raj R
Guided by Dr. Bejoy Varghese, Dept. of ECE, FISAT

## License
MIT
