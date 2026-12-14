# Tactile Atlas — ArtFrame × GelSight Mini

A Windows desktop acquisition workstation built with PySide6/Qt. It embeds Golan Levin's **actual p5.js GelSight viewer**, including its local MLP/WASM reconstruction, 50-frame untouched calibration, depth view and rotatable mesh. A fourth panel shows RGB-encoded surface normals. Native controls handle the ArtFrame independently of the viewer.

[**Windows guide with 28 screenshots**](docs/window-guide.md) · [Get the full grid and analysis tools](https://github.com/JeffreyYijiWang/tactile-atlas)

[![ArtFrame capture, wrinkle alignment and Touch Library workflows](docs/windows/workflows.png)](docs/window-guide.md)

## Run on Windows

```powershell
python -m venv .venv
.\.venv\Scripts\python -m pip install -e '.[dev]'
.\.venv\Scripts\python -m tactile_atlas.app
```

Or run `launch.ps1` after installation. The application starts in **Simulator**, never connects to a machine automatically, and bundles its viewer assets for offline use. `build-windows.ps1` creates a folder-based Windows executable; keep the whole output folder together.

## Try the simulator

1. Wait for live images, then click **Zero untouched gel**. Wait for 50 processed frames.
2. Click **Home machine** (simulated). No hardware is used.
3. In Settings choose the target force, stop limit, tiny Z step, descent feed, safe Z range, and grid.
4. Double-click a grid cell to lift and position. Use the Z buttons for fine movement, **Press to target + capture** for one contact, or **Scan all cells** for a serpentine scan.
5. **STOP / Escape** latches a stop. Reconnect to start a new session.

Simulation has a synthetic height-varying surface and a known spring force. The bundled reconstruction model sees synthetic images, so its simulated depth is illustrative. Simulated force never comes from a model masquerading as calibrated Newtons.

## Hardware commissioning

Select **ArtFrame + GelSight**, the correct COM port and UVC camera index, then Connect. Select Home explicitly. The serial adapter uses 115200 baud, 8N1, CR-terminated commands, `G21 G90`, machine-coordinate `G53 G1` moves, and `?` reports. It requires **MPos** reports, checks the final position within 0.005 mm, and waits for both acknowledgement and Idle. An `ok` alone is not a completed move. Configure firmware reporting to supply MPos if needed.

Verify the configured machine coordinate envelope against your firmware before arming. Defaults are X=457.2, Y=609.6, Z=60 mm, with Z+ upward, following the prose in the supplied ArtFrame reference. Its Processing example swaps X/Y, so do not assume that example matches your installation. Negative machine-coordinate setups need an adapted envelope; this prototype rejects them.

Set clearance **above the highest object and fixtures** and set the lowest permitted Z to protect the mount and gel. Verify your physical stop. Default contact steps are 0.02 mm at 2 mm/min; the application caps descent configuration at 0.1 mm and 10 mm/min. Default lift/travel is 120 mm/min. The 14 × 10 mm cell footprint is an editable example, **not a verified measurement of your sensing area**. Measure the useful sensor footprint and its orientation in machine XY. A cell's coordinate is its sensor-center position; edge coverage depends on footprint and overlap. Changes to Settings take effect on the next operation.

Acquire the untouched reference, load a force model, and check the setup verification box to arm hardware. Lateral movement always lifts to clearance first and requires a fresh no-contact estimate. Descent takes one small step, waits for actual motion completion and settling, then waits for a newly acquired camera frame. Three distinct in-band frames trigger capture and retraction. Overshoot aborts without an automatic capture. Each new cell searches for contact independently, allowing varying object heights within the configured Z interval.

Stops, invalid data, stale feedback, serial errors, controller alarms, target overshoot and travel exhaustion latch a feed hold. A contact search also times out after 180 seconds; at the default 2 mm/min, this allows less than 6 mm of descent once settling/acquisition time is included. Set clearance close above the verified tallest object, and plan scans in height bands when variation exceeds that search range. There is no automatic resume or recovery movement after a fault: inspect the machine and recover/reconnect deliberately. `!` is **software feed hold, not a hardware emergency stop**. Reconnecting does not cancel a retained firmware planner queue; recover/reset the controller using its documented procedure before reconnecting and homing.

This is an experimental supervisory loop on Windows, **not hard real-time or a certified force limiter**. Step size, camera buffering, host scheduling, model error and machine stopping distance can produce force overshoot. Homing is a separate user-requested machine operation and is not image-force guarded. Hardware commissioning and load-cell validation have not been performed here.

## Geometry calibration versus force calibration

The calibration in the linked viewer is included. It averages 50 unloaded reconstructed frames and subtracts that baseline. Its depth is explicitly **solver units, not calibrated millimeters**. It does not identify a force law. Normal colors encode `(-gx,-gy,1)/norm`, with XYZ mapped from [-1,1] to RGB [0,255]; they represent the model's surface gradients, not force direction.

The force baseline fits reference-relative RGB statistics to measured **normal force in Newtons**. This is total normal force, not pressure in Pa. Pressure would additionally require a physically calibrated contact-area/force-density model. The provided baseline is intentionally modest and is not CANFNet or FeelAnyForce. Neither arbitrary-object generalization nor a guaranteed force bound is claimed.

To calibrate:

1. Lock the camera identity, exposure/lighting, crop, gel and processing settings. Zero the unloaded sensor.
2. Use an external loading jig/load cell to apply known loads; the initial calibration does not require automatic machine descent. Save samples with the **measured load** entered in the Calibration tab. Include zero and at least five load levels. Use many shapes/contact positions and repeated load/unload trials.
3. Collect independent trials/objects into separate `train` and `validation` directories using Capture folder. Do not split adjacent frames from a single press between the two sets. Each split requires at least ten labeled captures.
4. Fit the experimental model:

```powershell
.\.venv\Scripts\python -m tactile_atlas.calibrate --train data/train --validation data/validation --output force-model.json
```

5. Review held-out MAE and maximum error, then test again on the actual objects. Load the JSON in the app. The empirical maximum error is added to the estimated force when evaluating the stop threshold; **it is not a statistical guarantee**. Target plus error must be below the stop limit, and the stop limit must be within the calibrated load range. Out-of-domain image features are rejected.

The model is tied to the processing signature (camera index, crop, lambda, inference mode, smoothing). A camera index alone is not physical sensor identity: changing sensor, gel, exposure, illumination or mount requires new validation/calibration. Do not zero under load. A changed crop or invalid geometry baseline disarms motion and invalidates the unloaded image reference. During feedback, temporal input smoothing is disabled to avoid hidden lag.

## Saved acquisition

Each contact gets a unique folder beneath `captures/` (or your chosen directory):

- `rgb.png`, `mask.png`, `depth_preview.png`, `normal_map.png`.
- `measurement.npz`: original float depth, normals, RGB, reference and force features.
- `mesh.obj`: full resolution geometry in pixel XY / solver-unit Z.
- `metadata.json`: machine position, cell, settings, simulated flag, estimated force, empirical error, frame identity/age, processing signature and force-model hash.
- `viewer.png`: a desktop viewer screenshot taken when the capture notification reaches the UI. The screenshot is illustrative and may be a later display frame; measurement files all use the same selected observation.

Camera and motion run outside the UI thread. Reconstruction runs in the embedded local viewer; Python receives the same processed RGB/depth/gradient frame. A latest-frame mailbox prevents an inference backlog. Frame timestamps originate before native camera reads, not after inference. While this detects stalled acquisition/processing, it cannot prove that a camera driver has no internal buffering. The default feedback timeout is 2 seconds; reduce it only after measuring sustained acquisition latency on your computer. After a capture the stationary controller waits for new feedback before further contact motion. Only one G-code motion is outstanding. Changes are validated before a scan; the grid uses the footprint times `(1-overlap)`.

## Verification

```powershell
.\.venv\Scripts\python -m pytest -q
.\.venv\Scripts\python tests/desktop_smoke.py
```

The desktop smoke test opens Qt, loads the local WASM model, zeroes the synthetic sensor, runs a two-cell scan, verifies captured output, and exits. It never selects real hardware. Unit tests cover serial acknowledgements versus motion completion, fragmented reports, alarms, limits, stale feedback, stop latching, grid order, clearance and target capture.

## Sources and attribution

- [Golan Levin / Creative Inquiry viewer](https://github.com/CreativeInquiry/gelsight-mini-browser-tool), vendored at `e1a864253d92f411691726a33bed7af32b9e1d5f`. Local changes: the desktop bridge, one reconstruction result hook, and local bridge script tags. Original headers, technical documentation and model assets are preserved.
- [ArtFrame real-time reference supplied by the user](https://github.com/golanlevin/DrawingWithMachines/tree/141ff0ba6bf7753a33bacf1823cceb1fe8771e1a/realtime/artframe_realtime).
- [GelSight Robotics SDK](https://github.com/gelsightinc/gsrobotics), the source family of the bundled geometry model.
- [Yuan et al., GelSight geometry and force](https://www.mdpi.com/1424-8220/17/12/2762): geometry reconstruction and learned force inference are distinct calibration problems.
- [CANFNet: pixelwise contact and normal-force estimation](https://niklasfunk.com/publication/canfnet-gelsight-preprint/): an avenue for upgrading to learned spatial force maps.
- [FeelAnyForce](https://arxiv.org/abs/2410.02048): force regression trained with labeled indentations, with adaptation across sensors. Its published performance is not a performance claim for this application.

SPDX-License-Identifier: GPL-3.0-or-later. See `LICENSE`, `THIRD_PARTY_NOTICES.md` and the vendored technical documentation. This app retains the upstream viewer's GPL distribution intent; bundled runtimes retain their own notices.

## Windows Sensel Morph pressure

The native application now includes a pressure-only Windows COM adapter, pressure preview/export, explicit tare, qualified force feedback, and registered XY pad boundaries. See [Morph Windows setup](docs/morph-windows.md). Machine homing and Z clearance/floor remain separate from pad-edge registration. Hardware behavior is not yet bench-validated.
