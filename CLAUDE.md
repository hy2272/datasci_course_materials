# CLAUDE.md

## Project Overview

This repository contains course materials for the **Data Science at Scale** specialization offered by Coursera and the University of Washington. It is an educational repository with assignments, data files, and reference materials covering databases, MapReduce, machine learning, visualization, and a capstone project.

This is **not** a traditional software project with a build pipeline or test suite. It is a collection of standalone assignments, each in its own directory, using different languages and tools.

## Repository Structure

```
datasci_course_materials/
├── assignment1/       # Twitter sentiment analysis (Python)
├── assignment2/       # SQL and database manipulation (SQLite)
├── assignment3/       # MapReduce implementation (Python)
├── assignment4/       # Apache Pig on Hadoop/AWS (Java, Pig Latin)
├── assignment5/       # Statistical analysis and ML (R)
├── assignment6/       # Crime analytics visualization (data + markdown)
├── capstone/          # Detroit blight prediction (data + readings)
│   └── blight/
│       ├── data/      # Datasets (Git LFS pointers)
│       └── readings/  # Academic papers (PDF)
├── README.md          # Brief project description
├── syllabus.md        # Full course syllabus with readings
├── .gitattributes     # Git LFS configuration
└── CLAUDE.md          # This file
```

## Languages and Technologies

| Language    | Location             | Usage                                      |
|-------------|----------------------|---------------------------------------------|
| Python 2    | `assignment1/`, `assignment3/` | Sentiment analysis, MapReduce framework |
| Java        | `assignment4/pigtest/src/` | Custom Pig UDFs (User Defined Functions)   |
| Pig Latin   | `assignment4/`       | Data processing scripts for Hadoop          |
| R           | `assignment5/`       | Statistical modeling and ML                 |
| SQL/SQLite  | `assignment2/`       | Relational database operations              |
| Markdown    | `assignment6/`, `capstone/` | Assignment instructions and documentation |

### Important: Python 2

The Python code in this repository uses **Python 2** syntax (e.g., `print` as a statement rather than a function). Keep this in mind when reading or modifying Python files.

## Assignment Details

### Assignment 1 — Twitter Sentiment Analysis
- **Files:** `tweet_sentiment.py`, `term_sentiment.py`, `twitterstream.py`
- **Data:** `AFINN-111.txt` (sentiment lexicon), `three_minutes_tweets.json` (sample tweets)
- **Instructions:** `assignment1.html`, `README.html`
- **Approach:** Uses AFINN sentiment lexicon to score tweets; `twitterstream.py` handles Twitter OAuth streaming

### Assignment 2 — Database Manipulation
- **Data:** `matrix.db`, `reuters.db` (SQLite), `a.csv`, `b.csv`, `Frequency.csv`
- **Instructions:** `assignment2.html`
- **Approach:** SQL queries against SQLite databases and CSV data

### Assignment 3 — MapReduce
- **Files:** `MapReduce.py` (framework), `wordcount.py` (example)
- **Data:** `data/` directory with JSON inputs
- **Solutions:** `solutions/` directory with expected JSON outputs
- **Approach:** Custom single-machine MapReduce framework; students implement mapper/reducer functions

### Assignment 4 — Apache Pig on AWS
- **Java UDFs:** `pigtest/src/myudfs/` — `RDFSplit.java`, `RDFSplit2.java`, `RDFSplit3.java`, `Split.java`, `NQuadParser.java`
- **Build:** Apache Ant (`pigtest/build.xml`) compiles Java to `myudfs.jar`
- **Pig script:** `example.pig` — processes RDF/semantic web data from S3
- **Dependencies:** `pigtest/lib/pig.jar`

### Assignment 5 — Statistical Analysis with R
- **Files:** `setup.r` (package installation)
- **Data:** `seaflow_21min.csv` (bioinformatics flow cytometry data)
- **R packages used:** `caret`, `rpart`, `randomForest`, `e1071`, `ggplot2`

### Assignment 6 — Crime Analytics Visualization
- **Data:** `sanfrancisco_incidents_summer_2014.csv`, `seattle_incidents_summer_2014.csv`
- **Instructions:** `crimeanalytics.md`

### Capstone — Detroit Blight Prediction
- **Data:** `data/` directory (Git LFS — `detroit-311.csv`, `detroit-blight-violations.csv`, `detroit-crime.csv`, `detroit-demolition-permits.tsv`)
- **Readings:** Academic papers on urban blight (PDF)
- **Instructions:** `blightfight.md`

## Build System

The only build system in this repository is for **Assignment 4**:

```bash
cd assignment4/pigtest
ant compile   # Compile Java UDFs
ant jar       # Create myudfs.jar
ant clean     # Remove build artifacts
```

- Requires Apache Ant and JDK (targets Java 1.6)
- Compiles Java source from `src/` into `build/`
- Produces `myudfs.jar` for use with Pig scripts

All other assignments are standalone scripts with no build step.

## Data Management

- **Git LFS** is used for large data files. The `.gitattributes` file tracks:
  - `capstone/blight/data/` directory
  - `*sv` files (CSV/TSV)
  - `capstone/blight/data/detroit-blight-violations.csv` specifically
- Large JSON and CSV files in other assignments are committed directly
- SQLite database files (`*.db`) are committed directly

When cloning, run `git lfs pull` to download the actual data files (LFS pointers will be present by default).

## Testing

There is **no automated test suite**. Validation is manual:
- Assignment 3 includes `solutions/` with expected output JSON files for comparison
- Other assignments rely on Coursera's autograder or manual verification

## Conventions for AI Assistants

1. **Do not assume a unified build or test pipeline** — each assignment is independent
2. **Respect Python 2 syntax** in `assignment1/` and `assignment3/` if modifying existing code
3. **Assignment instructions** are in HTML (`.html`) or Markdown (`.md`) files within each directory
4. **Do not modify data files** (`*.json`, `*.csv`, `*.tsv`, `*.db`) unless specifically asked
5. **Do not modify solution files** in `assignment3/solutions/` — these are reference outputs
6. **Git LFS files** in `capstone/blight/data/` may appear as small pointer files; this is expected
7. **The Ant build** in `assignment4/pigtest/` is the only compilation step in the repo
8. **Academic papers** in `capstone/blight/readings/` are PDFs and should not be modified
9. When adding new code, match the style and language version of the containing assignment directory
10. Keep changes scoped to individual assignments — avoid cross-assignment dependencies
