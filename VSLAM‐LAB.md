Welcome to the VSLAM-LAB wiki!

# Helpful Commands
* `pixi run print_datasets`: Lists all available datasets (e.g., RGBD-TUM, ETH3D) supported by VSLAM-LAB.
* `pixi run print_baselines`: Lists all available SLAM baselines (e.g., ORB-SLAM2, DROID-SLAM) that can be installed and used.
* `pixi run set-benchmark-path <path>`: Sets the root path where datasets are stored for running benchmarks. This path is used by VSLAM-LAB to locate dataset sequences.
* `pixi run set-evaluation-path <path>`: Sets the root path where evaluation results and logs will be saved after running experiments.
```
# Example
pixi run set-benchmark-path /media/${USER}/data
pixi run set-evaluation-path /media/${USER}/data
```
# Install Baselines
* `pixi run git-clone <baseline>`: Clones the source code of the selected SLAM baseline into the VSLAM-LAB environment.
* `pixi run install <baseline>`: Installs dependencies and compiles the selected baseline, making it ready for use.
* `pixi run baseline-info <baseline>`: Shows detailed information about a specific SLAM baseline, such as compatible datasets, parameters, and evaluation tools.
```
# Example
pixi run git-clone orbslam2
pixi run install orbslam2
pixi run baseline-info orbslam2
```
# To do's
- [ ] VI Extension
- [ ] Include Semantic Segmentation
- [ ] Include casual video calibration
- [ ] Include newer datasets ...
- [ ] Include DSO
- [ ] Include ARIEL dataset: https://github.com/ntnu-arl/underwater-datasets
- [ ] Standardized dataset derived classes