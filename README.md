# Cotia Tourism Business Mapping

This project maps tourism-related businesses using Brazil’s public CNPJ dataset, with a focus on Cotia and selected municipalities.

The repository was designed to organize the workflow for downloading, filtering, and structuring business data based on municipality codes and tourism-related CNAE classifications.

---

## Overview

The main goal of this project is to identify and structure tourism-related businesses using official public data sources.

It combines:
- public CNPJ data from Receita Federal;
- municipality code references;
- tourism-related CNAE filtering logic;
- structured processing steps using Python notebooks.

This project is part of a broader data portfolio focused on tourism-related analytics and data organization in Cotia.

---

## Objective

The objective of this repository is to:

- download public CNPJ business data;
- process and organize company records;
- filter businesses by municipality;
- identify tourism-related companies based on CNAE classifications;
- generate structured datasets for analysis, inventory support, and monitoring.

---

## Data Sources

The project uses public reference sources, including:

- Receita Federal open CNPJ data
- Receita Federal CNPJ data layout documentation
- Dados.gov.br CNPJ dataset reference
- municipality code references
- tourism CNAE reference file

Additional notes and source references are available in:

```text
docs/sources_and_notes.md
```

---

## Workflow

The project is organized into two main steps:

### 1. Download and organize public CNPJ data
Notebook:
```text
notebooks/01_download_cnpj_data.ipynb
```

### 2. Filter tourism-related businesses
Notebook:
```text
notebooks/02_filter_tourism_businesses.ipynb
```

The workflow is designed to support data collection, processing, filtering, and output generation in a structured way.

---

## Repository Structure

```text
cotia-tourism-business-mapping/
├── README.md
├── .gitignore
├── requirements.txt
├── config.example.json
├── notebooks/
│   ├── 01_download_cnpj_data.ipynb
│   └── 02_filter_tourism_businesses.ipynb
├── data/
│   └── reference/
└── docs/
    └── sources_and_notes.md
```

### Structure description

- **README.md** → project overview and usage instructions  
- **.gitignore** → ignored local/temp files  
- **requirements.txt** → project dependencies  
- **config.example.json** → example configuration file  
- **notebooks/** → main processing notebooks  
- **data/reference/** → support files and references used in filtering  
- **docs/** → notes and documentation  

---

## Tools and Technologies

- Python
- Pandas
- SQL concepts
- APIs / public data access
- Web-based public data references
- Excel support files
- ETL logic
- Data filtering and structuring

---

## How to Run

### 1. Clone the repository
```bash
git clone https://github.com/ghzerra/cotia-tourism-business-mapping.git
cd cotia-tourism-business-mapping
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Review configuration
If necessary, use the example configuration file as a reference:

```text
config.example.json
```

Create your own local configuration file if needed.

### 4. Run the notebooks in order
Start with:

```text
notebooks/01_download_cnpj_data.ipynb
```

Then continue with:

```text
notebooks/02_filter_tourism_businesses.ipynb
```

---

## Testing and Outputs

This repository does **not** include published final outputs or example datasets.

The intention is for the workflow to be executed directly by the user, allowing tests and output generation based on their own run configuration and processing choices.

If you want to explore the project, the recommended approach is to:
- review the documentation;
- inspect the support files;
- run the notebooks locally;
- generate your own outputs.

---

## Notes

- This repository focuses on the **workflow and project structure**, rather than publishing ready-made results.
- Some folders are intentionally kept as placeholders for future expansion.
- Local configuration, temporary files, and raw large datasets should remain outside version control.

---

## Author

**Guilherme Horácio**  
Data professional focused on analytics, automation, and data-driven solutions.

- LinkedIn: https://www.linkedin.com/in/guilherme-horacio/
- GitHub: https://github.com/ghzerra
