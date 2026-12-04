# 3D models

The STEP models for the custom footprints are third-party files and are not included in this repository.
To get the full 3D view in KiCad, download them from the manufacturers or a component model site and save them here with these exact file names:

| File name | Part |
|---|---|
| `RV16AF-41.step` | Alpha RV16AF-41, 16 mm single-gang PCB potentiometer |
| `RV16A01F-41.step` | Alpha RV16A01F-41, 16 mm dual-gang PCB potentiometer |
| `DPDT Switch.STEP` | DPDT mini toggle switch, PCB mount |
| `3PDT Footswitch.step` | 3PDT latching footswitch, PCB mount |

The footprints reference them as `${KIPRJMOD}/../3d-models/<file name>`, so the boards open without errors even if the models are missing; only the 3D view of those parts will be empty.
