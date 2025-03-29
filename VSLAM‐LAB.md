Welcome to the VSLAM-LAB wiki!

# Helpful Commands
```
* `pixi run print_datasets`: Lists all available datasets (e.g., RGBD-TUM, ETH3D) supported by VSLAM-LAB.

* `pixi run print_baselines`: Lists all available SLAM baselines (e.g., ORB-SLAM2, DROID-SLAM) that can be installed and used.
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
# Experiment yaml file
Options
```
Parameters: {verbose: 1, mode: rgbd, rgb_txt: rgbd_depth_anything_v2.txt}
```

# Depth Estimation tools
## Depth Anything V2

```
pixi run -e depthanything execute --sequence_path <dataset/sequence>
pixi run -e depthanything execute --sequence_path REPLICA/office0
```

