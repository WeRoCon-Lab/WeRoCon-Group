# OSL V2 CAD meshes: source, licence and credit

**Source.** The meshes in `meshes/` come from the hardware design of the
[Open-Source Leg (OSL)](https://opensourceleg.org/) project, University of Michigan
Neurobionics Lab. Design files: [OSL hardware downloads](https://opensourceleg.org/hardware/downloads/)
and the [Onshape document](https://cad.onshape.com/documents/3520551dd01cf402179e8687/w/87da2fb0a553b44a27833624/e/d9c95c04904f8d6a753006a4) linked from the OSL
[hardware page](https://opensourceleg.org/hardware/).

**Licence.** The OSL project states that its hardware is released under the
**CERN Open Hardware Licence Version 2 – Permissive (CERN-OHL-P v2.0)**; see
<https://opensourceleg.org/about/> (checked 29 November 2026). A copy is in [`LICENSE`](LICENSE).
These files are not covered by this repository's MIT licence.

**Modification notice (November 2026).** For the ICORR 2027 code, the CAD parts were exported
as STL meshes and assembled into the MuJoCo model
[`../models/osl_v2_bench_aluminium_2810.xml`](../models/osl_v2_bench_aluminium_2810.xml).

**Commercial parts.** Some meshes represent bought-in products, for example the Raspberry Pi
board, McMaster-Carr fasteners and bearings, the Össur foot, the SRI load cell and a Misumi
shaft. Those product designs and names belong to their manufacturers.

**Please cite** the OSL paper when you use this model:

> Azocar, A. F., Mooney, L. M., Duval, J.-F., Simon, A. M., Hargrove, L. J. & Rouse, E. J.
> (2020). Design and clinical implementation of an open-source bionic leg. *Nature Biomedical
> Engineering*, **4**, 941–953. <https://doi.org/10.1038/s41551-020-00619-3>
