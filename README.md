# Egyptian Phone Market Scraper

## Overview
The Egyptian Phone Market Scraper is a comprehensive data collection project designed to extract, process, and analyze smartphone market data across Egypt. It aggregates product listings, specifications, prices, and customer reviews from major e-commerce platforms and tech websites, including Noon, Mobizil, and other platforms accessible via SerpApi (such as Amazon). By centralizing this disparate information, the project enables deep insights into pricing trends, consumer preferences, and market dynamics within the Egyptian tech landscape.

This repository encompasses multiple scraping scripts tailored for specific sources, alongside categorized datasets containing product details and user reviews. The data is structured into distinct price ranges and categories to facilitate targeted analysis. Whether you are conducting market research, building a price comparison tool, or analyzing sentiment from consumer reviews, this project provides a solid foundational dataset and the tools necessary to keep it updated.

## Features
- **Multi-Source Scraping**: Extract data from various prominent platforms including Noon, Mobizil, and Amazon.
- **Categorized Data Collection**: Organizes phone data into specific categories and price ranges for easier analysis.
- **Review Extraction**: Gathers customer reviews to aid in sentiment analysis and product reception tracking.
- **Structured Output**: Outputs data into clean, structured CSV files ready for data science and analytics workflows.

## Project Structure
- `Egyptian phone market scraper/scraping code/`: Contains the Python scripts used for scraping data (`noon phones data.py`, `mobizil.py`, `SerpApi.py`).
- `Egyptian phone market scraper/data/`: Houses the scraped datasets, including categorized phone data and user reviews from different platforms.
- `Egyptian phone market scraper/data insights/`: Contains any generated insights or exploratory data analysis.

## Getting Started

### Prerequisites
- Python 3.8+
- Required Python packages commonly used in scraping (e.g., `requests`, `beautifulsoup4`, `pandas`, `selenium`).

### Usage
Navigate to the `scraping code` directory and run the desired scraper. Note that some scrapers might require specific API keys (like SerpApi).

```bash
cd "Egyptian phone market scraper/scraping code"
python mobizil.py
```

## Disclaimer
This project is for educational and research purposes only. Please ensure you comply with the Terms of Service of the respective websites and APIs when running the scraping scripts.
