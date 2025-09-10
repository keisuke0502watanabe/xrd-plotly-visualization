# XRD Data Visualization Tool

A modern web-based tool for visualizing X-ray Diffraction (XRD) data with thermal history analysis.

## Features

- **RAS File Support**: Direct import of Rigaku XRD data files (.ras)
- **Multiple Visualization Modes**:
  - XRD Profile (2θ vs Intensity)
  - Thermal History (Temperature vs Time)
  - Scattering Vector Plot (q vs Intensity)
  - Combined View (Thermal + XRD)
  - Stacked View (Side-by-side comparison)
- **Interactive Controls**:
  - Y-axis offset and amplification
  - Linear/Logarithmic axis scaling
  - Customizable X-axis range
- **Export Functionality**: Save plots as PNG images
- **Real-time Data Processing**: Automatic CPS conversion and scattering vector calculation

## Usage

1. Open `test_xrd_plot.html` in your web browser
2. Load demo data or upload your own RAS files
3. Use the control panel to adjust visualization parameters
4. Switch between different plot modes using the tabs
5. Export plots as needed

## File Structure

```
xrd_plotly/
├── test_xrd_plot.html          # Main application
├── xrd_tricaprin_20250616.py   # Original Python implementation
├── README.md                   # This file
└── .gitignore                  # Git ignore rules
```

## Technical Details

- **Frontend**: Pure HTML5, CSS3, JavaScript
- **Plotting Library**: Plotly.js
- **File Parsing**: Custom JavaScript parser for RAS files
- **Data Processing**: Real-time CPS conversion and scattering vector calculation

## Supported File Formats

- `.ras` - Rigaku XRD data files
- `.csv` - Comma-separated values
- `.txt` - Text files with space-separated data

## Requirements

- Modern web browser with JavaScript enabled
- No server required - runs entirely in the browser

## Development

This tool was converted from a Python Jupyter Notebook implementation to a standalone web application for better accessibility and ease of use.

## License

MIT License - feel free to use and modify as needed.
