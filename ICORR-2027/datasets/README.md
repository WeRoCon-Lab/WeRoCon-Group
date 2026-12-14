# Gait datasets

Master copy of the gait trials used by every gait script in `ICORR-2027/`. Source and
licence: see the "Gait data" note in the [main README](../Readme.md) (Scherpereel et al., EPIC Lab, CC BY 4.0).

## How to use this folder

The scripts do **not** read this folder directly. Each one looks for a `datasets/` folder
**next to itself**, so copy this folder into every working folder you use. Run once from
the `ICORR-2027` folder:

```bash
cp -r datasets Simulation_Codes/
cp -r datasets Sim2Real_Hardware_Test_Codes/
cp -r datasets Standalone_Hardware_Test_Codes/test_codes/
```

```powershell
Copy-Item -Recurse -Force datasets Simulation_Codes\
Copy-Item -Recurse -Force datasets Sim2Real_Hardware_Test_Codes\
Copy-Item -Recurse -Force datasets Standalone_Hardware_Test_Codes\test_codes\
```

Only copy into the folders you will run (for example the leg Pi needs the last two, the
simulation computer needs the first). Git ignores the copies; repeat the command if this
master folder changes. Do not rename or move files inside `datasets/`: the scripts use
the exact folder and file names below.

After copying, for example `Simulation_Codes/datasets/normal_walk_1-2/AB01_normal_walk_1_1-2_angle.csv`
must exist. A `FileNotFoundError` on a CSV means the copy is missing or in the wrong place.

## Contents

Each trial folder has an `_angle.csv` (joint angles) and a `_grf.csv` (ground reaction force).

| Folder | Used by |
|---|---|
| `normal_walk_1-2/` | normal-walk scripts (default); standalone trajectory and current tests |
| `normal_walk_0-6/` | normal-walk scripts, alternate speed (uncomment the lines at the top of the script) |
| `ramp_acsent_10_degrees/` | ramp-ascent scripts |
| `ramp_descent_10degrees/` | ramp-descent scripts |
| `stairs_up_normal/` | stairs-up scripts |
| `stairs_down_normal/` | stairs-down scripts |

(The folder name `ramp_acsent_10_degrees` is spelled that way on purpose; the scripts expect it.)
