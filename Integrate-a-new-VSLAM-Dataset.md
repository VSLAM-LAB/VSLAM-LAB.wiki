In VSLAM-LAB, datasets are stored in the **VSLAM-LAB-Benchmark** folder. By default, this folder is created in the same parent directory as the VSLAM-LAB repository.

To illustrate the integration process, this guide uses the integration of the **ETH3D dataset** into VSLAM-LAB as a concrete example. You can follow the steps below to replicate this structure for your own dataset.

For a complete reference, you can view the specific files created for this example: [dataset_eth3d.py](https://github.com/VSLAM-LAB/VSLAM-LAB/blob/main/Datasets/dataset_eth.py) and [eth3d.yaml](https://github.com/VSLAM-LAB/VSLAM-LAB/blob/main/Datasets/dataset_eth.yaml).

**We provide a method to validate the compliance of your dataset integration with VSLAM-LAB standards:**
```bash
# pixi run validate-dataset <dataset_name>
pixi run validate-dataset eth
```
## Structure the Data
Organize your dataset folder structure within **VSLAM-LAB-Benchmark** as shown below.
```
~/VSLAM-LAB-Benchmark
└── YOUR_DATASET
    └── sequence_01
        ├── rgb_0
            └── img_01
            └── img_02
            └── ...
        ├── calibration.yaml
        ├── rgb.csv
        └── groundtruth.csv
    └── sequence_02
        ├── ...
    └── ...   
```

## Derive `dataset_eth.py` & `dataset_eth.yaml`
You need to create a Python class to handle the dataset logic and a YAML file for its default configuration.

1. **Create the Python Class**: Derive a new class `Datasets/dataset_files/dataset_eth.py` inheriting from `Datasets/DatasetVSLAMLab.py`.

2. **Create the Config File**: Create a corresponding YAML configuration file named `Datasets/dataset_files/dataset_eth.yaml`.
	
## Register the Dataset
Register your new dataset class in `Datasets/get_dataset.py`.

1. Import your new class.

2. Add it to the `get_dataset` switcher dictionary.
```python

 from Datasets.dataset_files.dataset_eth import ETH_dataset
    ...
 def get_dataset(dataset_name, benchmark_path)
    ...
    switcher = {
        "rgbdtum": lambda: RGBDTUM_dataset(benchmark_path),
        ...
        "eth": lambda: ETH_dataset(benchmark_path),
    }
```
## Example .yaml
```yaml
dataset_name: eth

# Required Keys
rgb_hz: 30.0
modes: ['mono', 'rgbd']
cam_models: ['pinhole']

# Optional Keys
url_download_root: "https://www.eth3d.net/data/slam/"
depth_factor: 5000.0 # Depth in meters = depth_value / depth_factor

# List of Sequences
sequence_names:
  - cables_1
  - cables_2
  - ...

# Metadata
about:
  license: CC BY-NC-SA 4.0
  summary: ETH3D SLAM & Stereo Benchmarks
  homepage: https://www.eth3d.net/
  authors:
    - Thomas Schöps
    - Johannes L. Schönberger
    - Others

vslamlab_maintainer:
  name: Alejandro Fontan
  email: alejandro.fontan@qut.edu.au
  date: 2026-03-07
```
## Helpers
| Topic | Task | Examples |
|:---------:|:-----------:|:----------:|
| HuggingFace| Get data from HuggingFace |[**dataset_ariel.py**](https://amrl.cs.utexas.edu/coda/) |