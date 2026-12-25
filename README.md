# Robot Vision: Synthetic Data Generation for Object Detection

A Blender pipeline that turns one photogrammetry scan of an object into a labeled synthetic dataset for object detection, plus the config to train an Ultralytics YOLO model on it. The scan is rendered under randomized cameras, positions and lighting, composited onto background photos, and saved with YOLO bounding-box labels computed from the mesh, so no manual annotation is needed. The worked example is a scanned yerba mate can.

I built this in summer 2025 during my research assistantship with Dr. Kevin Wedeward at Fort Lewis College. The thermal hotspot detector from the solar-panel inspection project is not in this repository.

![Training batch of synthetic yerba mate can images](yolo_model/train/train_batch0.jpg)

*A training batch from the example YOLO11s run: rendered cans over random backgrounds with the generated boxes, after Ultralytics mosaic augmentation.*

**Limits.** All data is synthetic, and nothing here is tested on real photos. There is no held-out evaluation, so I give no accuracy figure: `dataset.yaml` validates on the training images, and the example run's data file is not included. The generator's random rotation has no effect, so the can is upright in every image. The scan includes the round board the can stood on, so the boxes cover the can and the board. Trained weights are not included in this repository (a copy of the example run's weights is in [CV-YOLO-Inspection](https://github.com/Janga786/CV-YOLO-Inspection), `models/trained_model.zip`).

## Pipeline

```
3D scan of object
      │
      ▼
apply_texture.py ──── bakes the scan texture onto the mesh and exports a
      │               packed .glb (models/yerba_mate_final.glb)
      ▼
background_generator.py ── downloads real-world photos into backgrounds/
      │
      ▼
generate_blender.py ── headless Blender (Cycles) renders the object with
      │                randomized camera distance, focal length, elevation,
      │                object scale/position, and lighting; composites
      │                each render onto a random background; computes the
      │                2D bounding box by projecting mesh vertices through
      │                the camera; writes PNG + YOLO label pairs
      ▼
output_blender/{images,labels}
      │
      ▼
Ultralytics YOLO training (dataset.yaml, single class)
```

Key details of the generator (`generate_blender.py`):

- Renders with Cycles (GPU, 128 samples) at 640 x 640 with a transparent film, then uses Blender's compositor (Alpha Over) to place the render on a randomly chosen background image.
- Domain randomization per frame: camera radius 0.6–1.2 m, elevation 10–50 degrees, focal length 40–80 mm, object scale 1.2–1.8x, random XY placement, and a randomized sun plus point fill light (800–1500 W).
- The random rotation in `randomise_object` does nothing. The script sets Euler angles, but the imported .glb model uses quaternion rotation, so Blender ignores them.
- Labels are computed analytically: every mesh vertex is projected into camera space and the axis-aligned extent of the visible vertices becomes the normalized YOLO box (`class cx cy w h`). Frames where the object falls outside the view are discarded and re-randomized.
- All ranges and paths are constants in the CONFIG section at the top of the script.

## Repository layout

```
.
├── apply_texture.py          # Asset prep: bake texture onto scan, export packed .glb
├── background_generator.py   # Download background photos for compositing
├── generate_blender.py       # Main synthetic dataset generator (run inside Blender)
├── dataset.yaml              # Ultralytics YOLO dataset config (single class: can)
├── requirements.txt          # Python dependencies
├── assets/
│   └── sample_can_model/     # Raw photogrammetry textures for the sample can
├── backgrounds/              # Sample background images used for compositing
├── models/                   # Processed 3D assets (.glb / .obj) used by the generator
└── yolo_model/
    └── train/                # Example training artifacts: args.yaml and batch
                              # visualizations from a YOLO11s training run
```

## Requirements

- [Blender](https://www.blender.org/) 4.2, the version the generator was tested on. It stops with an error on Blender 5.0. The generator scripts run inside Blender's bundled Python, so `bpy` does not need to be installed separately.
- Python 3.8+ for the helper script and training:

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

A GPU is recommended: the generator sets Cycles to GPU rendering, and YOLO training is significantly faster with CUDA.

## Usage

### 1. Prepare the 3D asset (optional — a ready model is included)

`models/yerba_mate_final.glb` is already packed and ready. To rebuild it from a raw scan, open the scan in Blender and run the texture-baking script headlessly:

```bash
blender your_scan.blend --background --python apply_texture.py
```

Edit `TEXTURE_FILE_PATH` and `OUTPUT_GLB_PATH` at the top of `apply_texture.py` to point at your own scan texture and output location.

### 2. Collect background images (optional — samples are included)

`backgrounds/` ships with ten sample photos. The two example links in `background_generator.py` no longer work. To fetch your own set, replace them with other image URLs and run:

```bash
python background_generator.py
```

### 3. Generate the synthetic dataset

From the repository root:

```bash
blender --background --python generate_blender.py
```

This renders `NUM_IMAGES` (default 1000) labeled images into `output_blender/`:

```
output_blender/
├── images/
│   ├── synth_00000.png
│   ├── synth_00001.png
│   └── ...
└── labels/
    ├── synth_00000.txt   # e.g. "0 0.512345 0.498765 0.213456 0.401234"
    └── ...
```

Each label file contains one line per object in standard YOLO format: class id followed by the normalized center x, center y, width, and height of the bounding box.

### 4. Train the detector

```bash
yolo detect train data=dataset.yaml model=yolo11s.pt epochs=20 imgsz=640 batch=16
```

`yolo_model/train/` contains artifacts from such a run (the full `args.yaml` plus label-distribution and training-batch plots). That run named its single class `yerba_mate`; the `dataset.yaml` in this repository names it `can`.

Note that `dataset.yaml` validates on the training images for demonstration purposes; hold out a separate split (or real photos of the object) for meaningful evaluation.

## Extending to new objects

1. Scan the new object (e.g. with a phone photogrammetry app) and export the mesh and texture.
2. Bake and pack it with `apply_texture.py`.
3. Add the resulting `.glb` to the `MODELS` list in `generate_blender.py`. Multiple models can be listed; one is chosen at random per frame.
4. Update `nc`/`names` in `dataset.yaml` (and `CLASS_ID` in the generator) if training on more than one class.

## License

MIT. See [LICENSE](LICENSE).
