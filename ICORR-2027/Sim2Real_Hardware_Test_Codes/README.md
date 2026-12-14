# OSL V2 — leg hardware controllers

> **Before your first run:** [copy the datasets](#2-shared-folders-and-dataset-paths) into this
> folder. The gait scripts ship with `SIM_2_REAL = 1`, so they also need the
> [network security variables](#network-security) (or set `SIM_2_REAL = 0` to run without a
> network). Read [Safety](#7-safety) before powering the motors.

This folder runs on the Raspberry Pi bolted to the physical leg. It drives the knee and
ankle CubeMars AK80-9 actuators over CAN and reads each joint's AS5048B magnetic encoder
over I2C, under a code-level PID current-loop controller.

It optionally also runs as one half of a MuJoCo sim-to-real pipeline — see
[section 4](#4-connecting-to-a-simulation-computer) — but everything else below applies
whether or not you ever use that.

---------------------------------------------------------------------------------------

## Contents

1. [What is where](#1-what-is-where)
2. [Shared folders and dataset paths](#2-shared-folders-and-dataset-paths)
3. [Setting up a fresh leg Raspberry Pi from scratch](#3-setting-up-a-fresh-leg-raspberry-pi-from-scratch)
4. [Connecting to a simulation computer](#4-connecting-to-a-simulation-computer)
5. [Running a test](#5-running-a-test)
6. [Results](#6-results)
7. [Safety](#7-safety)
8. [Troubleshooting](#8-troubleshooting)
9. [Credits](#9-credits)

---------------------------------------------------------------------------------------

## 1. What is where

```
ICORR-2027/
├── common/
│   └── sim_link.py                 sim-to-real network link (standard library only)
├── datasets/                       master copy of the gait datasets
└── Sim2Real_Hardware_Test_Codes/   this folder
    ├── datasets/                   your copy of ../datasets (made during setup)
    ├── knee_ankle_trajectory_PID_control_me_<gait>.py   five combined knee+ankle gait
    │                                                    controllers (normal_walk, ramp_ascent,
    │                                                    ramp_descent, stairs_down, stairs_up)
    ├── as5048b_read.py             quick encoder read-out (I2C)
    └── requirements.txt            Python packages for this Pi
```

The single-joint, step, Bode and load-cell tests, and the I2C address and encoder-offset
notes (`joint_specifications.txt`), are in
[`../Standalone_Hardware_Test_Codes/test_codes/`](../Standalone_Hardware_Test_Codes/test_codes).

Each script writes its own `results/<script-specific-folder>/run_<N>/` next to itself,
created the first time that script is run, with a fresh `run_<N>` every time.

---------------------------------------------------------------------------------------

## 2. Shared folders and dataset paths

**Setup step: copy the datasets into this folder.** Every gait script reads its data from
`datasets/<trial>/...` **next to itself**. From the `ICORR-2027` folder, run once:

```bash
cp -r datasets Sim2Real_Hardware_Test_Codes/                      # Linux / Raspberry Pi
```

```powershell
Copy-Item -Recurse -Force datasets Sim2Real_Hardware_Test_Codes\   # Windows PowerShell
```

You should now have `Sim2Real_Hardware_Test_Codes/datasets/normal_walk_1-2/…`. Which trial
each script uses is listed in [`../datasets/README.md`](../datasets/README.md). Git ignores this copy; repeat the command if the master datasets change. If you are short of
space you can delete trials you don't need from the copy.

Paths are resolved from the script's own location (`os.path.abspath(__file__)`), not the
current working directory. The network link is imported from `../common/`, so keep
`common/` next to this folder. The simulation imports the same file, which keeps both ends
of the link identical.

---------------------------------------------------------------------------------------

## 3. Setting up a fresh leg Raspberry Pi from scratch

### Step 1 — Copy the folders and install the Python packages

Copy `common/`, `datasets/` and `Sim2Real_Hardware_Test_Codes/` into one folder on the Pi,
for example `~/ICORR-2027/`, and [copy the datasets](#2-shared-folders-and-dataset-paths) into
this folder. Then:

```bash
cd ~/ICORR-2027/Sim2Real_Hardware_Test_Codes
python3 -m venv .venv
.venv/bin/python -m pip install --upgrade pip
.venv/bin/python -m pip install -r requirements.txt
```

The Python version must be 3.11–3.13 (`python3 --version`); check with
`uname -m` that the OS is 64-bit (`aarch64`, not `armv7l`) — `epicallypowerful` only
ships a 64-bit ARM wheel. `pip` resolves everything from [PyPI](https://pypi.org) and
[piwheels.org](https://www.piwheels.org) (the Raspberry Pi wheel mirror); nothing is
compiled from source.

Leave `.venv` **out** of the folder if you later copy it elsewhere — recreate the virtual
environment on each new machine instead of copying it, since it contains compiled,
machine-specific binaries.

### Step 2 — Verify everything before connecting to the actual actuators

```bash
.venv/bin/python -c "import can, smbus2, epicallypowerful, opensourceleg, numpy, scipy, pandas, matplotlib; print('OK')"
ip -details link show can0             # state UP, bitrate 1000000
i2cdetect -y 1                         # with both encoders wired: 0x40 and 0x41 should show
```

`i2cdetect` shows `--` everywhere if no AS5048B is wired/powered yet; `0x40` and `0x41`
appearing confirms the knee and ankle encoders are both detected (see
[`joint_specifications.txt`](../Standalone_Hardware_Test_Codes/test_codes/joint_specifications.txt)
for the address-to-joint mapping, offsets and sign conventions). The CAN, I2C and
permission setup is described in the
[standalone README, section 5](../Standalone_Hardware_Test_Codes/test_codes/README.md#5-one-time-raspberry-pi-system-setup).

---------------------------------------------------------------------------------------

## 4. Connecting to a simulation computer

The five `knee_ankle_trajectory_PID_control_me_<gait>.py` scripts can run together with
the MuJoCo simulation on another computer or
the same one: the leg waits, with its motors untouched, until the simulation ARMs it,
then runs the trajectory in step with the simulation and streams its data back. All five
scripts here ship ready for this (`SIM_2_REAL = 1`), matching the five scripts in
`Simulation_Codes` on port and gait name. Set the [network security](#network-security)
variables, and point the two computers at each other as in
[Network setup](#network-setup) below.

### The switch

At the top of each script, next to the other USER SETTINGS:

```python
SIM_2_REAL = 1      # 0 = standalone, exactly as before;  1 = run together with the simulation
SIM_LINK_GAIT = "normal_walk"             # must equal GAIT_NAME in the simulation script
SIM_LINK_PORT = 8795
SIM_LINK_HEARTBEAT_TIMEOUT_S = 1.0        # 2.0 when the simulation is on another network
```

* **`SIM_2_REAL = 0`:** nothing changes. `sim_link.py` is not even imported. Homing,
  settle, PID, guards, CSVs and plots work exactly as before this pipeline existed — see
  [section 5](#5-running-a-test).
* **`SIM_2_REAL = 1`:** the run goes like this.
  1. The script loads and checks its trajectory as usual, then **opens nothing** (no CAN,
     no I2C, motors limp). It prints the address it listens on and waits for the
     simulation to connect.
  2. The simulation connects and receives this script's resolved reference, gains and
     limits. If the simulation disconnects now, the leg just waits for it again.
  3. **ARM** in the simulation: wake motors → home → settle (the same code as standalone),
     then report READY.
  4. Hold the start pose (zero velocity, all guards active) until **START** in the
     simulation. Both computers start at the same pre-scheduled instant.
  5. Run the trajectory exactly as in standalone mode, streaming every control tick to
     the simulation. Streaming never blocks the 200 Hz loop.
  6. Shut down and save the CSVs and plots as usual, and report DONE to the simulation.

**What stops the leg, once ARMed:** STOP or Ctrl+C in the simulation; the network
connection dropping; nothing heard from the simulation for `SIM_LINK_HEARTBEAT_TIMEOUT_S`;
Ctrl+C on this Pi; or any existing guard (hard limit, tracking error, I2C, encoder
glitches, homing timeout) — exactly as in standalone mode. The simulation never sends
targets or currents; it only ever says ARM, START (when) and STOP.

**Files this needs on the leg Pi**, besides the gait script itself: `../common/sim_link.py`
(standard library only; the simulation imports the same file) and `datasets/` (see
[section 2](#2-shared-folders-and-dataset-paths)). No extra Python packages beyond
[section 3](#3-setting-up-a-fresh-leg-raspberry-pi-from-scratch)'s are needed for this.

### Network security

Anyone who can connect with the right token can ARM the leg and move the motors. These
settings are read **only from environment variables**; set them in the terminal that runs
the gait script:

```bash
export OSL_SIM2REAL_TOKEN="<long random secret, the same on the simulation computer>"
export OSL_SIM2REAL_BIND_HOST="<this Pi's IP on the lab network>"
export OSL_SIM2REAL_ALLOWED_IP="<simulation computer's IP>"    # optional, recommended
```

| Variable | Required | Meaning |
|---|---|---|
| `OSL_SIM2REAL_TOKEN` | yes | Shared secret. There is no default, and the old placeholder is refused. Generate one with `python3 -c "import secrets; print(secrets.token_urlsafe(32))"` |
| `OSL_SIM2REAL_BIND_HOST` | yes | The single address to listen on: the Pi's lab-network IP, or its Tailscale IP. `0.0.0.0` is refused |
| `OSL_SIM2REAL_ALLOWED_IP` | no | If set, connections from any other IP are dropped |

The script stops before opening any hardware if a required variable is missing or not
allowed.

* Never commit the token, paste it into an issue or chat, or write it into a script. Use a
  new one if it may have been seen. The old value `osl-sim2real-change-me` was public and is
  refused.
* Use the numeric IP for `OSL_SIM2REAL_BIND_HOST`, not this Pi's own hostname.
* Do not run the scripts with `sudo`: it drops these variables.

To avoid retyping them, keep the three `export` lines in a private file **outside** the
repository and load it in each new terminal:

```bash
nano ~/.osl_sim2real.env          # paste the export lines, then save
chmod 600 ~/.osl_sim2real.env     # readable by you only
source ~/.osl_sim2real.env        # run this in each new terminal
```

### First sim-to-real run, step by step

1. [Copy the datasets](#2-shared-folders-and-dataset-paths) and finish
   [section 3](#3-setting-up-a-fresh-leg-raspberry-pi-from-scratch).
2. Mount the leg so both joints can move through their full range without hitting anything.
   Keep a person next to it with the power switch or emergency stop. For the first run, leave
   the motors disconnected or secured. Read [Safety](#7-safety).
3. Load the three variables, then start the gait script. Confirm it prints
   `Listening on <this Pi's IP>:8795 for the simulation` and that it is waiting with the
   motors **not** powered.
4. On the simulation computer, set the same token and `HARDWARE_HOST`, and start the
   simulation script for the same gait (see
   [the simulation README](../Simulation_Codes/README.md#first-sim-to-real-run-step-by-step)).
5. ARM only when everyone is clear of the leg: the motors power up and home immediately.
6. To stop: Ctrl+C in either terminal, or cut motor power. The network link is not an
   emergency stop.


**The SIM-LINK code blocks.** Every change this pipeline made to a gait script is marked
`SIM-LINK n/5` in that script, so it is easy to find or remove:

| Block | Where | What |
|---|---|---|
| settings | USER SETTINGS | `SIM_2_REAL` and `SIM_LINK_*` |
| 1/5 | after the pre-flight limit check | start the link server, send the reference, wait for ARM |
| 2/5 | homing and settle loops | stop if the simulation says so or the link is lost |
| 3/5 | `sim_link_hold_until_go()`, before the HANDOFF | READY, then hold until the START instant |
| 4/5 | PID loop | publish each tick; add link problems to the abort reasons |
| 5/5 | shutdown, after the motors are limp | report the outcome to the simulation and flush the stream |

**Before the first real run:** do a dry run with the leg's motors disconnected or
secured, and the leg operator ready at the power switch, so the whole
ARM → home → READY → START → run sequence has been watched once end to end before any
motion matters.

**If you change any reference setting** here (`STRIDE_*`, `TIME_SCALE`, start angle,
limits), copy the same change into the matching
`sim_knee_ankle_trajectory_<gait>.py` script in `Simulation_Codes`. The leg's own
reference and gains are what the simulation actually tracks in sim-to-real mode
(`USE_HARDWARE_SETTINGS` there), and the simulation prints a warning at connect time if
the two scripts' settings no longer agree.

### Network setup

The only thing left before the two sides can actually reach each other is pointing the
simulation computer's `HARDWARE_HOST` at this Pi's address. **The full procedure for both
cases, including exactly what to set on the simulation side, is in
[`../Simulation_Codes/README.md`](../Simulation_Codes/README.md), section 9 ("Connecting the
leg and the simulation").** This is what it means for this Pi:

### Case A — simulation computer on the same network (lab Wi-Fi or Ethernet)

Nothing extra to install here. Just find this Pi's address so it can be typed into the
simulation script's `HARDWARE_HOST`:

```bash
hostname -I          # this Pi's current LAN IP, e.g. 192.168.1.50 -- can change after
                      # a reboot/DHCP renewal unless the router gives this Pi a fixed IP
hostname -f           # this Pi's hostname; <that>.local also reaches it from most
                      # computers (Windows/macOS out of the box; Linux needs avahi-daemon)
```

Put this IP in `OSL_SIM2REAL_BIND_HOST` as well.
If this Pi runs a firewall (`ufw`, not installed by default on Raspberry Pi OS), open
the port: `sudo ufw allow 8795/tcp`.

### Case B — simulation computer on a different network / over the internet

Install **[Tailscale](https://tailscale.com)** on this Pi (and have the simulation
computer's owner install it on theirs — see the simulation README for that side):

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up                        # prints a login link: open it, approve the device
sudo systemctl enable --now tailscaled   # start automatically after reboots
tailscale ip -4                          # this Pi's Tailscale address, e.g. 100.101.102.103
```

That address (or, with MagicDNS on, this Pi's Tailscale machine name) is what goes into
the simulation script's `HARDWARE_HOST`. Both computers must be signed into the **same**
Tailscale account (or this Pi shared with the other account from the Tailscale admin
console). Set `OSL_SIM2REAL_BIND_HOST` to the Tailscale address, and raise
`SIM_LINK_HEARTBEAT_TIMEOUT_S` to `2.0` in the gait script for internet latency. Never port-forward 8795 on a router instead of using Tailscale — the shared
token is not encryption.

Whichever case applies, once `HARDWARE_HOST` is set correctly on the simulation side,
start this script and the matching simulation script (either order) — "The switch"
above describes exactly what happens next.

---------------------------------------------------------------------------------------

## 5. Running a test

```bash
cd ~/ICORR-2027/Sim2Real_Hardware_Test_Codes
.venv/bin/python knee_ankle_trajectory_PID_control_me_normal_walk.py
```

(or any other script in this folder). Each script prints its own startup checks (CAN
IDs, PID gains, hardware limits, I2C addresses), homes the joint(s), then runs its test
and saves CSVs/plots into its own `results/.../run_<N>/` folder. Press **Ctrl+C** at any
time — the motors are always released and whatever was logged is still saved.

The five `knee_ankle_trajectory_PID_control_me_<gait>.py` scripts ship with
`SIM_2_REAL = 1`, so by default they need the [network security variables](#network-security)
and wait for the simulation to connect and ARM them —
see [section 4](#4-connecting-to-a-simulation-computer). Set `SIM_2_REAL = 0` at the top
of a script to run it completely on its own, with no network involved at all; it then
behaves exactly as it did before this pipeline existed, and `sim_link.py` is never
imported.

---------------------------------------------------------------------------------------

## 6. Results

Every script's results live in a `results/` folder it creates next to itself, with a new,
auto-incremented `run_<N>` subfolder each time it is run — nothing is ever overwritten.
Nothing is written outside this folder.

---------------------------------------------------------------------------------------

## 7. Safety

* Every script homes the joint(s) before engaging its PID/position controller, and holds
  position briefly before handing off, so control begins from a known, settled state.
* Hard position limits, a tracking-error abort, an I2C-failure abort and a glitch-jump
  rejection on the magnetic-encoder reading are all checked **every tick**, before any
  command is computed from a fresh reading. A violation on either joint stops **both**
  motors immediately.
* Ctrl+C always runs the same cleanup as a normal finish: both motors are commanded to
  zero and then released, the CAN bus and I2C bus are closed, and whatever was logged up
  to that point is still saved.
* **Before the first run on real hardware**, verify by hand: the physical wiring matches
  the CAN IDs and I2C addresses in the script
  ([`joint_specifications.txt`](../Standalone_Hardware_Test_Codes/test_codes/joint_specifications.txt)), the joint can
  move freely through its full configured range without colliding with anything, and
  `MAGNETIC_ENCODER_SIGN`/`ENCODER_TO_MOTOR_SIGN` have been confirmed as described in each
  script's own module docstring — a wrong motor sign is the one failure mode that is **not**
  caught by the guards above.

---------------------------------------------------------------------------------------

## 8. Troubleshooting

| Problem | Fix |
|---|---|
| `FileNotFoundError` on a dataset CSV | `datasets/<trial>/` is missing from this folder; [copy the datasets](#2-shared-folders-and-dataset-paths) |
| `ModuleNotFoundError: sim_link` | The `common/` folder is not next to this folder (see [section 2](#2-shared-folders-and-dataset-paths)) |
| `set the environment variable OSL_SIM2REAL_…` | Set the [network security](#network-security) variables in this terminal |
| `PermissionError` opening `/dev/i2c-1` | Add your user to the `i2c` group (`sudo usermod -aG i2c $USER`), then log out and in |
| `can.exceptions.CanInitializationError` / no `can0` | CAN is not set up: see the [standalone README, section 5](../Standalone_Hardware_Test_Codes/test_codes/README.md#5-one-time-raspberry-pi-system-setup). Check `dmesg \| grep -i mcp251x` and `ip link show can0` |
| Script hangs at startup doing `sudo ip link set can0 ...` | `sudo` is asking for a password; the user needs passwordless `sudo` for `ip` |
| `i2cdetect -y 1` shows nothing at `0x40`/`0x41` | Encoder not wired/powered, wrong I2C bus number, or a loose connection — check before trusting any reading |
| `ModuleNotFoundError` for `can`, `smbus2`, `epicallypowerful` or `opensourceleg` | Not using this folder's `.venv` Python; call `.venv/bin/python`, not the system `python3` |
| `pip` cannot find a wheel for `epicallypowerful` | OS is 32-bit (`uname -m` prints `armv7l`); reflash with the 64-bit Raspberry Pi OS image |
| Motor spins the wrong way the instant it's commanded | **Stop immediately (Ctrl+C or power switch).** `ENCODER_TO_MOTOR_SIGN` is wrong for that joint — re-verify it by hand with the motor passive, per that script's docstring, before trying again |

---------------------------------------------------------------------------------------

## 9. Credits

**Gait data.** The CSV files in `ICORR-2027/datasets/` are trials from this dataset (EPIC Lab,
Georgia Institute of Technology), licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/):

> Scherpereel, K. L., Molinaro, D. D., Inan, O. T., Shepherd, M. & Young, A. J. (2023). A human
> lower-limb biomechanics and wearable sensors dataset during cyclic and non-cyclic activities.
> *Scientific Data*, **10**, 924. <https://doi.org/10.1038/s41597-023-02840-6>

Dataset download: <https://doi.org/10.35090/gatech/70296>

**Hardware.** These scripts drive the knee and ankle of the
[Open-Source Leg (OSL)](https://opensourceleg.org/), whose hardware the project releases under
CERN-OHL-P v2.0:

> Azocar, A. F., Mooney, L. M., Duval, J.-F., Simon, A. M., Hargrove, L. J. & Rouse, E. J.
> (2020). Design and clinical implementation of an open-source bionic leg. *Nature Biomedical
> Engineering*, **4**, 941–953. <https://doi.org/10.1038/s41551-020-00619-3>
