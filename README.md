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

![Rungs 1 to 4 Ladder Logic] <img width="513" height="329" alt="Screenshot 2026-12-07 174232" src="https://github.com/user-attachments/assets/bf4b14d1-76c8-4b0a-8347-bba50b89e5f4" />

### Rungs 5–8: North/South Signals & East/West Red Output
Decodes `iStep` states for `bNS_Red`, `bNS_Yellow`, `bNS_Green`, and `bEW_Red`.

![Rungs 5 to 8 Ladder Logic] <img width="518" height="340" alt="Screenshot 2026-12-07 174302" src="https://github.com/user-attachments/assets/a76d4966-1821-45a2-83dd-02dff183d0fc" />

### Rungs 9–10: East/West Yellow & Green Outputs
Decodes `iStep` states for `bEW_Yellow` and `bEW_Green`.

![Rungs 9 to 10 Ladder Logic] <img width="518" height="140" alt="Screenshot 2026-12-07 174330" src="https://github.com/user-attachments/assets/0773cb85-9ae4-4db6-b052-902e5c1305ec" />

### Four-Way Intersection Visualization
Displays the four-way road intersection background with North/South and East/West traffic light assemblies overlaid for visual simulation.

![Four-Way Intersection Visualization] <img width="433" height="353" alt="Screenshot 2026-12-07 174353" src="https://github.com/user-attachments/assets/60e29df1-294d-42c8-afe5-763cef71f9a0" />

## How to Run
1. Open `codesys/TrafficLight_Sequencer.projectarchive` in **CODESYS Development System**.
2. Extract/open the project, select a runtime/simulation target, and log in (**Online -> Login**).
3. Start execution (**Debug -> Start** / `F5`) and view the **Visualization** tab.
