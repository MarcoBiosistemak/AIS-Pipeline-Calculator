# AIS/ISS/NISS Computation from PDF Forensic Reports

Toy example repository demonstrating computation of AIS, ISS, and NISS scores from pre-generated PDF forensic reports (see example PDFs in the repo).

## Pipeline Overview
The entire implementation is contained in a single Jupyter Notebook (`notebook.ipynb`). It processes PDFs describing traumatic events as follows:

1. **Text Extraction**: Use [pdfplumber (Python)](https://github.com/jsvine/pdfplumber) to pull key injury-related text from the PDF.
2. **ICD-10 Prediction**: Feed extracted descriptions into a free Hugging Face model, [AkshatSurolia/ICD-10-Code-Prediction (Python)](https://huggingface.co/AkshatSurolia/ICD-10-Code-Prediction), which outputs standardized ICD-10-CM codes.
3. **Score Calculation**: Switch to R with the [icdpicr library](https://cran.r-project.org/web/packages/icdpicr/icdpicr.pdf) to map ICD codes to regional AIS scores and compute total ISS/NISS.

## Usage
1. Install dependencies: `pip install pdfplumber transformers torch rpy2` (for R integration).
2. Run the notebook with your PDF reports.
3. Outputs: AIS per region, ISS, NISS for each report.

**Note**: Tested on 5 fictional examples. For Spanish/Euskera reports, add a translation step (e.g., Helsinki-NLP/opus-mt-es-en or opus-mt-eu-en) before ICD prediction.
