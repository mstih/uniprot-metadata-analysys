# UniProt Metadata Analysis
Exploratory analysis of **UniProtKB reviewed (Swiss-Prot) protein metadata**:
- Data quality,
- composition by kingdom groups and organisms,
- relationships between columns and
- how the dataset changed over time.

## Context
Created for **Mass Data in Bioinformatics** class, part of a Data Science Master's study at University of Primorska - [Faculty of Mathematics, Natural Sciences and Information Technologies](https://famnit.upr.si/en).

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

> **Note:** Because the data used is a shapshot, downloading it again will produce different results.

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
- The dataset is clean: `Entry` is a unique primary key, there are no duplicate rows, most fields are complete. Missing values are mostly in the optional fields.
- Length and Mass values are consistent and the correlation betweern them is ≈ 0.999. Mean Da per AA is at 111.2, close to the expected residue mass. Mean length is 363 AA, but median 296 AA, showing strong right skew.
- **Bacteria** represent 58.6% of entries but are the least annotated group(mean = 2.5) and have the shortest proteins(median = 274 AA). **Animals** are 19.2% of entries and are the best annotated (mean = 3.7), while **Fungi** have the longest proteins on average (median = 411 AA). **Archaea** are the shortest and least annotated (median = 249 AA, mean = 2.4).
- Annotation score increases with evidence strength. Proteins with protein level evidence are the best annotated than homology inferred ones. Annotation score and keyword count are moderately to strongly coorelated (r ≈ 0.60).
- Entries spiked in 2008 and 2009 (bulk imports of complete proteomes) but have declined since. Average annotation score reached minimum in those years, but has recovered since then.
- Overall 21% of proteins have protein level evidence, 9.4% transcript level evidence, 66.9% of all are inferred from homology and around 2% of all are predicted. 

![distributions](images/distributions.png)
![groups](images/kingdom_and_organisms.png)
![per_year](images/proteins_per_year.png)

More results and findings can be found in `notebook.ipynb`.

## Limitations

**Reviewed dataset only:**
- This analysis only includes *reviewed* UniProtKB (Swiss-Prot) protein dataset, not the much larger unreviewed dataset. Because it is reviewed, it includes proteins from well or better studied organisms (E.Coli, Homo Sapiens...), rather than all organisms.

**Custom Kingdom Groups:**
- The `Kingdom` column was created in `kingdom_fix.ipynb` from `Taxonomy lineage` column as simple kingdom grouping and do not represent the actual kingdoms.

**Correlations:**
- Relationships that are observed here (for example: experimentally confirmed proteins having longer median lengths and higher annotation scores) are observational and reflect the researches not actual biology.


## Notes / next steps
- Additional plots and correlations could be added.
