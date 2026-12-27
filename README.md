# Sambalpur Rabi Crop Monitoring

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python](https://img.shields.io/badge/Python-3.9%2B-blue.svg)](https://www.python.org/)
[![Google Earth Engine](https://img.shields.io/badge/Platform-Google%20Earth%20Engine-4285F4.svg)](https://earthengine.google.com/)

Open-source **Python** and **Google Earth Engine (GEE)** workflows for monitoring Rabi-season crop health, vegetation vigor, and phenology across **Sambalpur, Odisha** using **Sentinel-2** time-series satellite imagery.

---

## Why This Project Exists
Most accessible remote-sensing tutorials for agricultural monitoring either require expensive proprietary GIS licenses or rely exclusively on JavaScript. This repository provides **reproducible, beginner-friendly Python pipelines** so agriculture students, researchers, and field practitioners can run satellite-based crop assessments with zero licensing cost.

## Features
- **Sentinel-2 Surface Reflectance Processing:** Automated cloud masking and seasonal filtering for the Rabi cropping window.
- **NDVI Time-Series Analysis:** Track crop emergence, peak vegetative growth, and senescence stages across Sambalpur.
- **Python-First GEE Workflow:** Clean integration with the Google Earth Engine Python API (`ee`), built for easy adaptation to notebooks and scripts.
- **Regional Scalability:** Designed to be extended to other districts and cropping seasons (e.g., Kharif paddy) in Eastern India.

## Tech Stack
| Component | Tool / Dataset |
| :--- | :--- |
| **Satellite Data** | Copernicus Sentinel-2 (Surface Reflectance) |
| **Cloud Compute** | Google Earth Engine (`earthengine-api`) |
| **Language** | Python 3.9+ |
| **Analysis Focus** | NDVI, Crop Phenology, Geospatial Analytics |

## Getting Started

### Prerequisites
- A registered [Google Earth Engine](https://earthengine.google.com/) account (free for research/noncommercial use).
- Python 3.9 or higher installed locally (or Google Colab).

### Installation & Setup
1. **Clone the repository**
   ```bash
   git clone https://github.com/adityaverma025/sambalpur-rabi-crop-monitoring.git
   cd sambalpur-rabi-crop-monitoring
   ```

2. **Install required packages**
   ```bash
   pip install earthengine-api geemap pandas matplotlib
   ```

3. **Authenticate Google Earth Engine**
   ```python
   import ee

   ee.Authenticate()
   ee.Initialize()
   ```

4. **Run the workflow**  
   Open the Python scripts or notebooks inside this repository and execute the cells to generate NDVI time-series outputs for Sambalpur.

## Who This Is For
- **Agriculture students & researchers** building applied skills in remote sensing and GIS.
- **Field practitioners & extension workers** conducting regional crop monitoring (including RAWE field assessments).
- **Open-source geospatial developers** looking for lightweight regional Python/GEE templates.

## Roadmap
- [ ] Add automated export of seasonal NDVI charts and summary CSVs
- [ ] Expand monitoring presets to cover Kharif paddy phenology across Cuttack & Sambalpur
- [ ] Include sample GeoJSON AOI templates for quick replication in other districts
- [ ] Add `CONTRIBUTING.md` and issue templates for external contributors

## Contributing
Contributions, bug reports, and regional adaptations are welcome!
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m "Add your feature"`)
4. Open a Pull Request

## License
This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

## Author
**Aditya Verma** — [@adityaverma025](https://github.com/adityaverma025)
