# CarsPk_Parts: Pakistani Vehicle Part Annotation Dataset

CarsPk_Parts is a vehicle-part annotation dataset designed to support fine-grained vehicle recognition and part-based computer vision research, with a focus on commonly encountered passenger vehicles in Pakistan.

The dataset extends existing vehicle imagery through bounding-box annotations of visually discriminative vehicle components. These annotations enable researchers to investigate localized vehicle features rather than relying exclusively on whole-vehicle appearance.

## Overview

Vehicle make and model recognition (VMMR) is a challenging fine-grained recognition task due to visual similarities between vehicle models, variations in viewpoint, and differences between model generations. CarsPk_Parts provides part-level annotations to facilitate the development and evaluation of computer vision approaches addressing these challenges.

## Annotated vehicle parts

| Category | Description |
| --- | --- |
| `logo` | Manufacturer emblem |
| `front_lights` | Front lighting assemblies |
| `back_lights` | Rear lighting assemblies |
| `front_bumper` | Front bumper region |
| `back_bumper` | Rear bumper region |

Annotations represent visible vehicle components using bounding boxes.

## Research applications

- Vehicle part detection and localization
- Vehicle make and model recognition (VMMR)
- Fine-grained visual classification
- Few-shot and one-shot vehicle recognition
- Part-based feature extraction and representation learning
- Intelligent transportation systems

## Dataset statistics

Detailed statistics, including image counts, annotation counts, class distributions, and vehicle model coverage, will be provided with the finalized dataset release.

## Dataset organization and annotation format

The dataset is intended for object detection workflows using YOLO-compatible bounding-box annotations. Each annotation record follows the format:

```text
<class_id> <x_center> <y_center> <width> <height>
```

Bounding-box coordinates are normalized relative to the corresponding image dimensions. The finalized release will include the directory structure, numeric class mapping, and instructions for loading the dataset.

## Dataset access

The dataset is currently being prepared for public release. Download links, version information, and usage instructions will be added when the release is finalized.

## Data provenance and acknowledgments

CarsPk_Parts builds upon existing vehicle imagery by introducing vehicle-part annotations for fine-grained recognition research. The contribution of the original dataset authors is gratefully acknowledged.

Full source references and applicable image-use terms will accompany the finalized release. The original imagery and newly contributed annotations may be subject to different licensing conditions.

## Citation

A formal citation and BibTeX entry will be provided upon publication of the associated dataset paper.

## License

Licensing and redistribution terms will be specified before the public dataset release. Until then, this repository does not grant additional rights to redistribute the underlying source imagery.

## Maintainer

**Nisar Ahmed Siddiqui**  
Department of Computer Science  
Sukkur IBA University, Pakistan  
GitHub: [nisarsidiki](https://github.com/nisarsidiki)

For questions, feedback, or annotation corrections, please use the repository's [Issues](https://github.com/nisarsidiki/CarsPk_Parts/issues) section.

## Release status

**Under preparation.** Dataset documentation, release assets, and publication references will be updated as they become available.
