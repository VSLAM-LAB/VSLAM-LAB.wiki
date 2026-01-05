In VSLAM-LAB, we support two integration modes for every baseline to accommodate different use cases:
1. Executable Mode (e.g., `vggtslam`): The baseline is included as a standard Conda/Pixi dependency. This mode is faster to set up and less prone to compilation errors.

2. Development Mode (e.g., `vggtslam-dev`): The baseline is cloned directly from a Git repository and compiled from scratch. This allows developers to access and modify the source code.

**Note**: While we encourage implementing both modes to maximize usability (offering both speed for users and flexibility for developers), it is fully supported to integrate only one of them if preferred.

To illustrate the integration process, this guide uses the integration of **VGGT-SLAM** into **VSLAM-LAB** as a concrete example. You can follow the steps below to replicate this structure for your own baseline. [View VGGT-SLAM Integration Commit](https://github.com/VSLAM-LAB/VSLAM-LAB/commit/259f7aec88d4576880f3cc98983660f508af13a9)

## Edit `pixi.toml`
Define the environments and dependencies in `pixi.toml`. For more details on syntax, refer to the [Pixi documentation](https://pixi.prefix.dev/latest/).

Add the environment definitions and feature details as follows:

```
[environments]
vggtslam = { features = ["vggtslam", "cuda126", "py11"], solve-group = "vggt" }
vggtslam-dev = { features = ["vggtslam-dev", "cuda126", "py11", "vggt"], solve-group = "vggt" }

########################################################################################################################
########################################################################################################################
# vggtslam
[feature.vggtslam]
channels = ["https://prefix.dev/conda-forge", "fontan"]
platforms = ["linux-64"]

[feature.vggtslam.dependencies]
vggtslam-vslamlab = { channel = "fontan" }
gtsam = { channel = "fontan" }
tqdm = "*"
viser = "*"
termcolor = "*"
pytorch-lightning = "*"
huggingface_hub = "*"
pytorch-metric-learning = "*"

[feature.vggtslam.tasks]
git-clone = 'git clone https://huggingface.co/vslamlab/vggtslam-vslamlab Baselines/VGGT-SLAM'
execute-mono = { cmd = 'vslamlab_vggtslam_mono', cwd = "Baselines/VGGT-SLAM" }

########################################################################################################################
# ########################################################################################################################
# vggtslam-dev
[feature.vggtslam-dev]
channels = ["https://prefix.dev/conda-forge" , "fontan"]
platforms = ["linux-64"]

[feature.vggtslam-dev.tasks]
git-clone = "./git-clone.sh VSLAM-LAB VGGT-SLAM-VSLAM-LAB VGGT-SLAM-DEV"
install = {cmd = './setup.sh', cwd = 'Baselines/VGGT-SLAM-DEV', depends-on = ['git-clone']}
execute-mono = { cmd = 'python3 vslamlab_vggtslam_mono.py', cwd = "Baselines/VGGT-SLAM-DEV" }

[feature.vggtslam-dev.dependencies]
# Build Tools
compilers = "*"
cmake = "*"
make = "*"

boost = "*"
unzip = "*"

# Core Libraries
pytorch-gpu = "*"
torchvision = "*"
...
```
## Derive `baseline_vggtslam.py`
Create a new class `file Baselines/baseline_files/baseline_vggtslam.py` by inheriting from `Baselines/BaselineVSLAMLab.py`.

This file handles the initialization and execution logic for both the standard and development versions.

```
from pathlib import Path

from Baselines.BaselineVSLAMLab import BaselineVSLAMLab

SCRIPT_LABEL = f"\033[95m[{Path(__file__).name}]\033[0m "


class VGGTSLAM_baseline(BaselineVSLAMLab):
    """VGGT-SLAM helper for VSLAM-LAB Baselines."""
    def __init__(self, baseline_name='vggtslam', baseline_folder='VGGT-SLAM'):

        default_parameters = {'verbose': 1, 'mode': 'mono'}
        
        # Initialize the baseline
        super().__init__(baseline_name, baseline_folder, default_parameters)
        self.color = (1.000, 0.050, 0.600)
        self.modes = ['mono']
        self.camera_models = ['pinhole']

    def build_execute_command(self, exp_it, exp, dataset, sequence_name):
        return super().build_execute_command_python(exp_it, exp, dataset, sequence_name)
        
    def is_installed(self) -> tuple[bool, str]:  
        return (True, 'is installed') if self.is_cloned() else (False, 'not installed (conda package available)')
    
class VGGTSLAM_baseline_dev(VGGTSLAM_baseline):
    """VGGT-SLAM-DEV helper for VSLAM-LAB Baselines."""

    def __init__(self):
        super().__init__(baseline_name = 'vggtslam-dev', baseline_folder =  'VGGT-SLAM-DEV')
        self.color = tuple(max(c / 2.0, 0.0) for c in self.color)
        
    def is_installed(self) -> tuple[bool, str]:
        is_installed = (self.baseline_path / 'vggt_slam.egg-info' / 'top_level.txt').is_file()
        return (True, 'is installed') if is_installed else (False, 'not installed (auto install available)')
```

## Register the Baseline
Register your new baseline class in `Baselines/get_baseline.py`
1. Import your new classes.
 
2. Add them to the `get_baseline_switcher` dictionary.
```
from Baselines.baseline_files.baseline_vggtslam import VGGTSLAM_baseline
from Baselines.baseline_files.baseline_vggtslam import VGGTSLAM_baseline_dev
    ...
 def get_baseline_switcher():
    ...
    switcher = {
        "droidslam": lambda: DROIDSLAM_baseline(),
        ...
        "vggtslam": lambda: VGGTSLAM_baseline(),
        "vggtslam-dev": lambda: VGGTSLAM_baseline_dev(),
    }
```
## Final Steps
* Update `.gitignore`: Ensure your new package folders (e.g., Baselines/VGGT-SLAM-DEV) are added to `.gitignore`.

* Update Documentation: Add the new baseline to the comparison table in the main README.md.

## Create a Conda Package (Optional)
If you wish to package your VSLAM system integration for easier distribution and reproducibility, you can create a Conda package. VSLAM-LAB utilizes `rattler-build` to streamline this process.

You can find instructions, along with `recipe.yaml` and `build.sh` examples specifically created for VSLAM-LAB, in the [VSLAM-LAB Conda Packages repository](https://github.com/VSLAM-LAB/conda-packages).

Quick Reference

A typical Conda package requires two primary files:

    `recipe.yaml`: Defines the package metadata, dependencies, and source code location.

    `build.sh`: The shell script that executes the build steps (e.g., CMake commands).