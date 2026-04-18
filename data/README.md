# Data Directory

This directory should contain the input data files required by the analysis
pipeline. Data files are not included in this repository due to patient
privacy considerations.

## Required Files

### CT-Data-final-2026.csv

Longitudinal volumetric data extracted via SynthSR + FastSurfer (longitudinal
stream). One row per subject x session.

**Key columns:**

- `subject`: Subject identifier (e.g., sub-031P)
- `session`: Timepoint (ses-01 = baseline, ses-02 = follow-up)
- `AcquisitionDate`: CT scan date (dd/mm/yyyy)
- `Dx-group-final`: Diagnostic group (FTD or PPD)
- `EstimatedTotalIntraCranialVol`: Template-based eTIV from FastSurfer
- `BrainSegVolNotVent`: Total brain volume excluding ventricles
- `lh_*_volume`, `rh_*_volume`: FastSurfer regional volumes (Desikan-Killiany atlas)
- `Age-S1`: Age at baseline scan
- `Age-clinic`: Age at clinic presentation
- `Age-sx-onset`: Age at symptom onset
- `ACE-III`: Addenbrooke's Cognitive Examination III score
- `IBQ-sx-dur`: Symptom duration from the Interpersonal Behaviours Questionnaire
- `PatientSex`: Patient sex (M/F)

### fsqc-results.csv

FastSurfer Quality Control (FSQC) pipeline output. One row per scan.

**Key columns:**

- `subject`: Scan identifier (e.g., sub-031P_ses-01)
- `wm_snr_orig`: White matter signal-to-noise ratio
- `gm_snr_orig`: Grey matter signal-to-noise ratio
- `con_snr_lh`, `con_snr_rh`: Contrast-to-noise ratio (left/right hemisphere)
- `n_outlier_norms`: Number of outlier surface norms

### ct_sizes.csv

CT voxel dimensions extracted from NIfTI headers after DICOM conversion.
One row per scan.

**Key columns:**

- `subject`: Scan identifier (e.g., sub-031P_ses-01)
- `resolution`: Voxel dimensions as "XxYxZ" string (mm)
- `size`: Matrix dimensions as "NxxNyxNz"
- `sizeMb`: File size
