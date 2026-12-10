# ComfyUI for Open OnDemand

An [Open OnDemand](https://openondemand.org/) batch-connect app that launches
[ComfyUI](https://github.com/comfyanonymous/ComfyUI) on a GPU node of the Tufts
HPC cluster (`pax`). ComfyUI runs inside a Singularity container, and a
persistent writable overlay keeps the custom nodes you install between sessions.

## Features

- **GPU partition and resource discovery**: partitions, GPU types, and
  core/memory/time limits are discovered from Slurm through the shared
  `resource_discovery.erb` partial. `form.js` updates the limits and GPU options
  when you change partition, and warns when a GPU type is unavailable.
- **Priority start**: an optional checkbox submits with `--qos=interactive` and
  caps the form's resource fields to that QOS's limits.
- **Shared, read-only models**: a central model directory is mounted read-only
  at `/app/models`.
- **Per-user persistent state**: workflows, inputs, outputs, downloaded models,
  and custom nodes persist under a data directory you choose.
- **ComfyUI Manager enabled** with a restricted policy: git-URL and pip installs
  are disabled, and `security_level = normal` and
  `network_mode = personal_cloud` are enforced on every launch.
- **Overlay lock**: a lock file tied to the Slurm job ID stops two jobs from
  mounting the same overlay read-write. A lock left by a job that has ended is
  cleared automatically.

## Form options

| Field | Description |
|---|---|
| Partition / GPU type / cores / memory / hours | Slurm resources, filtered to GPU partitions. Choose a GPU type, or `any` for any GPU. |
| Version | ComfyUI container version. Selects `/cluster/tufts/ngc/images/comfyui_<version>.sif`. |
| Model directory | Shared models, mounted read-only. Default: `/cluster/tufts/hpc/tools/comfyui/models`. |
| DATA_DIR | Base directory for session data. Defaults to `$HOME` if left blank. |
| Extra command line arguments | Passed to `main.py`. Default: `--use-sage-attention --disable-xformers --supports-fp8-compute --disable-smart-memory`. |
| Request priority start | Submits with `--qos=interactive` (short, small sessions only). |
| Email on start | Sends an email when the session starts. |

## Data layout

Everything is stored under `DATA_DIR/comfyui/<version>/`, so each version has
its own environment:

```
DATA_DIR/comfyui/<version>/
├── input/                  # shared by everyone using this DATA_DIR
├── output/                 # shared
├── models/                 # shared; default target for Manager downloads
└── users/<user>/           # private to each user
    ├── user/               # workflows, settings, extra_model_paths.yaml, Manager config
    └── overlay/
        └── comfyui_<version>.img   # 20 GB sparse ext3 overlay (custom nodes)
```

If a group points to the same `DATA_DIR`, its members share inputs, outputs, and
downloaded models. Each user still has a private overlay and private settings.

> Switching versions gives you a new, empty environment. Custom nodes and
> workflows are not copied from one version to another.

## Repository layout

| File | Purpose |
|---|---|
| `manifest.yml` | App name, category, and description shown in the dashboard |
| `form.yml.erb` | Launch form; loads the site-wide resource-discovery partial |
| `form.js` | Updates the form when you change partition or GPU type |
| `submit.yml.erb` | Slurm submission: time, CPUs, memory, GRES/constraint, QOS |
| `template/before.sh.erb` | Finds a free port |
| `template/script.sh.erb` | Sets up directories, Manager config, and the overlay, then starts ComfyUI in Singularity |
| `template/after.sh.erb` | Waits for ComfyUI to start |
| `view.html.erb` | "Connect to ComfyUI" button |

## Site dependencies

The app assumes these exist on the OnDemand host or the cluster:

- `/etc/ood/config/apps/dashboard/batch_connect/partials/resource_discovery.erb`
- `/etc/ood/config/apps/dashboard/batch_connect/partials/partition_qos.rb`
- `/etc/ood/config/apps/dashboard/batch_connect/partials/ai_disclaimer.md` (optional)
- Container images at `/cluster/tufts/ngc/images/comfyui_<version>.sif`
- A `singularity` environment module on the compute nodes

## Adding a new ComfyUI version

1. Build or pull the image to `/cluster/tufts/ngc/images/comfyui_<version>.sif`.
   The launch script expects ComfyUI at `/app` and a venv at `/opt/comfyui-venv`
   with CUDA-enabled PyTorch.
2. Add the version to the `version` options in `form.yml.erb`.

## Troubleshooting

- **"this ComfyUI environment is already in use"**: another active job holds the
  overlay. Cancel or wait for that job, or launch with a different `DATA_DIR`.
- **"ComfyUI SIF not found"** or **"Model directory not found"**: check the
  selected version and model path.
- Check the session's `output.log` for the Manager config path, Python and
  PyTorch diagnostics, and the GPU check.

## License

MIT. See [LICENSE.txt](LICENSE.txt).
