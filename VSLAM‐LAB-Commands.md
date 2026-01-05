## VSLAM‐LAB Pipeline Commands
Instead of running the full VSLAM-LAB pipeline, you can interact with datasets and baselines using the commands below:

```bash
pixi run validate-experiment-yaml <exp_yaml>             # Example: pixi run validate-experiment-yaml configs/exp_vslamlab.yaml
pixi run overwrite-exp <exp_yaml>                        # Example: pixi run overwrite-exp configs/exp_vslamlab.yaml
pixi run update-experiment-csv-logs <exp_yaml>           # Example: pixi run update-experiment-csv-logs configs/exp_vslamlab.yaml

pixi run check-experiment-resources <exp_yaml>           # Example: pixi run check-experiment-resources configs/exp_vslamlab.yaml
pixi run get-experiment-resources <exp_yaml>             # Example: pixi run get-experiment-resources configs/exp_vslamlab.yaml

pixi run check-experiment-state <exp_yaml>               # Example: pixi run check-experiment-state configs/exp_vslamlab.yaml

pixi run install-baseline <baseline>                     # Example: pixi run install-baseline droidslam
pixi run install-baselines <baseline1> <baseline2> ...   # Example: pixi run install-baselines droidslam orbslam2

pixi run download-sequence <dataset> <sequence>          # Example: pixi run download-sequence eth table_3
pixi run download-sequences <dataset1> <sequence1> <dataset2> <sequence2> ... \
                                                         # Example: pixi run download-sequences eth table_3 rgbdtum rgbd_dataset_freiburg1_xyz
pixi run download-dataset <dataset>                      # Example: pixi run download-dataset eth
pixi run download-datasets <dataset1> <dataset2>         # Example: pixi run download-datasets eth rgbdtum

pixi run run-exp <exp_yaml>                              # Example: pixi run run-exp configs/exp_vslamlab.yaml
pixi run evaluate-exp <exp_yaml>                         # Example: pixi run evaluate-exp configs/exp_vslamlab.yaml
pixi run compare-exp <exp_yaml>                          # Example: pixi run compare-exp configs/exp_vslamlab.yaml

```
## VSLAM-LAB Info Functions
```bash
pixi run baseline-info <baseline>
pixi run print-baselines
pixi run print-datasets
```