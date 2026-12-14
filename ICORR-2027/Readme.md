# ICORR 2027 — OSL V2 simulation and hardware tests

Code for knee and ankle gait tracking on the Open-Source Leg (OSL) V2 bench leg, driven by
CubeMars AK80-9 actuators: a MuJoCo simulation, a link that runs the simulation and the real
leg together, and standalone hardware tests.

| Folder | What it contains | Runs on |
|---|---|---|
| [`Simulation_Codes/`](Simulation_Codes/README.md) | MuJoCo simulation, sim-to-real runner and video tools | Windows, Linux or Raspberry Pi |
| [`Sim2Real_Hardware_Test_Codes/`](Sim2Real_Hardware_Test_Codes/README.md) | Five gait controllers that can run together with the simulation | Leg Raspberry Pi |
| [`Standalone_Hardware_Test_Codes/test_codes/`](Standalone_Hardware_Test_Codes/test_codes/README.md) | Gait, step, Bode, current and load-cell tests | Leg Raspberry Pi |
| [`common/`](common) | `sim_link.py`, the network link used by both sides | Both |
| [`datasets/`](datasets) | Master copy of the gait trials; copied into each working folder during setup | — |

## Get the repository (Git LFS)

The CAD meshes used by the simulation (`Simulation_Codes/osl_v2_0_assembly/meshes/*.stl`) are
stored with [Git LFS](https://git-lfs.com). Run `git lfs install` once, **then** `git clone`.
If you cloned earlier, run `git lfs pull`. Without LFS, or with GitHub's "Download ZIP", the
meshes are tiny pointer files and the simulation will not load. Details in the
[Simulation README](Simulation_Codes/README.md#get-the-cad-meshes-git-lfs).

## Set up your workspace

The scripts read gait data from a `datasets/` folder inside their own folder. From this
folder, copy it into each folder you are going to use (Linux / Raspberry Pi):

```bash
cp -r datasets Simulation_Codes/
cp -r datasets Sim2Real_Hardware_Test_Codes/
cp -r datasets Standalone_Hardware_Test_Codes/test_codes/
```

On Windows PowerShell use `Copy-Item -Recurse -Force datasets <folder>\`. Copy only into the
folders you will run. Git ignores these copies; repeat the copy if `datasets/` changes. Check
that e.g. `Simulation_Codes/datasets/normal_walk_1-2/` exists afterwards; a `FileNotFoundError`
on a CSV means the copy is missing. Which trial each script uses is listed in
[`datasets/README.md`](datasets/README.md). Keep `common/` next to the `Simulation_Codes/` and `Sim2Real_Hardware_Test_Codes/`
folders: both import the network link from it. The standalone tests do not use `common/`.

> **These scripts command real actuators.** Read the safety section of the relevant README
> before running anything on hardware. Sim-to-real mode also needs the
> [network security settings](Simulation_Codes/README.md#network-security).

## Credits

**Gait data.** The CSV files in `ICORR-2027/datasets/` are trials from this dataset (EPIC Lab,
Georgia Institute of Technology), licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/):

> Scherpereel, K. L., Molinaro, D. D., Inan, O. T., Shepherd, M. & Young, A. J. (2023). A human
> lower-limb biomechanics and wearable sensors dataset during cyclic and non-cyclic activities.
> *Scientific Data*, **10**, 924. <https://doi.org/10.1038/s41597-023-02840-6>

Dataset download: <https://doi.org/10.35090/gatech/70296>

**Leg hardware and CAD model.** The robot is the
[Open-Source Leg (OSL)](https://opensourceleg.org/); the simulation model is built from its
CAD, which the project releases under CERN-OHL-P v2.0 (see the
[mesh notice and licence](Simulation_Codes/osl_v2_0_assembly/NOTICE.md)).

> Azocar, A. F., Mooney, L. M., Duval, J.-F., Simon, A. M., Hargrove, L. J. & Rouse, E. J.
> (2020). Design and clinical implementation of an open-source bionic leg. *Nature Biomedical
> Engineering*, **4**, 941–953. <https://doi.org/10.1038/s41551-020-00619-3>
