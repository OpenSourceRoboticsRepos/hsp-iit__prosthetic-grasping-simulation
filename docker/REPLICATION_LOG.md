---
venue: IROS
year: 2022
repo: hsp-iit__prosthetic-grasping-simulation
url: https://github.com/hsp-iit/prosthetic-grasping-simulation
commit: d1dce65
paper: Grasp Pre-shape Selection by Synthetic Training: Eye-in-hand Shared Control on the Hannes Prosthesis
languages: C#, Python
ros: none
upstream_docker: none
replication_files: CLAUDE.md
base_image: -
gpu_required: yes
data: none
demo: -
run_command: -
result: not_replicable
result_detail: Unity 2020.3.11f1 HDRP/Perception project; running or building a Linux player needs a licensed (activated) Unity Editor; no prebuilt player; the only Python script converts raw Perception output that is not published
fixes: -
image_size: -
build_minutes: 0
work_minutes: 10
date: 2026-12-04
---

## Summary
The repository is a Unity 2020.3.11f1 project (HDRP 10.5.0, Unity Perception 0.11.2-preview.2) that
generates the paper's synthetic wrist-camera video dataset. Everything runnable lives inside the Unity
Editor (press Play on `Data_collection.unity`). Running it headless in Docker would require the Unity
Editor (e.g. a GameCI `unityci/editor:2020.3.11f1` image) **activated with a Unity license** (account
credentials or a `.ulf` license file), both to run batch-mode generation and to produce a standalone
Linux player. No license is available for this replication and no prebuilt player is distributed, so
the method cannot be run. Logged `not_replicable`.

## Repository
- `Assets/Scripts/Data_collection/` (C#): `WristCameraMovement.cs` (camera trajectory randomizer),
  material/light/object placement randomizers, `GraspTypeLabeler.cs`.
- `python_scripts/Data_collection/convert_dataset.py`: converts Perception output
  (`Dataset*/captures_*.json`, `RGB*/rgb_*.png`) into the experiments-repo folder layout.
- 473 asset files in Git LFS (local clone has only LFS pointers); README also requires replacing
  `LightingData.asset` from a Google Drive link. Tested by the authors on Windows only.

## Steps
1. Read README, `ProjectSettings/ProjectVersion.txt` (2020.3.11f1), `Packages/manifest.json`
   (HDRP 10.5.0, Perception 0.11.2-preview.2, scripting.python 4.0.0-exp.5).
2. Checked for a headless path: no Linux player build, no batch-mode entry point, no upstream Docker.
   Unity Editor in Docker (GameCI images) needs license activation -> licensed software, not available.
3. Checked whether the Python converter could be exercised on published data: Zenodo record 7327516
   contains only already-converted `SYNTHETIC_FRAMES_<category>.zip` (0.86-6.4 GB each) and
   `SYNTHETIC_FEATURES_ALL.zip` (0.66 GB); no raw Perception `captures_*.json` output. Running the
   converter on fabricated input would not test the paper's method. Stopped.
4. Wrote `CLAUDE.md` in the repo root; no Docker files added.

## Result
Not attempted beyond inspection: the pipeline requires the licensed Unity Editor.

## How to reproduce
On a machine with Unity Hub: install Unity 2020.3.11f1, `git lfs pull`, replace `LightingData.asset`,
open the project, open `Assets/Scenes/Data_collection.unity`, set Lit Shader Mode = Both, disable Motion
Blur, press Play; then run `convert_dataset.py` in the output folder.

## Limitations / notes
- With a Unity license (e.g. `UNITY_LICENSE` for `unityci/editor:ubuntu-2020.3.11f1-linux-il2cpp-*`),
  one could build a Linux player in Docker and run it with `--gpus all` (HDRP needs a GPU) plus a
  `-batchmode` friendly entry; untested here.
- The downstream training/evaluation is in a separate repo (hsp-iit/prosthetic-grasping-experiments)
  and is neural-network training (out of scope).
