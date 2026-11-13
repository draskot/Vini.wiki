# Cell Line Expression and Mutations (VINI 6.0 — DepMap / CCLE)

VINI 6.0 retrieves and processes cancer cell-line gene expression and somatic mutation profiles directly from **DepMap / Cancer Cell Line Encyclopedia (CCLE)** datasets (replacing the legacy COSMIC workflow).

---

## 1. Required Input Datasets
Place the following three DepMap/CCLE CSV files inside your VINI database directory (`$VINI_DIR/database` by default, or specify a custom path via `export DEPMAP_DIR=/path/to/depmap`):
* `Model.csv` — Cell line metadata and DepMap `ModelID` mapping
* `OmicsExpressionTPMLogp1HumanProteinCodingGenes.csv` — $\log_2(\text{TPM} + 1)$ gene expression matrix
* `OmicsSomaticMutations.csv` — Somatic mutation calls

---

## 2. Setting the Target Cell Line
Both scripts read the target cell line name from the `cell_line` environment variable (case-insensitive substring match against `Model.csv`):

```bash
export cell_line=PANC-1
# Optional if DepMap files are stored outside ./database:
# export DEPMAP_DIR=/path/to/depmap
```

---

## 3. Extracting Gene Expression (`get_cell_line_expressions.py`)
Looks up the DepMap `ModelID`, extracts $\log_2(\text{TPM} + 1)$ expression values for all protein-coding genes, strips Entrez IDs from gene symbols, and writes both CSV and space-delimited text outputs:

```bash
python3 get_cell_line_expressions.py
```

**Outputs:**
* `./database/cell_lines/<cell_line>/<cell_line>_<ModelID>_expression.csv`
* `./database/cell_lines/<cell_line>/<cell_line>_expression.txt`

---

## 4. Extracting Somatic Mutations (`get_cell_line_mutations.py`)
Filters `OmicsSomaticMutations.csv` by the matched `ModelID` and extracts `Gene` (`HugoSymbol`), `Mutation` (`ProteinChange`), `Type` (`VariantType`), and `ModelID`:

```bash
python3 get_cell_line_mutations.py
```

**Outputs:**
* `./database/cell_lines/<cell_line>/<cell_line>_<ModelID>_mutations.csv`
* `./database/cell_lines/<cell_line>/<cell_line>_mutations.txt`