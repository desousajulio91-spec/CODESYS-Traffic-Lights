# Traffic Light Sequencer Control (CODESYS Ladder Diagram)

A four-step two-way (North/South and East/West) traffic light controller implemented in **CODESYS** using **Ladder Diagram (LD)** and an interactive **Visualization** simulation with variable step timing.

## Overview & Logic Design
* **State-Machine Sequencer (`iStep`):** Uses an integer step pointer (`1` to `4`) driven by a `TON` timer (`StepTimer`) rather than tangled output interlocks.
* **Variable Timing:** Dynamically adjusts `tDuration` based on the active step (`T#15S` for main phases and `T#5S` for transition phases) before advancing `iStep` and wrapping cleanly back to `1`.
* **Output Decoding:** Maps `iStep` states via `EQ` comparison blocks to North/South and East/West signal outputs (`bNS_Red`, `bNS_Yellow`, `bNS_Green`, `bEW_Red`, `bEW_Yellow`, `bEW_Green`).
* **Visualization:** Simulates a four-way intersection with a street background and traffic light signal assemblies positioned cleanly above the road layer.

## Ladder Logic & Visualization

### Rungs 1–4: Variable Duration, Timer & Step Advancement
Sets `tDuration` (`15s` or `5s`) according to `iStep`, runs `StepTimer` (`TON`) with self-reset via `StepTimer.Q`, and increments `iStep` (`1` through `4`, wrapping back to `1`).

![Rungs 1 to 4 Ladder Logic](docs/rungs-1-4-timing-and-step.png)

### Rungs 5–8: North/South Signals & East/West Red Output
Decodes `iStep` states for `bNS_Red`, `bNS_Yellow`, `bNS_Green`, and `bEW_Red`.

![Rungs 5 to 8 Ladder Logic](docs/rungs-5-8-ns-and-ew-red.png)

### Rungs 9–10: East/West Yellow & Green Outputs
Decodes `iStep` states for `bEW_Yellow` and `bEW_Green`.

![Rungs 9 to 10 Ladder Logic](docs/rungs-9-10-ew-yellow-and-green.png)

### Four-Way Intersection Visualization
Displays the four-way road intersection background with North/South and East/West traffic light assemblies overlaid for visual simulation.

![Four-Way Intersection Visualization](docs/intersection-visualization.png)

## How to Run
1. Open `codesys/TrafficLight_Sequencer.projectarchive` in **CODESYS Development System**.
2. Extract/open the project, select a runtime/simulation target, and log in (**Online -> Login**).
3. Start execution (**Debug -> Start** / `F5`) and view the **Visualization** tab.
