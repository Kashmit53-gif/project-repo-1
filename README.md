# Neon Aura AR: Advanced Hand Tracking Experience

Neon Aura AR is an immersive, browser-based Augmented Reality (AR) application that transforms your hand movements into a symphony of light, geometry, and sound. Using Google’s MediaPipe Hands, it tracks skeletal data in real-time to generate interactive "Chakra" seals, lightning arcs, and a reactive synthesizer.



# Key Features


1. Dynamic Visual Effects

•	The Chakra Eye: Spreading your fingers wide (or bringing two hands together) manifests a complex, rotating "magic circle" in your palm. The central "eye" opens and closes based on hand orientation.

•	Finger-Tip Trails: Each fingertip emits persistent spark particles and glow trails.

•	Inter-Hand Lightning: Bringing both hands close creates jagged electric arcs and rainbow gradients connecting corresponding fingertips.

•	Digital Background: A "Matrix-style" rain or starfield that reacts to the speed of your movements—faster motion increases the velocity of the rain.



2. Gestural Audio Engine

•	The "Hum" (Theremin): Moving two hands closer together increases the pitch and volume of a continuous sub-bass hum.

•	Hand-Piano: Each finger acts as a key. Pinching your thumb to your index, middle, or ring finger triggers specific piano notes.

•	Air-Drumming: * Left Fist: Triggers a heavy Kick Drum.

•	Right Fist: Triggers a Snare Drum.

•	Clap: Detects palm collisions to trigger a visual shockwave and a rhythmic kick.

3. Thematic Environments

Switch between different visual modes via the UI:

•	Rainbow: Shifting HSL spectrums.

•	Cyberpunk: Neon pinks and cyans.

•	Lava: Molten oranges and deep reds.

•	Galaxy: Cosmic purples and blues.



# Technology Stack

•	MediaPipe Hands: High-fidelity palm and finger tracking.

•	HTML5 Canvas (2D): A dual-canvas system. One for "motion blur" and persistence (bgCanvas), and one for high-framerate interaction (mainCanvas).

•	Web Audio API: Used for real-time frequency modulation, oscillators, and noise-based drum synthesis.

•	CSS Glassmorphism: A transparent, blurred HUD for real-time stats (FPS, Gesture detection, Spread percentage).



# How to Run

  1.	Requirement: A modern browser (Chrome/Edge recommended) and a webcam.
	2.	Hosting: Due to camera permissions, this must be served over https or localhost.
	3.	Usage:

•	Open the file.

•	Click "Enter Experience" (this unlocks the AudioContext).

•	Grant Camera Permissions.

•	Hold your hands up to the camera to begin.



# Controls & Gestures

Action	Result
Open Palm Wide	Summon the Rotating Chakra Circle
Pinch (Left Hand)	Play Piano Notes (A, B, C, D)
Pinch (Right Hand)	Play Piano Notes (E, F, G)
Make a Fist	Trigger Percussion (Left=Kick / Right=Snare)
Clap Hands	Visual Shockwave + Kick
Move Hands Fast	Accelerate the Matrix Background

 
# Technical Notes

•	Mirroring: The camera feed and canvas are horizontally flipped (scaleX(-1)) to provide a natural "mirror" experience.

•	Optimization: The app uses a requestAnimationFrame loop and handles 10,000 "hovering pixels" in the palm effect using a pre-calculated particle array 
to ensure high performance on desktop and laptop devices.
