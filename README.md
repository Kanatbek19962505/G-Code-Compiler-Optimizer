# G-Code-Compiler-Optimizer
Black Sky G-Code Optimizer is a fast, client-side (browser-based) tool for analyzing and optimizing control programs (G-code) for CNC machines, lasers, and plotters.

The program works completely locally in your browser, without sending files to the server. The V2 engine analyzes trajectory mathematics, removes junk code from CAM systems, and helps reduce cutting time and wear on machine mechanics.

✨ Key Features (Features V2)
🚀 Smart optimization:

Removing duplicate coordinates (using the G-code modality).

Filtering of micro-movements (Micro-move Filter) based on a configurable tolerance threshold.

Maximum idle and operating speed limit (Feedrate Limit).

, Built-in analyzer (Dashboard):

Calculation of the estimated program execution Time based on the set speeds.

Accurate calculation of the idling distance (G0) and working cuts (G1).

Counting the number of bytes and lines of code saved.

🧠 Advanced parser (State Machine):

Supports absolute (G90) and relative (G91) coordinate systems.

Tracking of modal states (the machine "remembers" the previous commands G0/G1/F).

🎨 Unique UI/UX:

A dark theme with accent colors of the Black Sky brand.

Animated Splash Screen based on SVG.

Synthesized audio accompaniment of interface events using the Web Audio API (without using external audio files).
