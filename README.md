# e-pump — ReaXus CP Class pump control

A C# / WinUI 3 application that runs a **Teledyne ISCO (Teledyne LABS) ReaXus CP Class**
dual-piston pump at **constant pressure** with pressure limits that follow the fault geometry
(1D: stop at **2800 psi**; 2D: stop at **3000 psi**), and records pressure, flow and shear stress
to NumPy `.npz` files. It is meant to run beside the
[NI6451 acquisition application](https://github.com/ke-research-group/NI6451) and follows its
layout, build setup and file naming.

The pump in the lab identifies itself as firmware 196002 v3.0.3: up to 24 mL/min, rated to
10,000 psi. The application reads these limits from the pump on connect rather than assuming them.

## Safety model

The CP Class varies its flow, up to a maximum (`FI`, front panel **FLOW**), to hold a target
pressure (`PS`, front panel **PRESS** with its LED solid). The operator sets the target and the
maximum flow. The stop limit (`UP`, front panel **HI PR**) is not theirs to set: it comes from the
fault geometry selected in the window.

| Geometry | HI PR, where the pump is stopped | Target (PRESS) range | Default target |
| --- | --- | --- | --- |
| **1D** (three pistons) | 2800 psi | up to 2800 psi | 1000 psi |
| **2D** (nine pistons) | 3000 psi | up to 4500 psi | 4000 psi |

In 2D the default target is above HI PR on purpose. The pump runs at its maximum flow and is
stopped at 3000 psi before the target is ever reached.

| Layer | What it does |
| --- | --- |
| `UP` pinned at the geometry's HI PR | The pump stops itself and faults above it. Written on connect, before every run and on every change of geometry, and read back each time. The window has no control for it. |
| Target `PS` (**PRESS**) | The operator's target, within the geometry's range. Written and read back before every run, and polled so that a change on the keypad is seen. |
| Software over-pressure stop | On every poll (2 Hz), a running pump at or above the geometry's HI PR is sent `ST` at once. |
| Geometry guard | The application always starts in 1D. Switching to 2D raises the limits, so it asks for confirmation first. The geometry cannot change while the pump runs or a recording is open. |
| Keypad guard | If HI PR is raised from the front panel, it is put back on the next poll. The keypad can also be locked (`KD`) while connected. |
| Run gating | Run is only sent after `UP`, `PS` and `FI` have been written **and read back**. A pump with an active fault is not started. |
| Window and link | The window will not close or disconnect while the pump runs. Losing contact for 3 poll cycles raises an alarm: the pump keeps running, and the software checks cannot act until it answers again. |

All of these numbers live in [`PumpConfig.cs`](winui/src/EPump.Core/PumpConfig.cs).

## Connecting the pump

The pump has RS-232 (RJ12), micro-USB and Ethernet on the back. All three carry the same
ASCII protocol (9600 baud, 8N1). This application uses a serial port: either the micro-USB
port, or RS-232 through an adapter.

1. On the Windows PC, install the Teledyne SSI USB driver from
   <https://www.teledynessi.com/driver-downloads>.
2. Plug in the micro-USB cable. Device Manager should show a new **COM port**. If it shows
   something else, the driver is not a virtual COM port and this application cannot use it as
   is; report what it shows.
3. Check the link without changing anything on the pump:

   ```
   epump ports
   epump ping COM5
   ```

   `ping` only sends query commands. It prints the firmware, max flow and pressure, pressure
   units, current pressure, flow, limits, set point, faults and leak sensor.
4. Start `EPump.exe`, pick the port, and press **Connect**.

Connecting sets the pump's HI PR (`UP`) to the selected geometry's limit, which is 2800 psi in
1D. It does not change the target pressure;
Run and **Apply to pump** do that. The **Simulator** port runs everything against a built-in
simulated pump, with no hardware.

## Using it

- **Connect / Disconnect**: polling, the live readout and the safety checks run for as long
  as the pump is connected. There is no separate Monitor button.
- **Run & record / STOP PUMP**: every run is recorded, so Run needs an output folder.
  - **Run & record** starts the recording first, then the pump, so the file holds the whole
    start-up. If the pump does not start, the recording is discarded and no run number is used.
  - **STOP PUMP** stops the pump and then saves the `.npz`. It is always enabled, even while
    another command is in flight.
  - If the pump stops by itself, through a safety stop, a fault or its own RUN/STOP key, the
    recording runs on for 5 s to capture the pressure decay, then saves.
  - **Apply to pump** changes the target pressure or the max flow, including while running.
- **Fault geometry**: choose 1D (5 cm or 10 cm) or 2D (50 cm, fixed), as in NI6451. It also sets
  the pressure limits (see the table above). Selecting 2D asks for confirmation. The application
  always starts in 1D, and the geometry is locked while the pump runs or a recording is open. The
  **SHEAR STRESS** tile converts the pump pressure into shear stress on the fault with NI6451's
  formula: pressure × shear-piston area (12.67 × 10⁻³ m²; ×3 for 2D) ÷ (thickness × 0.5 m).
- The constant-pressure card shows the PRESS, HI PR and max flow values the pump reports, so
  they can be compared with its front panel. The pressure plot draws the target as a dashed
  line and HI PR as a red dashed line.
- **Output naming** is read from NI6451's `%LOCALAPPDATA%\Ni6451\naming.json` and never
  written to it:
  - If NI6451 has recorded a run today, the same serial and run are used, assuming NI6451's
    Record was pressed first.
  - Otherwise the app uses the numbers NI6451 will use for its next run.

  Both fields stay editable. The pump file is
  `T{serial}-pump-run{RN}-{yyyyMMdd_HHmmss}.npz`, named after the local start time of the
  recording. It sits next to NI6451's `T{serial}-raw-run{RN}-….npz`.
- An interrupted recording, after a crash or a power cut, stays in a hidden
  `.epump-spool-…` folder. Choosing that output folder again offers **Recover now**. The CLI
  can do the same: `epump recover <folder> --apply`.

## Recording format

The archive is uncompressed, with no object arrays. Load it with `np.load(path, allow_pickle=False)`.

| Array | dtype | Shape | Meaning |
| --- | --- | --- | --- |
| `t_unix` | `<f8` | `(N,)` | Wall-clock time of each poll, Unix seconds (UTC). Use it to align with NI6451 data. |
| `pressure_psi` | `<f8` | `(N,)` | Outlet pressure |
| `shear_stress_mpa` | `<f8` | `(N,)` | Shear stress on the fault, from `pressure_psi` and the recording's fault geometry |
| `flow_ml_min` | `<f8` | `(N,)` | Flow reported by the pump |
| `flow_limit_ml_min` | `<f8` | `(N,)` | `FI`, the max flow |
| `pressure_setpoint_psi` | `<f8` | `(N,)` | `PS`, the target (PRESS), as the pump reports it |
| `pressure_limit_psi` | `<f8` | `(N,)` | `UP` (HI PR), as the pump reports it |
| `running`, `fault_motor_stall`, `fault_over_pressure`, `fault_under_pressure`, `leak` | `<i8` | `(N,)` | 0/1 flags |
| `event_t_unix`, `event_kind`, `event_message` | `<f8`, `<U…`, `<U…` | `(k,)` | Run, stop, settings changes, safety stops, faults, link loss |
| `start_time_unix`, `max_flow_ml_min`, `max_pressure_psi`, `fault_thickness_m` | `<f8` | `()` | `fault_thickness_m` is the effective thickness (0.5 for 2D) |
| `pressure_cap_psi`, `max_target_psi` | `<f8` | `()` | The geometry's HI PR and highest allowed target: 2800/2800 in 1D, 3000/4500 in 2D |
| `run`, `poll_interval_ms` | `<i8` | `()` | |
| `experiment_serial`, `port`, `pump_identity`, `pressure_units_native`, `app_version`, `fault_type` | `<U…` | `()` | `fault_type` is `1D` or `2D` |

## Building

WinUI 3 cannot be built on macOS. [`.github/workflows/build-winui.yml`](.github/workflows/build-winui.yml)
builds on `windows-latest` on every push to `main` that touches `winui/`. Each run:

1. Runs `epump selftest`.
2. Records a simulated run and loads it with NumPy, using
   [`check_npz.py`](winui/build/check_npz.py).
3. Publishes these artifacts:
   - `EPump-win-x64-aot`: the recommended build
   - `EPump-win-x64`: the standard self-contained build
   - `epump-cli-win-x64`: the command line tool as a single exe
   - `sample-recording`

Pushing a `v*` tag also attaches zips to a GitHub Release. Unpack the whole folder and run
`EPump.exe`. If no window appears, look at `%LOCALAPPDATA%\EPump\startup.log`.

On Windows: `pwsh winui/build/build-win-x64.ps1`.

`winui/global.json` pins the .NET 8 SDK. The Windows App SDK `1.6.241114003` / Win2D
`1.3.2` pair is the same as in NI6451, for the same reasons; see that repository's
`winui/README.md`.

The platform-neutral parts build and test on a Mac with the .NET 8 SDK:

```bash
cd winui && dotnet run --project src/EPump.Tools/EPump.Tools.csproj -- selftest
```

## Project layout

| Project | TFM | Purpose |
| --- | --- | --- |
| `winui/src/EPump.Core` | `net8.0` | Protocol, serial transport, simulator, session and safety rules, `.npz` container, spool and recovery, naming, settings |
| `winui/src/EPump.App` | `net8.0-windows10.0.19041.0` | The WinUI 3 application |
| `winui/src/EPump.Tools` | `net8.0` | `epump` CLI: `ports`, `ping`, `dump`, `recover`, `simulate`, `selftest` |

## Protocol reference

- *SSI Pump Communication: RS232, USB & Ethernet*, Teledyne SSI document 903068 rev F (2020):
  the command set, the 100 ms minimum command spacing, retries, and the `OK…/` and `Er/`
  replies.
- *ReaXus CP Class operator's manual*, Teledyne LABS: the keypad, the setup menu, the rear
  terminal block, and the CP set point and PID.

## Not yet verified on the real pump

- How far the pump's CP controller overshoots its target, which decides how close to HI PR
  a target can safely be. The PID gains (`PG`, `IG`, `DG`) are not changed by this application.
- The format of `CC` pressure replies when the pump is set to bar or MPa. Readings are parsed
  as decimal numbers in those units and converted. Keep the pump on psi to be safe.
