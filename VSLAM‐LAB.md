Welcome to the VSLAM-LAB wiki!

# Helpful Commands

```
pixi run baseline-info <baseline>

#Examples:
pixi run baseline-info monogs
pixi run baseline-info droidslam
pixi run baseline-info orbslam2

pixi run print_datasets

pixi run print_baselines
```

# Install Baselines
```
pixi run git-clone <baseline>
pixi run install <baseline>
pixi run baseline-info <baseline>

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

