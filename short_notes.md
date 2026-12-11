
**OpenAlex Data Engineering Project — Interview Notes**

**1. Project objective**

Build an end-to-end ETL pipeline to collect scientific publication metadata from OpenAlex, store it in a relational database, and enable bibliometric analysis using Python and SQL.

**2. Database design — PostgreSQL**

- Designed a normalized relational database consisting of eight tables.
- Used primary and foreign keys to ensure referential integrity.
- Implemented many-to-many relationships through junction tables, such as `authorship` and `paper_topic`.
- Used composite primary keys to prevent duplicate relationships.

**3. Extraction — Python**

- Extracted bibliographic data from a sample OpenAlex JSON response.
- Used `json.load()` to deserialize JSON into Python dictionaries and lists.
- Accessed individual publications through `data['results']`.
- Separated extraction from transformation and loading to ensure modularity.

**4. Transformation — Python**

- Created eight transformation functions, corresponding to the eight database tables.
- Used `for` loops to navigate nested dictionaries and lists.
- Used `.get()` and conditional statements to handle missing metadata.
- Used `.append()` for individual records and `.extend()` for lists of records.
- Converted nested JSON structures into flat records compatible with relational tables.

**5. Data cleaning and validation**

Implemented two reusable functions:

- `remove_duplicates(records, key_columns)`:
  - Iterates through the records.
  - Extracts primary key values and converts them into tuples.
  - Uses a set to keep track of previously encountered keys.
  - Retains only records whose keys have not already been encountered.

- `validate_records(records, required_columns)`:
  - Iterates through each record and its required columns.
  - Uses `.get()` to check for missing values.
  - Excludes records with missing mandatory fields.
  - Preserves records with missing optional metadata.

Preserved publications with missing optional metadata to avoid introducing unnecessary selection bias.

**6. Loading — Python and PostgreSQL**

- Established a database connection using `psycopg`.
- Developed a reusable `load_records()` function accepting:
  - Database connection.
  - List of records.
  - Target table name.
  - Column names.
- Used `sql.Identifier()` to safely construct dynamic SQL identifiers.
- Used parameterized queries to insert data securely.
- Converted dictionary values into tuples matching the SQL column order.
- Used `ON CONFLICT DO NOTHING` to prevent duplicate insertions.
- Used `try` and `except` to handle database errors.
- Used `conn.commit()` to persist successful transactions.
- Used `conn.rollback()` to reverse failed transactions.
- Loaded tables in dependency order to respect foreign key constraints.

**7. Testing**

- Compared Python record counts with PostgreSQL table counts.
- Tested idempotency by executing the loading process multiple times and verifying that record counts remained unchanged.
- Used SQL `JOIN` operations to verify relationships between publications, authors, topics, and journals.
- Compared database results with the original JSON data.

**8. Version control and documentation**

- Used Git and GitHub for version control.
- Separated private development from public releases.
- Used `.gitignore` to exclude private notes and local configuration.
- Documented the architecture, dependencies, and execution instructions in `README.md`.

GitHub repository:
https://github.com/MarcoHubGit/philsci_openalex_public

**9. Next development steps**

- Automate extraction through the OpenAlex REST API.
- Implement cursor-based pagination.
- Introduce retry mechanisms and logging.
- Implement more extensive data validation.
- Test the pipeline on larger datasets.
- Perform bibliometric analysis using SQL and Python.

---

**Key technical concepts**

| Concept | Application in my project |
|---|---|
| ETL | Extract, transform and load bibliographic data |
| Modularity | Independent, reusable functions |
| Normalization | Reduce redundancy in the database |
| Referential integrity | Primary and foreign key constraints |
| Many-to-many relationships | Junction tables |
| Deduplication | Python sets and composite keys |
| Idempotency | Repeated execution does not create duplicates |
| Transactions | Commit successful operations and roll back failed ones |
| Parameterized queries | Prevent SQL injection through data values |
| Exception handling | Manage database errors |
| Version control | Track and publish development milestones |
| Data validation | Check mandatory fields before database insertion |

---

**30-second interview presentation**

I developed a data engineering project using Python, SQL and PostgreSQL to process scientific publication metadata from OpenAlex. I designed a normalized relational database with eight interconnected tables and implemented a modular ETL pipeline that handles nested JSON structures, missing values, duplicate records and database transactions. I tested data consistency and idempotency, and published the documented project on GitHub. The next stage is to automate large-scale API extraction and perform bibliometric analysis.

---

**Current project status**

The current implementation is a working ETL proof of concept tested on sample data. Automated API extraction, large-scale processing and bibliometric analysis are subsequent development stages.

The project is an ETL pipeline, not an autonomous AI agent.
