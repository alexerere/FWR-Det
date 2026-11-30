# FWR-Det

## Overview

Ground-based visual detection supports the vision-assisted recovery of fixed-wing unmanned aerial vehicles (UAVs). During approach, changes in apparent size and orientation alter the target outline and the detail available for detection. Background clutter and varying illumination can further affect target visibility.

FWR-Det provides real ground-view RGB images for studying these detection challenges. It contains 11361 images and 11490 bounding-box annotations from 113 video clips. The images cover multiple fixed-wing UAV types, indoor and outdoor scenes, and different outdoor weather conditions. Manually reviewed annotations and predefined training, validation and test splits support detector development and evaluation. Each source clip is assigned in full to one subset.

Manuscript status: The accompanying Data Descriptor has been submitted to Scientific Data and is currently under consideration.


## Download

- [Download FWR-Det from Google Drive](https://drive.google.com/drive/folders/1-A-BCQRtWZDxYc2VRFkrD6KO2O1wknYJ?usp=drive_link)  
- [Download FWR-Det from Baidu Netdisk](https://pan.baidu.com/s/1hx9EG1PcTIEW3zdF7diitw)
  - Access code: `gsrh`

Download the images and bounding-box annotations from either location.
Keep the predefined training, validation and test splits described below.
The dataset configuration file is provided in ['data.yaml'](data.yaml).

FWR-Det is a ground-view image dataset for fixed-wing unmanned aerial vehicle detection in vision-assisted recovery. The dataset contains 11361 RGB images and 11490 bounding-box annotations for a single UAV class. Images were extracted from 113 video clips, with each clip assigned to one subset.

Project repository: <https://github.com/alexerere/FWR-Det>

## Dataset version and splits

The dataset version is **FWR-DET**. The predefined training, validation and test splits are:

| Subset | Images | Bounding boxes | Source clips |
| --- | ---: | ---: | ---: |
| Training | 7964 | 8093 | 75 |
| Validation | 1123 | 1123 | 11 |
| Test | 2274 | 2274 | 27 |
| Total | 11361 | 11490 | 113 |

## Dataset organisation

The image-label dataset uses the following directory structure:

```text
FWR-DET/
├── images/
│   ├── train/
│   ├── val/
│   └── test/
├── labels/
│   ├── train/
│   ├── val/
│   └── test/
└── data.yaml
```

An image and its label file share the same filename stem. Clip identifiers link related images to their source clip and assigned subset.

## Annotation format

Annotations use the YOLO text format, with one bounding box per line:

```text
class_id x_center y_center width height
```

The class identifier is `0` for `UAV`. Centre coordinates and box dimensions are normalised by the original image width and height.

## Dataset configuration

The configuration example in `data.yaml` defines the single class and the three image subsets. Set `path` to the absolute location of the downloaded `FWR-DET` directory before using it with a compatible detector implementation. Keep the predefined splits for comparison with the manuscript results.

## Usage and responsible use

FWR-Det supports research on ground-view detection of fixed-wing UAVs,
including vision-assisted recovery. For comparisons with the reported
benchmark, use the predefined training, validation and test splits.
Report any changes to the data or evaluation protocol.

Users should follow applicable legal and institutional requirements
and respect privacy when using the data. Questions about the dataset
or its annotations can be directed to the corresponding author.

## License

The FWR-Det dataset, including its RGB images, bounding-box annotations
and predefined data splits, is licensed under the
[Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

You may share and adapt the licensed material, including for commercial
purposes, provided that you give appropriate credit, link to the license
and indicate any changes.

See [LICENSE](LICENSE) for the full license text.

## Citation

If you use FWR-Det in your research, please cite the dataset repository:

Yao, Y., Wu, J., Zhu, J. and Hao, Y. FWR-Det. GitHub (2026).
https://github.com/alexerere/FWR-Det





## Authors and contact

Yu Yao, Jun Wu, Jun Zhu and Yisheng Hao

College of Intelligence Science and Technology, National University of Defense Technology, Changsha 410073, China

Corresponding author: Jun Wu — <wujun2008@nudt.edu.cn>
