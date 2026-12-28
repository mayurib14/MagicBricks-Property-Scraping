
# MagicBricks Property Data Scraping | Python & Playwright

## Project Overview

Developed a web scraping project using Python and Playwright to extract residential property listing data from MagicBricks.

The project focuses on collecting property details and organizing the extracted information into a structured CSV file for further analysis.

## Technologies Used

- Python
- Playwright
- Pandas
- Jupyter Notebook

## Key Features

- Scrapes residential property listings from MagicBricks.
- Extracts BHK configuration.
- Collects property prices.
- Extracts property area (sq. ft.).
- Collects property listing URLs.
- Stores scraped property information in CSV format for further analysis.

## Project Structure

```text
MagicBricks-Property-Scraping/
│
├── Scrap.ipynb
├── README.md
├── requirements.txt
├── .gitignore
│
└── data/
    └── MagicBricks_Properties.csv
```

## Virtual Environment Setup

Create a Python virtual environment using Python 3.11:

```bash
py -3.11 -m venv Scrapping_Data_env
```

Activate the virtual environment on Windows:

```bash
Scrapping_Data_env\Scripts\activate
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

## Execution

1. Open the project in VS Code or Jupyter Notebook.
2. Activate the virtual environment.
3. Open `Scrap.ipynb`.
4. Select the virtual environment as the Jupyter kernel.
5. Execute the notebook cells.
6. The scraped property details are exported into CSV format.

## Output

The extracted property data is stored in:

```text
data/MagicBricks_Properties.csv
```


