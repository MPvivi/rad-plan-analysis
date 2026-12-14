# RAD planned-motion analysis

Research-use Colab notebook for planned collimator motion and MU allocation from DICOM RTPLAN.

## Use
Upload the notebook into Google Colab, then follow its sections in order. Obtain the source RTPLAN files independently; this repository contains no provider DICOM data. Set UPLOAD_FILES=True to upload authorized local files, or edit DATA_DIR. Configure CASES before running.

Outputs: descriptive CSV files, rad_analysis.xlsx, planned_motion PNG/PDF/TIFF, settings and logs. Review all errors, warnings and consistency checks before using results. No MU/degree cutoff is used.

## Data source
Varian Medical Systems, RapidArc Dynamic:
https://www.varian.com/tr/products/radiotherapy/treatment-planning/rapidarc-dynamic
This is a product/resource entry point, not a guaranteed direct dataset download link. Access and use are subject to provider terms. Source datasets and generated case-study outputs are not bundled.

## Limitations
Shortest-path collimator assumption; MWCR depends on control-point discretization. Planned data only, not measured delivery performance. Not a clinical decision-making tool. 
## Verification
Python syntax was checked, included synthetic tests passed, and PNG/PDF/TIFF generation was smoke-tested with synthetic intervals. The complete Colab installation/upload workflow and original Varian DICOM analysis were not executed in the packaging environment.
