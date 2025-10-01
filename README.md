# Synchro Planktivore Processing
Author: Patrick Daniel


## Description
The Planktivore camera project is deployed on the Long Range Autonomous Underwater Vehicle (LRAUV) during the Synchro mission. This repository demonstrates a complete processing pipeline starting from model inference on collected imagery, through region of interest (ROI) alignment and classification, to binning data for visualization. It serves as a resource for analyzing underwater camera data to study planktivorous fish populations.

![](./figures/lrauv_track_april2025.png)


__Image Occurance__
![](./figures/binned_profiles_april2025.png)

__Pseudo-nitzschia__
![](./figures/mosaics/Pseudo-nitzschia_over95.png)
![](./figures/binned_pseudo-nitzschia.png)

## Repository Structure

| Folder/File       | Description                                         |
|-------------------|-----------------------------------------------------|
| `planktivore-inference.py`           | Runs inference from the trained model|
| `inference_out/`        | Processed data outputs |
| `notebooks/`      | Jupyter notebooks demonstrating analysis workflows and visualization |

## Getting Started
To begin working with the Planktivore camera project, clone the repository and install the necessary dependencies. The `code/` directory contains all scripts needed to run the processing pipeline on new data or reproduce results.

```bash
git clone https://github.com/patcdaniel/synchro-2025-planktivore.git
cd Planktivore
# Install required packages (e.g., via pip or conda)
```

## Workflow
1. Run inference scripts on raw image data to detect and extract regions of interest.
2. Perform ROI alignment and classification using provided alignment and classification scripts.
3. Bin classified data spatially and temporally for visualization and further analysis.
4. Use notebooks for exploring processed data and generating visual summaries.

## Notes
- Ensure all dependencies are installed and up to date before running scripts.
- Follow coding standards and documentation guidelines provided in the repository.
- For questions or contributions, please contact the project lead.

