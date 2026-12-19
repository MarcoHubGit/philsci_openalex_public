The readme file is generated using OpenAI ChatGpt as a summary of the private notes of the Project. 

# OpenAlex Philosophy of Science Bibliometrics

A Python and PostgreSQL data engineering project for building and analyzing a relational dataset of publications in philosophy of science and philosophy of physics.

The project uses [OpenAlex](https://openalex.org/) metadata and implements an extract–transform–load (ETL) pipeline to investigate publication patterns, authorship, institutional affiliations, research topics, and scientific collaborations.

**Current stage:** API extraction, pagination, authentication, data transformation, deduplication, validation, and preliminary descriptive statistics have been implemented. The current dataset contains 935 publications from seven academic journals. The loading pipeline has been successfully tested on a single-paper sample. Full-dataset loading and advanced bibliometric analysis are the next development stages.

## Project objectives

The project has two main objectives:

- Develop a reproducible data engineering pipeline for retrieving, processing, validating, and storing bibliographic metadata.
- Conduct bibliometric analysis of publication patterns and research trends in philosophy of science and philosophy of physics.

The project also provides a foundation for future integration with semantic web technologies, ontologies, and knowledge graphs.

## Technologies

| Technology | Application |
|---|---|
| Python | Data extraction, transformation, and validation |
| Requests | HTTP requests and OpenAlex API integration |
| JSON | Raw data storage and exchange |
| PostgreSQL | Relational database management |
| SQL | Database design, verification, and analysis |
| Psycopg | Python–PostgreSQL integration |
| Jupyter Notebooks | Interactive development and testing |
| VS Code | Development environment |
| Git and GitHub | Version control and documentation |

## Research scope

The current dataset covers publications from **2025** in seven academic journals:

- *Philosophy of Science*
- *The British Journal for the Philosophy of Science*
- *Studies in History and Philosophy of Science*
- *Foundations of Physics*
- *Philosophy of Physics*
- *European Journal for Philosophy of Science*
- *Synthese*

The publications are selected using their publication year and the OpenAlex identifiers of their primary publication sources.

Publication types are retained as metadata rather than used as inclusion criteria. The dataset therefore includes all publication types returned by OpenAlex that satisfy the specified filters.

The journal selection and publication year can be modified directly in the API extraction notebook without changing the structure of the ETL pipeline.

**Why select journals rather than topics?**

OpenAlex assigns research topics algorithmically. Work in philosophy of physics can be classified under physics topics such as quantum mechanics, while those same topics also cover research outside philosophy.

Selecting publications by journal defines a more transparent initial corpus. OpenAlex topics are retained as data to analyze rather than used as inclusion criteria.

This approach does not aim to identify every publication in philosophy of science. Some relevant publications may appear in journals outside the selected corpus, while broader journals such as *Synthese* may contain publications outside philosophy of science.

## ETL pipeline architecture

```text
                    OpenAlex API
                         |
                         v
                 api_extract.ipynb
                         |
           API authentication and pagination
                         |
                         v
              all_papers_2025.json
                         |
                         v
                   extract.ipynb
                         |
                         v
                  transform.ipynb
                         |
             Transformation of nested JSON
             Deduplication
             Required-field validation
             Preliminary statistics
                         |
                         v
                    load.ipynb
                         |
                         v
                PostgreSQL database
                         |
                         v
               SQL and Python analysis
                     (planned)
```

The pipeline separates API retrieval, local data extraction, transformation, and database loading into independent notebooks.

This modular structure allows the transformation and loading stages to be executed repeatedly without making additional API requests.

## What the pipeline does

### 1. API extraction

The `api_extract.ipynb` notebook retrieves publication metadata directly from the OpenAlex API.

The extraction process:

- Defines the target journals using their OpenAlex source identifiers.
- Filters publications by publication year and primary publication source.
- Supports API authentication through an API key.
- Retrieves up to 200 publications per API request.
- Uses pagination to retrieve multiple pages of results.
- Accumulates publication records in a Python dictionary.
- Tracks extraction progress across API requests.
- Checks HTTP responses for errors.
- Compares the number of retrieved publications with the total reported in the API metadata.
- Exports the accumulated dataset into a UTF-8 encoded JSON file.

The pagination mechanism uses a `while` loop rather than a predetermined number of iterations. The loop requests successive pages until the API returns an empty results list.

The retrieved publications are stored in a dictionary containing a `results` key, preserving the structure expected by the transformation notebook.

The resulting JSON file is:

```text
Data/raw/all_papers_2025.json
```

### 2. Local extraction

The `extract.ipynb` notebook implements a reusable function for reading locally stored JSON files.

The function accepts a file path as an argument, allowing the same extraction mechanism to process either the original sample or the complete API dataset.

JSON files are read using UTF-8 encoding to preserve international author names, mathematical symbols, and special characters in publication titles.

Separating API retrieval from local extraction improves reproducibility and avoids unnecessary API requests during development and testing.

### 3. Transformation

The `transform.ipynb` notebook converts nested OpenAlex JSON metadata into lists of dictionaries corresponding to the eight relational database tables.

Dedicated transformation functions extract:

- Publication metadata.
- Publication sources.
- Authors.
- Institutions.
- Research topics.
- Author–publication relationships.
- Publication–topic relationships.
- Institutional affiliations associated with specific authorships.

The transformation process converts hierarchical JSON data into a relational structure suitable for PostgreSQL.

### 4. Deduplication and validation

The transformation notebook implements reusable functions for:

- Removing duplicate records using single-column or composite keys.
- Checking whether required database fields contain valid non-null values.
- Accommodating optional and missing metadata.
- Preserving publications without recorded institutional affiliations.

Deduplication is performed during transformation, while primary-key constraints provide an additional layer of protection at the database level.

The notebook also calculates preliminary descriptive statistics and record counts before database loading.

### 5. Database loading

The `load.ipynb` notebook implements a reusable loading function using Psycopg.

Records are inserted into PostgreSQL in foreign-key dependency order using:

- Dynamically constructed SQL statements.
- Safely composed SQL identifiers.
- Parameterized values.
- Transaction commits and rollbacks.
- `ON CONFLICT DO NOTHING` to prevent duplicate insertions.

The loading mechanism has been successfully tested using the original single-paper sample.

Full-dataset loading and verification remain the next development stage.

### 6. Verification

The verification process includes:

- Comparing retrieved publication counts with OpenAlex API metadata.
- Checking transformed record counts.
- Calculating preliminary descriptive statistics.
- Comparing Python record counts with PostgreSQL table counts.
- Testing duplicate prevention through repeated database loads.
- Using SQL joins to inspect relationships between database tables.

The database-level verification procedures have been tested on the original sample. They will be repeated for the complete dataset after loading.

## Database design

The relational schema is defined in [`sql/schema.sql`](sql/schema.sql) and contains eight tables.

| Table | Contents |
|---|---|
| `paper` | Publication identifier, title, year, open-access flag, type, and source reference |
| `source` | Journal or other publication-source metadata |
| `author` | Authors and optional ORCID identifiers |
| `institution` | Institutional identifiers and names |
| `topic` | OpenAlex topic, field, subfield, and domain |
| `authorship` | Many-to-many relationship between authors and papers |
| `paper_topic` | Many-to-many relationship between papers and topics |
| `inst_auth` | An institution associated with a particular author on a particular paper |

### Database relationships

```mermaid
erDiagram
    SOURCE ||--o{ PAPER : publishes
    PAPER ||--o{ AUTHORSHIP : has
    AUTHOR ||--o{ AUTHORSHIP : contributes
    PAPER ||--o{ PAPER_TOPIC : has
    TOPIC ||--o{ PAPER_TOPIC : classifies
    AUTHORSHIP ||--o{ INST_AUTH : has
    INSTITUTION ||--o{ INST_AUTH : affiliates
```

The schema separates bibliographic entities from the relationships between them.

Many-to-many relationships are represented through junction tables with composite primary keys.

The `inst_auth` table references the composite `(author_id, paper_id)` key in `authorship`. This reflects that an author's institutional affiliation can differ from one publication to another.

An author may also have multiple institutional affiliations associated with the same publication.

Papers without institutional metadata remain in the dataset. No artificial institution is created to replace a missing affiliation.

## Current dataset

The API extraction and transformation stages have produced the following dataset for 2025.

### Entities

| Entity | Records |
|---|---:|
| Publications | 935 |
| Authors | 1,042 |
| Institutions | 582 |
| Publication sources | 7 |
| Research topics | 253 |
| **Total entities** | **2,819** |

### Relationships

| Relationship | Records |
|---|---:|
| Authorships | 1,226 |
| Publication–topic relationships | 2,763 |
| Institutional affiliation records | 1,370 |
| **Total relationships** | **5,359** |

The transformed dataset contains **8,178 records** across the eight collections corresponding to the relational database tables.

These counts refer to the transformed and validated Python collections before full-dataset loading into PostgreSQL.

Since OpenAlex is continuously updated, future extractions using the same filters may produce different results.

## Preliminary descriptive statistics

The transformation notebook calculates preliminary statistics to inspect the structure of the retrieved dataset before database loading.

| Metric | Calculation | Result |
|---|---|---:|
| Topics per paper | 2,763 / 935 | 2.96 |
| Authorships per paper | 1,226 / 935 | 1.31 |
| Affiliation records per author | 1,370 / 1,042 | 1.31 |
| Publications per author | 1,226 / 1,042 | 1.18 |
| Affiliation records per institution | 1,370 / 582 | 2.35 |
| Affiliation records per authorship | 1,370 / 1,226 | 1.12 |

These metrics describe different aspects of the dataset:

- **Topics per paper:** the average number of research topics assigned to each publication.
- **Authorships per paper:** the average number of recorded authors associated with each publication.
- **Affiliation records per author:** the average number of institutional affiliation records associated with each unique author across their publications.
- **Publications per author:** the average number of publications contributed to by each recorded author within the selected corpus.
- **Affiliation records per institution:** the average number of times an institution appears in an author–publication relationship.
- **Affiliation records per authorship:** the average number of institutional affiliations recorded for an author on a particular publication, including authorships without recorded affiliations.

Affiliation records should not be confused with distinct author–institution relationships. An author publishing multiple papers while affiliated with the same institution generates multiple affiliation records.

These statistics provide an initial descriptive overview and a numerical baseline for subsequent database verification.

They do not constitute a comprehensive bibliometric analysis.

## Repository layout

```text
openalex-bibliometrics/
├── Data/
│   └── raw/
│       ├── one_query_from_web.json  # Small public OpenAlex sample
│       └── all_papers_2025.json     # Generated locally; excluded from Git
├── sql/
│   └── schema.sql                   # PostgreSQL DDL
├── src/
│   ├── api_extract.ipynb            # API retrieval and pagination
│   ├── extract.ipynb                # Local JSON extraction
│   ├── transform.ipynb              # Transformation and validation
│   └── load.ipynb                   # PostgreSQL loading and verification
├── .gitignore
├── requirements.txt
└── README.md
```

The complete API dataset is generated locally rather than committed to the repository.

A small sample JSON file is included to support reproducibility and testing without requiring API access.

## Running the project locally

### Prerequisites

- Python
- Jupyter Notebook or VS Code with the Jupyter extension
- A local PostgreSQL server
- An OpenAlex API key for authenticated API retrieval

### 1. Install dependencies

From the repository root:

```bash
python -m pip install -r requirements.txt
```

The main Python dependencies include `requests` and `psycopg`.

### 2. Create the PostgreSQL database

Using `psql` or pgAdmin, create a database named `openalex_philosophy`.

```sql
CREATE DATABASE openalex_philosophy;
```

### 3. Create the database tables

From the repository root, if `psql` is available on your PATH:

```bash
psql -U postgres -d openalex_philosophy -f sql/schema.sql
```

Alternatively, execute `sql/schema.sql` from the pgAdmin Query Tool while connected to the new database.

Run the schema only once for a fresh database. The schema file is not a migration script.

### 4. Configure database connection settings

The loading notebook uses the following PostgreSQL environment variables, with local defaults:

```text
PGDATABASE
PGUSER
PGHOST
PGPORT
```

PostgreSQL can obtain a password through its standard client authentication configuration, such as a password file or the `PGPASSWORD` environment variable.

Do not store database passwords directly in notebooks or commit them to Git.

### 5. Retrieve the OpenAlex dataset

Obtain an OpenAlex API key from:

https://openalex.org/settings/api

Open `src/api_extract.ipynb` and execute its cells in order.

The API key is supplied at runtime using Python's `getpass` module rather than being hardcoded into the notebook.

The notebook retrieves the publications matching the specified filters, processes the API response pages, verifies the retrieved count, and generates:

```text
Data/raw/all_papers_2025.json
```

Do not print or commit API keys, authenticated request URLs, or notebook outputs containing credentials.

### 6. Transform the dataset

Open `src/transform.ipynb`.

Ensure that the extraction function points to the generated dataset:

```python
new_data = extract_data('../Data/raw/all_papers_2025.json')
```

Execute the notebook to transform, deduplicate, and validate the publication records.

Inspect the resulting record counts and preliminary descriptive statistics.

### 7. Load the dataset into PostgreSQL

Open `src/load.ipynb` and execute the loading and verification cells in order.

The notebook executes `transform.ipynb`, which imports the local extraction function from `extract.ipynb`.

Run the notebooks with `src` as their working directory to ensure that relative file paths resolve correctly.

For a complete corpus load, use a fresh database or ensure that unrelated test records are not present in the existing database.

After loading, compare the PostgreSQL table counts with the transformed record counts.

Full-dataset loading is currently awaiting end-to-end verification.

## Running the original sample

The original single-paper sample remains available for testing the ETL pipeline without making API requests.

In `transform.ipynb`, change the extraction path to:

```python
new_data = extract_data('../Data/raw/one_query_from_web.json')
```

The original sample produced:

| Table | Records |
|---|---:|
| `paper` | 1 |
| `source` | 1 |
| `author` | 1 |
| `institution` | 0 |
| `topic` | 3 |
| `authorship` | 1 |
| `paper_topic` | 3 |
| `inst_auth` | 0 |

The sample contains no institutional affiliations, so empty `institution` and `inst_auth` tables are expected.

The sample has been used to verify:

- Correct transformation of nested JSON.
- Compatibility with the relational schema.
- Successful database insertion.
- Primary-key duplicate prevention.
- Consistency between Python and PostgreSQL record counts.
- Relationships between publications, authors, sources, and topics through SQL joins.

## Data-quality choices and limitations

### Missing metadata

Optional missing metadata is represented using Python `None` and SQL `NULL`, rather than artificial placeholder strings.

Records missing database-required values are filtered before loading.

Publications are not excluded solely because their authors lack institutional affiliation metadata.

Missing metadata may nevertheless affect bibliometric statistics.

### Deduplication and database integrity

Duplicate records are removed during transformation, and unique-key conflicts are skipped during database loading.

Existing database rows are not updated on repeated loads.

`ON CONFLICT DO NOTHING` does not resolve foreign-key errors. All referenced records must exist before loading relationship tables.

More comprehensive referential-integrity checks and exclusion logging are planned.

### API retrieval limitations

The current extraction mechanism uses page-based pagination.

It is suitable for the current corpus size, but larger datasets may require cursor-based pagination.

The extraction loop assumes that an empty results list indicates the end of pagination.

HTTP errors are detected using `raise_for_status()`. Automated retries, exponential backoff, and more comprehensive rate-limit handling are planned.

Matching the retrieved publication count with the API metadata provides a numerical completeness check but does not independently establish that every expected publication was retrieved exactly once.

### Research scope and classification

The dataset is restricted to seven selected journals and one publication year.

It should not be interpreted as a comprehensive representation of philosophy of science or philosophy of physics.

OpenAlex topic assignments are generated algorithmically and may not always correspond to disciplinary classifications used by researchers.

Publication types are not currently filtered during API extraction.

### Database coverage

The current database schema does not store citation counts, citation relationships, abstracts, or full publication texts.

Citation-network analysis and more detailed text-based research would require extending the schema and transformation functions.

### Testing

The complete API dataset has been extracted and transformed successfully.

The database loading mechanism has been tested on the original single-paper sample.

Full-dataset loading, referential-integrity verification, and database-level reproducibility checks remain to be completed.

## Planned bibliometric analysis

The relational dataset will support several types of bibliometric investigation.

### Publication analysis

- Distribution of publications across journals.
- Distribution of publication types.
- Open-access publication rates.
- Differences in publication patterns across journals.

### Authorship analysis

- Most prolific authors within the selected corpus.
- Distribution of publications per author.
- Proportion of single-authored and coauthored publications.
- Distribution of the number of authors per publication.
- Coauthorship networks.

### Institutional analysis

- Institutions associated with the largest number of publications.
- Institutions associated with the largest number of unique authors.
- Distinct institutional affiliations per author.
- Institutional collaboration networks.
- Relationships between institutional affiliations and publication patterns.

### Research topic analysis

- Most frequently assigned research topics.
- Distribution of topics across journals.
- Relationships between research topics and institutional affiliations.
- Topic co-occurrence patterns.
- Differences in research interests across publication sources.

### Python analysis and visualization

Following the SQL analysis, Python will be used to develop more advanced analytical and visualization capabilities.

Planned technologies include:

- Pandas for data manipulation and aggregation.
- Matplotlib for statistical visualization.
- NetworkX for coauthorship and institutional collaboration networks.

Future extensions may include additional publication years to support longitudinal analysis of research trends.

## Future semantic web and ontology integration

A longer-term objective is to extend the relational database with a semantic representation of bibliographic entities and their relationships.

The planned semantic layer may include:

- RDF representations of publications, authors, institutions, and topics.
- OWL ontologies developed using Protégé.
- SPARQL queries over bibliographic knowledge graphs.
- Integration with external identifiers such as ORCID.
- Comparison between relational SQL queries and semantic SPARQL queries.

The semantic representation will preserve the distinction between an author and an authorship, allowing institutional affiliations to remain associated with specific publications.

This extension is planned as a complementary layer rather than a replacement for the PostgreSQL database.

## Development roadmap

### Phase 1 — Relational database and ETL foundation

- [x] Design a normalized PostgreSQL schema.
- [x] Implement primary and foreign-key relationships.
- [x] Build a reusable local JSON extraction function.
- [x] Implement transformation functions for eight database tables.
- [x] Implement single-key and composite-key deduplication.
- [x] Implement required-field validation.
- [x] Build a reusable PostgreSQL loading function.
- [x] Test database loading using a single-paper sample.
- [x] Verify sample row counts and database relationships.
- [x] Test duplicate prevention through repeated loads.

### Phase 2 — API integration and full-dataset processing

- [x] Implement direct OpenAlex API requests.
- [x] Implement journal and publication-year filtering.
- [x] Add API authentication.
- [x] Implement page-based pagination.
- [x] Implement extraction progress tracking.
- [x] Add HTTP error detection.
- [x] Implement numerical completeness checks.
- [x] Export the complete dataset to JSON.
- [x] Ensure consistent UTF-8 encoding.
- [x] Transform and validate the complete retrieved dataset.
- [x] Calculate preliminary descriptive statistics.
- [ ] Add automated retries and rate-limit handling.
- [ ] Add extraction metadata and reproducibility logging.

### Phase 3 — Database integration and data quality

- [ ] Implement comprehensive referential-integrity checks.
- [ ] Add validation and exclusion logging.
- [ ] Load the complete dataset into PostgreSQL.
- [ ] Compare database row counts with transformed record counts.
- [ ] Verify relationships using SQL joins.
- [ ] Test full-dataset loading with multiple affiliations and missing metadata.
- [ ] Verify duplicate prevention at full-dataset scale.

### Phase 4 — Bibliometric analysis

- [ ] Implement descriptive SQL queries.
- [ ] Analyze publication distributions across journals.
- [ ] Analyze authorship and institutional affiliations.
- [ ] Analyze research topic distributions.
- [ ] Develop Python-based analytical notebooks.
- [ ] Create statistical visualizations.
- [ ] Analyze scientific collaboration networks.

### Phase 5 — Semantic web and knowledge engineering

- [ ] Design a bibliographic ontology.
- [ ] Implement the ontology using OWL and Protégé.
- [ ] Convert relational data into RDF.
- [ ] Implement SPARQL queries.
- [ ] Compare relational and semantic data representations.
- [ ] Explore knowledge graph applications.

## Data source

Publication metadata comes from [OpenAlex](https://openalex.org/).

OpenAlex identifiers, publication titles, author names, institutional identifiers, and topic classifications are preserved from the API responses.

The project is an independent data engineering and bibliometric analysis project. It is not an official OpenAlex product.