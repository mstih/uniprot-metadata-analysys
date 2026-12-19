# UniProt Metadata Analysis
Exploratory analysis of **UniProtKB reviewed (Swiss-Prot) protein metadata**:
- Data quality,
- composition by kingdom groups and organisms,
- relationships between columns and
- how the dataset changed over time.

## Context
Created for **Mass Data in Bioinformatics** class, part of a Data Science Master's study at University of Primorska - Faculty of Mathematics, Natural Sciences and Information Technologies.

## Repository content
| File | Description |
| ---- | ---- |
| `notebook.ipynb` | Main analysis |
| `kingdom_fix.ipynb` | Assigns the `Kingdom` groups from UniProt Taxonomy lineage |
| `fetch_data.ipynb` | Downloads the dataset from the UniProt REST API and saves it |

The datasets are stored in `/data` and not commited to the repository. 
They can be downloaded by running `fetch_data.ipynb` or downloaded from [UniProtKB Website](https://www.uniprot.org/uniprotkb?query=reviewed:true) by clicking download and selecting TSV format. 
> **Note:** Downloading dataset from the official website is currently the best option. 

## Dataset
- **Source:** UniProtKB reviewed (Swiss-Prot) dataset ([Info](https://www.uniprot.org/help/uniprotkb) and [Source](https://www.uniprot.org/uniprotkb?query=reviewed:true)).
- **Snapshot:** 5 December 2026 (576,073 entries and 18 columns).

**Columns used:** 

| Column | Description |
|-|-|
| Entry                 | Uniprot ID                                                                   |
| Entry Name            | Understandable name                                                          |
| Protein Names         | Full recommended protein name                                                |
| Length                | Sequence length in amino acids (AA = Amino Acids)                            |
| Mass                  | Molecular mass (Da = Daltons)                                                |
| Gene Names (primary)  | Primary gene name                                                            |
| Gene names (synonym)  | Other gene names                                                             |
| Date of creation      | Date of when protein was integrated into UniProtKB database                  |
| Organism              | Source organism                                                              |
| Organism (ID)         | NCBI taxonomy identifier of organism                                         |
| Fragment              | Is protein a fragment or full                                                |
| Annotation            | How much annotation content an entry carries (1-5 range, 5 is the best)      |
| Keywords              | List of keywords                                                             |
| Keywords ID           | -                                                                            |
| Protein existence     | Evidence level for protein existence                                         |
| Reviewed              | Reviewed or Unreviewed                                                       |
| Features              | Sequence annotations                                                         |
| Kingdom               | Taxonomic kingdom grouping from UniProt lineage                              |
</br>
> **Note:** Because the data is fixed shapshot, downloading it again will produce different results.

## How to run
1. Create a python virtual environment and install the required dependencies.
```bash
python -m venv .venv
source .venv/bin/activate                # on Windows: .venv/Scripts/activate
pip install -r requirements.txt
```
2. Download the dataset from the official website in TSV format.

3. Run the `kingdom_fix.ipynb` notebook to create `Kingdom` column and convert the dataset to CSV format.

4. Run the `notebook.ipynb` notebook which does the main analysis.

## Key findings

## Limitations
