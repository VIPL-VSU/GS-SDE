Supplementary Materials

===========================================================================
Paper Title: GS-SDE: 3D Gaussian Splatting-based Adaptive Scene Modeling in Semi-Dynamic Environments
===========================================================================

Overview
--------
This archive contains supplementary materials supporting the methodology and experimental results presented in the manuscript. The materials are divided into two main parts:
1. A sample benchmark case demonstrating the data structure for a scene change task.
2. A supplementary document providing additional experimental results, implementation details, and analyses that complement the main manuscript.


1. Dataset Case Description (scene change task case)
---------------------------
The folder provided represents a complete data instance for a single scene change task. Below is the detailed description of the file structure and contents:

* **task_info.json**: 
    Contains the configuration and metadata for the scene change task. It includes scripts for the AI2THOR environment to manipulate objects, allowing for the precise reproduction of the environment's state before and after the change.

* **init_c2w.json**: 
    Stores the initial pose (camera-to-world) of the robot. The robot starts from this position to detect scene changes and initiates the autonomous multi-view data collection process.

* **init_*.{png/bin}** (e.g., init_rgb.png, init_depth.bin.): 
    A set of files containing the initial RGB and Depth observations captured from the robot's initial view (corresponding to init_c2w).

* **direct_surround/**: 
    This directory contains the dataset autonomously collected by the robot execution. It includes:
    - RGB-D images collected via the proposed heuristic exploration strategy.
    - Corresponding camera poses (c2w) for each captured frame.

* **test_rgb/**: 
    Contains 20 Ground Truth (GT) images captured from novel views. These are used for quantitatively evaluating the rendering quality of the updated scene.

* **transforms_test.json**: 
    Contains the camera parameters and poses corresponding to the evaluation images in the `test_rgb` folder.

* **test_mask_gt/**: 
    Contains binary masks identifying the specific objects that underwent changes in the evaluation views. These masks are utilized to calculate image quality metrics specifically for the local regions where changes occurred.


2. Supplementary Document (supplementary_material.pdf)

The supplementary document provides additional materials that complement the main manuscript, including extended experimental results, implementation and evaluation details, and further analyses that are omitted from the main paper due to space limitations. It is intended to provide additional evidence and clarification for the methodology and experimental evaluation presented in the manuscript.

Viewing Instructions
--------------------
* **Data**: JSON files can be inspected using any standard text editor or IDE (e.g., VS Code, Notepad++). Image files (.png) and binary depth files (.bin) can be visualized using standard image viewers or processed using Python libraries such as OpenCV, PIL, or NumPy.
* **Supplementary Document**: The file supplementary_material.pdf can be viewed with any standard PDF reader.
