Welcome to the VSLAM-LAB wiki!

# Helpful Commands

* `pixi run print_datasets` (default 5000): Specifies the scaling of depth values in the input (e.g., if reading 16-bit PNG files): input_depth = depth_scaling * depth_in_meters. The default of 5000 applies to the TUM RGB-D and ETH3D SLAM benchmark datasets.

* `pixi run print_baselines` (default 5000): Specifies the scaling of depth values in the input (e.g., if reading 16-bit PNG files): input_depth = depth_scaling * depth_in_meters. The default of 5000 applies to the TUM RGB-D and ETH3D SLAM benchmark datasets.

* `pixi run baseline-info <baseline>` (default 5000): Specifies the scaling of depth values in the input (e.g., if reading 16-bit PNG files): input_depth = depth_scaling * depth_in_meters. The default of 5000 applies to the TUM RGB-D and ETH3D SLAM benchmark datasets.
```
#Examples:
pixi run baseline-info monogs
pixi run baseline-info droidslam
pixi run baseline-info orbslam2
```

# Install Baselines
* `pixi run git-clone <baseline>` (default 5000): Specifies the scaling of depth values in the input (e.g., if reading 16-bit PNG files): input_depth = depth_scaling * depth_in_meters. The default of 5000 applies to the TUM RGB-D and ETH3D SLAM benchmark datasets
* `pixi run install <baseline>` (default 5000): Specifies the scaling of depth values in the input (e.g., if reading 16-bit PNG files): input_depth = depth_scaling * depth_in_meters. The default of 5000 applies to the TUM RGB-D and ETH3D SLAM benchmark datasets
* `pixi run baseline-info <baseline>` (default 5000): Specifies the scaling of depth values in the input (e.g., if reading 16-bit PNG files): input_depth = depth_scaling * depth_in_meters. The default of 5000 applies to the TUM RGB-D and ETH3D SLAM benchmark datasets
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

