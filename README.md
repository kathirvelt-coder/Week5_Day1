# Week 5 – Day 1: RAG + Enterprise Data

## Task 1: Digital PDF Extraction

### Objective
Extract text and headings from a 12-page digital employee policy PDF using PyMuPDF.

### Technologies
- Python 3.13
- PyMuPDF
- JSON

### Features
1. Extract text page by page.
2. Extract layout blocks using `page.get_text("blocks")`.
3. Detect headings using font size.
4. Save each page as a separate JSON file.
5. Measure extraction time per page.

### Project Structure

```text
Week5_Day1/
├── data/
│   └── policy.pdf
├── output/
│   └── pages/
│       ├── page_1.json
│       └── ...
├── extract_pdf.py
├── requirements.txt
└── .gitignore
```

### Execution

```bash
pip install -r requirements.txt
python extract_pdf.py
```

### Results
- Total pages extracted: 12
- Total detected headings: 13
- JSON files generated: 12
- Layout blocks: First 3 blocks printed successfully
- Extraction time: Measured for every page

### Concepts Learned
- PyMuPDF
- PDF text extraction
- Layout block extraction
- Font-size-based heading detection
- Structured JSON output
- Performance measurement