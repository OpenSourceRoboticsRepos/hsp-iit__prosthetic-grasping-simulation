# CLAUDE.md

## What this is
Unity 2020.3.11f1 (HDRP 10.5.0 + Unity Perception 0.11.2-preview.2) project that generates the synthetic
video dataset of the IROS 2022 paper "Grasp Pre-shape Selection by Synthetic Training: Eye-in-hand Shared
Control on the Hannes Prosthesis". A wrist camera moves in a straight line towards a YCB object part
(15 objects, 31 grasp-type/object-part pairs) while Perception randomizers vary scene, lights, materials
and object pose; a custom labeler writes the grasp pre-shape label per frame.

## Build / run
- Open the folder in Unity Editor 2020.3.11f1 (Windows tested), open `Assets/Scenes/Data_collection.unity`,
  set Lit Shader Mode = Both, disable Motion Blur, press Play. Output: Perception `Dataset*/captures_*.json`
  + `RGB*/rgb_*.png`.
- `python_scripts/Data_collection/convert_dataset.py`: copy into the Perception output folder and run
  `python3 convert_dataset.py` to reorganize frames into
  `CATEGORY/OBJECT/PRESHAPE/Wrist_d435/rgb*/*.png` (format of hsp-iit/prosthetic-grasping-experiments).
- 3D assets (473 files) are in Git LFS; `LightingData.asset` must be replaced from a Google Drive link.

## Architecture
- `Assets/Scripts/Data_collection/WristCameraMovement.cs`: Perception randomizer driving the camera
  trajectory and iterating over grasp pairs (`Num Iterations Per Grasp` x 31 must equal `Iteration Count`).
- `Assets/Scripts/Data_collection/Randomizers/*`: floor/table/wall material, ceiling lamp light/rotation,
  single object placement randomizers (+ `Tags/`).
- `Assets/Scripts/Data_collection/Labelers/GraspTypeLabeler.cs`: per-frame grasp type annotation.

## Docker
No Docker replication: running the pipeline requires the licensed Unity Editor (activation with a Unity
account / serial) to open the project or to build a Linux player; no prebuilt player is distributed.
The only standalone code, `convert_dataset.py`, needs raw Perception output, which is not published
(Zenodo hosts only the already-converted frames, 0.9-6.4 GB per category). See the replication log.
