
Processing expressions from Cosmic:
* files with filtered z-scores for every cell line are saved in `./genes/expressions/` under name `expression_score_<cell_line>.csv`

`python calculate_gene_expression_cell_line.py -g ./genes/uniprot_entries_null.txt`

Script `calculate_gene_expression_cell_line.py` will save result CSV files in `./genes/expressions/` under name `expression_score_<cell_line>.csv`.



Getting mutations from Cosmic and processing them:

`python get_gene_mutation_cell_line.py -g ./genes/uniprot_entries_null.txt -t thyroid -c MDA-MB-231`


`python generateMutatedFASTAseqCellLine.py -g ./genes/uniprot_entries_null.txt`