# Cotia Tourism Business Mapping

This project maps tourism-related businesses using Brazil's public CNPJ dataset, with a focus on Cotia and nearby municipalities.

## Overview

The workflow is based on public company data, municipality reference codes, and tourism-related CNAE classifications.  
The main goal is to identify and structure tourism-related businesses for analysis, inventory support, and future monitoring.

## Main objectives

- Download and organize public CNPJ company data
- Filter businesses by municipality
- Filter businesses by tourism-related CNAE codes
- Generate structured outputs for analysis

## Data sources

- Receita Federal open CNPJ data
- Municipality code references
- Tourism CNAE reference file

See `docs/sources_and_notes.md` for the source links and notes used in the project.

## Repository structure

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
│   ├── reference/
│   │   ├── tourism_cnae_reference.xlsx
│   │   └── municipalities_reference.csv
│   ├── sample/
│   └── outputs/
├── docs/
│   └── sources_and_notes.md
└── images/
```

## Tools and technologies

- Python
- Pandas
- Requests
- Excel
- ETL
- Public CNPJ data

## Notes

- Large raw datasets were intentionally not included in this repository.
- `config.json` was replaced by `config.example.json` to avoid uploading local configuration.
- Output samples can be added later as the project is refined.

## Author

**Guilherme Horácio**  
GitHub: https://github.com/ghzerra  
LinkedIn: https://www.linkedin.com/in/guilherme-horacio/
