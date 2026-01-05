# Integrate a new VSLAM Dataset 

In VSLAM-LAB, datasets are stored in the **VSLAM-LAB-Benchmark** folder. By default, this folder is created in the same parent directory as the VSLAM-LAB repository.

To illustrate the integration process, this guide uses the integration of the **ETH3D dataset** into VSLAM-LAB as a concrete example. You can follow the steps below to replicate this structure for your own dataset.

For a complete reference, you can view the specific files created for this example: [dataset_eth3d.py](https://github.com/VSLAM-LAB/VSLAM-LAB/blob/main/Datasets/dataset_eth.py) and [eth3d.yaml](https://github.com/VSLAM-LAB/VSLAM-LAB/blob/main/Datasets/dataset_eth.yaml).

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

2. **Create the Config File**: Create a corresponding YAML configuration file named `dataset_eth.yaml`.
	
## Register the Dataset
Register your new dataset class in `Datasets/get_dataset.py`.

1. Import your new class.

2. Add it to the `get_dataset` switcher dictionary.
```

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