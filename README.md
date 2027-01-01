# FrameShift

A small calculator for comparing game performance before and after a settings change. Works offline on a phone or PC with no dependencies.

## Try it

Download index.html and open it in a browser. Enter your average FPS for each run and your target. The example values are sample data. The app doesn't measure your game directly.

## Check the results

- Going from 90 to 150 FPS gives a 66.67% increase and beats a 144 FPS target by 6.
- Going from 120 to 90 FPS gives a 25% decrease.
- Clear a field to see the input warning. Reset restores the sample.

Percentage change is the difference divided by the original FPS, multiplied by 100. Average milliseconds per frame equals 1000 divided by FPS. A higher average can still hide occasional stutters.

Built with HTML, CSS and JavaScript with help from ChatGPT.
