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

### Notebooks

#### Cluster_Annotation/
- **cluster_planktivore_training_images.ipynb** - Uses Vision Transformer (ViT) features and HDBSCAN clustering to organize and label planktivore training images. Includes uploading clustered datasets to Hugging Face.

#### Model_Analysis/
- **synchro-Apr2025-planktivore-inference-mosaics.ipynb** - Generates image mosaics of model predictions grouped by class, creates summary statistics of inference confidence scores.
- **synchro-Apr2025-planktivore-validation.ipynb** - Validates model performance (mbari-ptvr-vits-b8-20250826) against manual annotations using confusion matrices, precision-recall curves, and classification metrics.

#### LRAUV_Analysis/
- **synchro-Apr2025-planktivore-occurance-low-mag.ipynb** - Analyzes low magnification camera image abundance aligned with LRAUV CTD data including depth binning and temporal alignment.
- **synchro-Apr2025-planktivore-occurance-high-mag.ipynb** - Analyzes high magnification planktivore image occurrence with LRAUV physical/optical data, includes deployment mapping.
- **synchro-Apr2025-planktivore-occurance-high-mag-bytime.ipynb** - Time-series analysis of high magnification data, adds model inference classifications to LRAUV profiles, generates ROI counts per sample.
- **synchro-Apr2025-planktivore-depth-binning.ipynb** - Bins LRAUV cast data by depth (down/up phases) and integrates classification output for depth-stratified analysis.
- **synchro-Apr2025-optical-backscatter.ipynb** - Analyzes optical backscatter coefficients (470nm, 650nm) from LRAUV including spectral slope calculations and particle size inference.

## Getting Started
To begin working with the Planktivore camera project, clone the repository and install the necessary dependencies. The `code/` directory contains all scripts needed to run the processing pipeline on new data or reproduce results.

```bash
git clone https://github.com/patcdaniel/synchro-2025-planktivore.git
cd Planktivore
# Install required packages (e.g., via pip or conda)
```

## Workflow

### 1. Model Inference
Run `planktivore-inference.py` on raw planktivore images using the trained ViT model (mbari-ptvr-vits-b8-20250826):
- Processes high and low magnification camera images
- Outputs predictions with top-3 labels and confidence scores
- Results saved to `inference_out/` as parquet files

### 2. Model Validation (Optional)
Use manual annotations to validate model performance:
- Cluster images using ViT features + HDBSCAN for efficient annotation
- Upload labeled datasets to Hugging Face for version control
- Generate confusion matrices and precision-recall curves
- Calculate classification metrics (accuracy: 31.3% without threshold, improves with confidence filtering)

### 3. Data Integration
Align planktivore data with LRAUV sensor data:
- Parse timestamps from image filenames (Unix microseconds format)
- Load LRAUV netCDF files from Axiom Research Workspace
- Detect and label cast profiles using turning point detection (Savitzky-Golay filtering)
- Match image timestamps to LRAUV samples within time windows

### 4. Depth Binning
Bin LRAUV profiles by depth for statistical analysis:
- Separate down/up cast phases
- Configurable bin sizes (1-5 meter bins typical)
- Calculate elapsed time, representative timestamps, and start/end times per bin
- Compute normalized image counts (images per second per bin)
- Add class-specific counts from inference results

### 5. Analysis & Visualization
Generate spatial-temporal visualizations:
- Time-depth sections of chlorophyll, temperature, optical backscatter
- Isopycnal contours overlaid with plankton distributions
- Spectral slope (η) calculations from dual-wavelength backscatter (470nm/650nm)
- Distance-from-shore transect plots
- Class-specific occurrence patterns (e.g., Pseudo-nitzschia distributions)

## Notes

### Data Sources
- **LRAUV netCDF files**: Downloaded from Axiom Research Workspace (202504142054_202504181753_2S_scieng.nc series)
- **Bathymetry**: GeoTIFF from Monterey Bay CRM
- **Planktivore images**: Stored on external drive at `/Volumes/patrick_ssd/Synchro_April_2025/`
- **Model**: `mbari-ptvr-vits-b8-20250826` (25-class ViT classifier, ~95% training accuracy)

### Key Dependencies
- **Machine Learning**: PyTorch, torchvision, transformers (Hugging Face)
- **Geospatial**: xarray, rasterio, cartopy, gsw (seawater properties)
- **Clustering**: HDBSCAN, UMAP, scikit-learn
- **Oceanography**: cmocean (colormaps)

### Processing Notes
- Image timestamps extracted from filenames use Unix microseconds format
- LRAUV cast detection uses Savitzky-Golay smoothing (window=21, polynomial=2, prominence=4m)
- Manually identified bad casts removed: cast_id_unique = [158, 222, 250, 292, 340, 496, 42, 43, 223, 29, 341, 408]
- Optical backscatter values >0.015 m⁻¹ masked as QC failures
- Confidence threshold of 0.8-0.97 recommended for inference filtering
- Manual validation dataset: 7,895 images (33 classes mapped to 25 model classes)

