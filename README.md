# PDF Product and Quantity Extraction - Node-RED Flow

This Node-RED flow extracts **only product names and quantities** from PDF files.

## Flow Overview

The flow consists of 4 nodes:

1. **PDF Input** (ui-file-input) - Upload PDF files
2. **PDF Text Extractor** - Extracts text from PDF using pdftotext (Poppler)
3. **Extract Products and Quantities** - Parses text to find products and quantities
4. **Debug Output** - Displays extracted data

## Output Format

The flow outputs an array of objects with **only** two fields:

```json
[
  {
    "product_description": "Product Name 1",
    "quantity": 5
  },
  {
    "product_description": "Product Name 2",
    "quantity": 10
  }
]
```

## Key Features

- **Focused Output**: Extracts ONLY product descriptions and quantities - no other metadata
- **Multiple Pattern Recognition**: Handles various PDF formats including:
  - `Qty: 5 Product Name`
  - `5 Product Name` or `5x Product Name`
  - `Product Name 5`
  - Tab-separated or multi-space separated columns
  - Various quantity indicators (qty, pcs, units, etc.)
- **Header Filtering**: Automatically skips header rows
- **Clean Output**: Removes leading/trailing spaces, dashes, and common labels

## Requirements

- Node-RED with Dashboard 2.0
- Poppler (pdftotext) installed on the system
  - Windows: Update the path in the PDF Text Extractor node to match your Poppler installation
  - Linux/Mac: Ensure `pdftotext` is in your PATH

## Installation

1. Import the flow from `pdf-extraction-flow.json` into Node-RED
2. Deploy the flow
3. Access the dashboard at `/dashboard/page1`
4. Upload a PDF and view the extracted products and quantities in the debug panel

## Notes

- The extraction logic focuses exclusively on product names and quantities
- All other information (prices, dates, addresses, etc.) is intentionally excluded
- The output is a clean array suitable for further processing or database insertion
