# Runtime features

Shown in the **Runtime** tab of the "Capabilities" section, in this order.
Same format as `features/designtime.md` — see `features/README.md` for the full
reference (fields, icon names, the marker line).

<!-- features -->

## Signed releases, shadow first
- enabled: true
- icon: rocket
- video: gifs/05-release.gif
- panel: flexdeploy — releases
Signed releases with approvals, a shadow run beside the current version, then rollout in waves with health checks and roll back.

## Unified monitoring
- enabled: true
- icon: gauge
- video: gifs/06-monitor.gif
- panel: flexmonitor — overview
Components, devices, signals, logs and runtime requirement monitors in one view, with alarms while no studio is open.

## Connect to existing machines
- enabled: true
- icon: link
- video: gifs/connect.gif
- panel: flexconnect — explore
Explore OPC UA servers, TwinCAT controllers, ROS 2 robots and PLC I/O, watch and log values live, and hand what you need to the model. Strictly read-only towards the machine.

## Capture on the machine, datasets for ML
- enabled: true
- icon: download
- video: gifs/capture.gif
- panel: flexconnect — capture
Record a machine's signals on the device next to it, or on your own computer, read-only. Find the moments that matter on a timeline, and turn a capture window into a dataset release for flexML, the learning app — or replay it in tests and simulations.
