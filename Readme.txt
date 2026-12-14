# Rock-Paper-Scissors (Computer Vision)

## Overview
A real-time Rock-Paper-Scissors game built using Python, OpenCV, and MediaPipe.

The system uses webcam-based hand gesture recognition to detect player moves and allows interaction against a computer opponent.

## Features
- Real-time hand gesture detection (Rock, Paper, Scissors) from MediaPipe hand landmarks
- Works with the left or right hand (the thumb check is handedness-aware)
- OpenCV-based video processing at 1280x720
- 3-second countdown, then a 1-second capture window decided by a 30-frame vote
- Score tracking with a live on-screen dashboard

## Technologies Used
- Python
- OpenCV
- MediaPipe

## Run it
Install the dependencies and start the game:

    pip install -r requirements.txt
    python stonepapergame.py

Press `s` to start a round and `q` to quit. See README.md for the gesture
patterns, scoring rules, configuration and troubleshooting.

## Objective
To demonstrate practical implementation of computer vision and gesture recognition concepts in an interactive application.
