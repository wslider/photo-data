Here’s a clean, professional starter README for **https://github.com/wslider/photo-data**:

```markdown
# photo-data

Tools and experiments for extracting, analyzing, and visualizing metadata (EXIF) from photos.

The project focuses on turning image metadata into structured data, maps, and simple visual outputs.

## Overview

- Extract EXIF data (timestamps, GPS coordinates, camera settings, etc.) from image collections
- Store results as CSV for further analysis
- Generate maps from GPS coordinates
- Create HTML visualizations and convert them to images
- Jupyter notebook for exploration and prototyping

## Repository Structure

```
photo-data/
├── data/csv/              # Extracted metadata as CSV
├── html_images/           # Generated HTML visualizations
├── images/                # Source / sample photos
├── maps/                  # Generated maps
├── python/
│   ├── get_images.py      # Image collection / EXIF extraction helpers
│   └── html_to_png.py     # Convert HTML outputs to images
├── index.html             # Simple viewer / landing page
├── photo_data.ipynb       # Exploration notebook
└── requirements.txt
```

## Getting Started

```bash
git clone https://github.com/wslider/photo-data.git
cd photo-data

python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Open `photo_data.ipynb` for interactive exploration, or run the scripts in `python/`.

## Current Capabilities

- EXIF extraction and CSV export
- GPS coordinate collection for mapping
- HTML-based visualizations of photo metadata
- Conversion of HTML outputs to PNG images

## Possible Next Steps

- Batch processing of large photo libraries
- Interactive map with photo thumbnails (Leaflet / Folium)
- Filtering and querying by date, camera, or location
- Simple web viewer for browsing extracted data
- Export to GeoJSON for use in other mapping tools
- Basic statistics (most photographed locations, camera usage over time, etc.)

## Requirements

See `requirements.txt`. Typical dependencies include libraries for EXIF reading (e.g. Pillow / piexif / exifread), data handling (pandas), and visualization/mapping.

## License

MIT
Personal project. Feel free to explore and adapt.

