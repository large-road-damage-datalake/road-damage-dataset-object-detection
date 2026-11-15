# Road Damage Dataset: Potholes, Cracks and Manholes

## Overview

Road Damage Dataset: Potholes, Cracks and Manholes is a task-specific object detection package derived from the Zenodo release.

- Task: object_detection
- Images: 2009
- Annotations: 4737
- Classes: 3 (manhole, pothole, crack)
- Annotation format: YOLO TXT bounding boxes, COCO JSON annotations 
- Split: no official train/val/test split is provided in source release

## Acquisition

- Collected in urban and rural areas around Rome and Sacrofano, Italy, with a GoPro HERO7 mounted on a moving vehicle and a Samsung Galaxy A14 smartphone for stationary captures.
- All images are 640x360; the footage varies in lighting, perspective, pavement texture, weather and speed (0-50 km/h).
- Manholes are included deliberately to reduce pothole false positives. The source also provides polygon annotations (normalized quadrilaterals).

## Source Dataset

- Name: Road Damage Dataset: Potholes, Cracks and Manholes
- Source record: https://zenodo.org/records/18528034
- Dataset DOI: https://doi.org/10.5281/zenodo.18528034
- Related paper DOI: https://doi.org/10.1038/s41598-026-46679-4

## License

Creative Commons Attribution 4.0 International (CC BY 4.0)

## Repository Links

- Package repo: https://github.com/large-road-damage-datalake/road-damage-dataset-object-detection
- Source dataset: https://zenodo.org/records/18528034

## Package Contents

- METADATA.json
- stats/
- visualizations/
- ABSTRACT.md
- SUMMARY.md
- CITATION.bib
- CITATION.md
- DOWNLOAD.md
- LICENSE.md
