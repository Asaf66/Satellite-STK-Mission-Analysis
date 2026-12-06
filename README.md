# Satellite Observation Mission Analysis (STK)

Satellite lab project (B.Sc. Electrical and Electronics Engineering, SCE, specialization in Satellite and Space Systems, 2024).

An imaging satellite is modeled in Ansys STK to observe five predefined ground targets in the U.S. The analysis finds when each target is visible to the satellite's camera, for how long, and at what geometry (azimuth, elevation, range).

![STK 3D scenario](images/scenario_3d.png)

## Mission definition

| Parameter | Value |
|---|---|
| Satellite | `ImagSat`: imaging satellite with communication, radar and remote-sensing payloads |
| Orbit | Circular MEO |
| Altitude | 19,973 km |
| Orbital speed | ~3.88 km/s (lower than the ~7.8 km/s of LEO, since orbital speed drops with altitude) |
| Inclination | 45° |
| Attitude | Nadir pointing (always facing Earth) |
| Sensor | `Camera`: simple conic field of view, 30° half-angle |
| Targets | Bethlehem PA, Denver CO, Houston TX, Las Vegas NV, Seattle WA |
| Analysis period | 14 Aug 2024 09:00 – 15 Aug 2024 09:00 UTC |

## Results

**Access (camera-to-target visibility windows)** in the 24-hour period:

| Target | Passes | Typical pass |
|---|---|---|
| Bethlehem PA | 4 | 7–22 min |
| Denver CO | 4 | 14–22 min |
| Houston TX | 4 | 15–22 min |
| Las Vegas NV | 4 | 16–21 min |
| Seattle WA | 3 | 17–22 min |

Mean pass duration across all targets: about 20 minutes (1,189 s).

![Access times](images/access_times.png)

The **AER report** gives the azimuth, elevation and range from the camera to each target through every pass, which is what a ground or payload pointing schedule would be built from.

## System design

Subsystem block diagram and interfaces:

![Block diagram](images/block_diagram.drawio.svg)

Mission state machine:

![State machine](images/state_machine.drawio.svg)

## Files

| Path | Content |
|---|---|
| `reports/access_summary.txt` | STK Access report: start, stop and duration of every pass, per target |
| `reports/aer_report.txt` | STK AER report: azimuth, elevation and range over time |
| `images/` | Scenario screenshot, access timeline, block diagram, state machine |
| `docs/project_report_HE.docx` | Full project report (Hebrew) |
| `docs/scenario_animation.mp4` | Recording of the STK scenario |
