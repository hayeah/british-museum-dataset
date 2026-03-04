# British Museum Collection Dataset

CSV dataset scraped from the [British Museum collection search](https://www.britishmuseum.org/collection).

## Contents

~5.8 million rows across 41 CSV files, split by time period and topic.

The CSV files contain duplicates due to overlapping time windows in the queries used to scrape the data.

## Fields

Image, Object type, Museum number, Title, Denomination, Escapement, Description, Producer name, School/style, State, Authority, Ethnic name (made by), Ethnic name (assoc), Culture, Production date, Production place, Find spot, Materials, Ware, Type series, Technique, Dimensions, Inscription, Curators Comments, Bib references, Location, Exhibition history, Condition, Subjects, Assoc name, Assoc place, Assoc events, Assoc titles, Acq name (acq), Acq name (finding), Acq name (excavator), Acq name (previous), Acq date, Acq notes (acq), Acq notes (exc), Dept, BM/Big number, Reg number, Add ids, Cat no, Banknote serial number, Joined objects

## Deduplication

Museum number is **not** a unique object ID. The same museum number + reg number can refer to completely different objects in different departments (e.g., `1913,0509.4` is both a cameo in "Britain, Europe and Prehistory" and a print in "Prints and Drawings").

Even `(Museum number, Dept)` isn't fully unique — sets/garnitures have multiple individual pieces sharing the same accession number and department (e.g., `Franks.820.+` is a 5-piece garniture with separate rows for each vase/beaker).

Other fields:

- `Reg number` never differs when `Museum number` matches — it's the same field without the `No: ` prefix
- `BM/Big number` is almost always NULL, so it's not useful for disambiguation

**Best composite key**: `(Museum number, Dept, Object type, Description)` gets within ~5-12 rows of perfect uniqueness per file. The remaining true duplicates are identical rows within a single file.

### Merge policy

The deduplicated table was built using:

```sql
PARTITION BY "Museum number", Dept, "Object type", left(Description, 200)
```

This keeps one row per unique combination of those 4 fields, picking the first by `source_file` order.

## Download

Download `bm-search.tgz` from the [latest release](https://github.com/hayeah/british-museum-dataset/releases/latest).
